# Laboratório Ansible Execution Environment com Oracle Linux 9.9, Podman e pip

> Versão usando `pip` em virtual environment e incorporando as correções do troubleshooting das imagens `ee-lab:v1` a `v3`.

O laboratório abaixo foi pensado exatamente para expor as camadas que ficam escondidas quando usamos AAP/AWX/OLAM: **imagem EE → Podman → ansible-navigator/ansible-runner → ansible-core → SSH → target**. A ideia é começar executando uma imagem pronta, depois inspecioná-la e finalmente construir uma EE própria com `ansible-builder`.

Um Execution Environment é, tecnicamente, uma **imagem de container preparada para funcionar como control node Ansible**, reunindo Python, `ansible-core`, `ansible-runner`, Collections, módulos Python e dependências de sistema.

---

# 1. Arquitetura do laboratório

Teremos:

```text
                     Oracle Linux 9.9
                        control
                           |
              +------------+-------------+
              |                          |
       ansible-navigator          ansible-builder
              |                          |
              |                     cria imagens
              v                          |
           Podman <----------------------+
              |
              v
       +--------------+
       | container EE |
       |              |
       | Python       |
       | ansible-core |
       | collections  |
       | libs Python  |
       | libs sistema |
       +------+-------+
              |
              | SSH
              v
                     Oracle Linux 9.9
                         target
```

Um ponto conceitual importante:

> **O Podman está somente na `control`. O Ansible e suas Collections estão dentro da EE. Nada disso precisa existir na `target`.**

Na `target`, para nossos testes, precisamos essencialmente de:

- SSH;
- Python;
- usuário que o Ansible possa utilizar;
- `sudo`, quando necessário.

Essa separação é justamente um dos principais objetivos da EE: tornar o **control node reproduzível**.

---

# 2. Preparação das VMs

Vou assumir:

```text
control.lab
target.lab
```

e que existe um usuário:

```text
ansible
```

nas duas máquinas.

Pode substituir livremente pelos nomes reais.

## Na target

Instale os componentes básicos:

```bash
sudo dnf install -y python3 sudo openssh-server
sudo systemctl enable --now sshd
```

Crie o usuário, caso ainda não exista:

```bash
sudo useradd -m ansible
sudo passwd ansible
```

Para simplificar o laboratório:

```bash
echo 'ansible ALL=(ALL) NOPASSWD: ALL' | \
    sudo tee /etc/sudoers.d/ansible
```

Valide:

```bash
sudo visudo -cf /etc/sudoers.d/ansible
```

---

# 3. Configuração de SSH

Na `control`, usando o usuário com o qual executaremos o laboratório:

```bash
ssh-keygen -t ed25519
```

Depois:

```bash
ssh-copy-id ansible@target.lab
```

Teste:

```bash
ssh ansible@target.lab
```

O SSH deve funcionar **sem senha**.

Esse requisito continuará igual quando usarmos EE. O detalhe interessante será observar posteriormente como `ansible-navigator` disponibiliza as credenciais SSH do host para o ambiente de execução.

---

# 4. Estrutura do laboratório

Na `control`:

```bash
mkdir -p ~/ansible-ee-lab/{playbooks,ee}
cd ~/ansible-ee-lab
```

Teremos:

```text
ansible-ee-lab/
├── ansible.cfg
├── inventory
├── playbooks/
└── ee/
```

Crie o inventory:

```bash
vim inventory
```

```ini
[targets]
target.lab

[targets:vars]
ansible_user=ansible
```

E o `ansible.cfg`:

```bash
vim ansible.cfg
```

```ini
[defaults]
inventory = ./inventory
host_key_checking = False
```

Para laboratório, `host_key_checking=False` simplifica bastante. Eu não usaria isso como padrão em produção.

---

# 5. Instalação das ferramentas na control

Aqui vale uma distinção importante:

**não estamos instalando uma EE diretamente.**

Na VM `control`, instalaremos:

- Podman;
- Python 3.11 e `pip`, obtidos dos repositórios do Oracle Linux 9;
- `ansible-navigator`;
- `ansible-builder`;
- demais ferramentas reunidas pelo pacote Python `ansible-dev-tools`.

Depois baixaremos ou construiremos as imagens EE.

## 5.1. Instalação pelos repositórios do Oracle Linux

Instale Podman, Python 3.11 e pip:

```bash
sudo dnf install -y \
    podman \
    python3.11 \
    python3.11-pip
```

Valide:

```bash
podman --version
python3.11 --version
python3.11 -m pip --version
```

Foi escolhido Python 3.11 explicitamente para evitar depender do Python do sistema e para oferecer uma base atual às ferramentas do ecossistema Ansible. Isso não altera o Python usado dentro das EEs, que continua sendo definido pela respectiva imagem base.

## 5.2. Criação de um virtual environment

Não instale os pacotes com:

```bash
sudo pip install ...
```

Nem altere diretamente as bibliotecas do Python usado pelo sistema operacional. Crie um ambiente virtual exclusivo para as ferramentas da `control`:

```bash
python3.11 -m venv ~/.venvs/ansible-ee
```

Ative-o:

```bash
source ~/.venvs/ansible-ee/bin/activate
```

Depois da ativação, confira:

```bash
which python
which pip
python --version
python -m pip --version
```

Os caminhos devem apontar para:

```text
/home/bravo/.venvs/ansible-ee/bin/
```

Atualize as ferramentas básicas de empacotamento dentro do ambiente virtual:

```bash
python -m pip install --upgrade pip setuptools wheel
```

## 5.3. Instalação das ferramentas Ansible com pip

Instale o conjunto de ferramentas:

```bash
python -m pip install ansible-dev-tools
```

O uso de `python -m pip` é proposital: ele garante que o `pip` executado pertence ao mesmo interpretador Python ativo no virtual environment.

Valide:

```bash
ansible-navigator --version
ansible-builder --version
ansible-playbook --version
ansible-runner --version
```

Liste os pacotes instalados:

```bash
python -m pip list
```

Registre as versões exatas para permitir a reprodução posterior do laboratório:

```bash
python -m pip freeze > ~/ansible-ee-lab/control-requirements.txt
```

O arquivo poderá ser reutilizado em outro virtual environment:

```bash
python3.11 -m venv ~/.venvs/ansible-ee-rebuild
source ~/.venvs/ansible-ee-rebuild/bin/activate
python -m pip install --upgrade pip
python -m pip install -r ~/ansible-ee-lab/control-requirements.txt
```

## 5.4. Ativação nas próximas sessões

Sempre que abrir uma nova sessão na `control`, ative o ambiente antes de usar as ferramentas:

```bash
source ~/.venvs/ansible-ee/bin/activate
```

Para sair do ambiente:

```bash
deactivate
```

Se desejar facilitar o uso sem ativação automática, crie um alias ou script explícito. Para o laboratório, manter a ativação manual é útil porque deixa claro quais comandos vêm do virtual environment e quais vêm do sistema operacional.

## 5.5. Verificação do Podman rootless

Execute:

```bash
podman info
```

Nos próximos passos, use Podman como o usuário comum:

```bash
podman images
podman ps
```

Evite `sudo podman`, pois imagens e containers rootless pertencem ao armazenamento do usuário e não aparecem no armazenamento do Podman executado como `root`.

---

# 6. Primeiro experimento: Podman antes do Ansible

Antes de colocar Ansible na história, execute um container normal:

```bash
podman run --rm oraclelinux:9 cat /etc/os-release
```

Depois:

```bash
podman images
```

Experimente:

```bash
podman run --rm oraclelinux:9 which ansible-playbook
```

Naturalmente, essa imagem Oracle Linux comum provavelmente **não possui Ansible**.

Esse teste é importante porque estabelece a primeira conclusão:

> **EE não é um tipo diferente de container. Ela é uma imagem OCI de container preparada especificamente para execução Ansible.**

Do ponto de vista do Podman, EE continua sendo uma imagem/container.

---

# 7. Primeira EE pronta

Podemos deixar o próprio `ansible-navigator` trabalhar com sua imagem de demonstração.

Experimente:

```bash
ansible-navigator images
```

Depois:

```bash
podman images
```

Um exercício particularmente interessante:

```bash
ansible-navigator exec -- ansible --version
```

e:

```bash
ansible-navigator exec -- ansible-galaxy collection list
```

Você começa a enxergar **o que existe dentro daquela EE**.

---

# 8. Primeiro playbook

Crie:

```bash
vim playbooks/01-ping.yml
```

```yaml
---
- name: Primeiro teste usando EE
  hosts: targets
  gather_facts: false

  tasks:
    - name: Testar conectividade
      ansible.builtin.ping:
```

Execute:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    -m stdout
```

O `-m stdout` evita a interface TUI e deixa a saída semelhante ao tradicional `ansible-playbook`.

Resultado esperado:

```text
target.lab : ok=1 changed=0 unreachable=0 failed=0
```

---

# 9. Compare execução tradicional × EE

Esse provavelmente é **um dos testes mais importantes do laboratório**.

Execute diretamente:

```bash
ansible-playbook -i inventory playbooks/01-ping.yml
```

Depois:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    -m stdout
```

Externamente, os resultados são praticamente iguais.

Mas são arquiteturas diferentes.

### Tradicional

```text
shell
  |
  ansible-playbook instalado na control
  |
  SSH
  |
 target
```

### EE

```text
shell
  |
ansible-navigator
  |
Podman
  |
container EE
  |
ansible-runner
  |
ansible-core
  |
SSH
  |
target
```

Essa diferença é a essência do conceito.

---

# 10. Um playbook que altera a target

Crie:

```bash
vim playbooks/02-configure.yml
```

```yaml
---
- name: Configurar target
  hosts: targets
  become: true

  tasks:
    - name: Criar arquivo de laboratório
      ansible.builtin.copy:
        dest: /etc/ee-lab
        content: |
          Arquivo criado por Ansible executando dentro de uma EE.
        owner: root
        group: root
        mode: '0644'

    - name: Instalar jq
      ansible.builtin.dnf:
        name: jq
        state: present
```

Execute:

```bash
ansible-navigator run playbooks/02-configure.yml \
    -i inventory \
    -m stdout
```

Na target:

```bash
cat /etc/ee-lab
rpm -q jq
```

---

# 11. Descobrindo qual EE está sendo usada

Execute:

```bash
ansible-navigator images
```

E compare com:

```bash
podman images
```

Depois:

```bash
podman ps -a
```

Um ótimo experimento é abrir outro terminal e, enquanto um playbook estiver executando:

```bash
podman ps
```

A intenção é perceber que o Navigator está efetivamente iniciando um container para executar o job.

---

# 12. Executar uma EE explicitamente

A maneira mais interessante para aprendizado é não deixar a imagem implícita.

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei <imagem-ee> \
    -m stdout
```

`--eei` significa **Execution Environment Image**.

Identifique as imagens com:

```bash
ansible-navigator images
podman images
```

---

# 13. Entrando dentro da EE

Identifique sua EE:

```bash
podman images
```

E rode:

```bash
podman run --rm -it <imagem-ee> /bin/bash
```

Dentro:

```bash
python3 --version
ansible --version
ansible-playbook --version
ansible-galaxy collection list
pip list
rpm -qa | sort | less
```

Aqui fica bastante concreto que a EE não tem nada de mágico. Você está olhando para Linux userspace, Python, `ansible-core`, `ansible-runner`, Collections, bibliotecas Python, RPMs e demais dependências.

---

# 14. Construindo a primeira EE funcional

Agora passamos para o `ansible-builder`. Nesta versão corrigida, a primeira imagem já declara explicitamente:

- uma base moderna, `docker.io/redhat/ubi9:latest`;
- `ansible-core`;
- `ansible-runner`;
- o cliente SSH fornecido por `openssh-clients`.

Essas declarações evitam os dois problemas encontrados durante o troubleshooting:

1. a base antiga com Python 3.8 não suportava `functools.cache`, usado pelo callback `awx_display.py`;
2. a UBI 9 mínima não traz `/usr/bin/ssh`, necessário para o Ansible conectar-se à `target`.

Entre no diretório da EE:

```bash
cd ~/ansible-ee-lab/ee
```

Crie o arquivo de dependências de sistema:

```bash
vim bindep.txt
```

```text
openssh-clients
```

Crie a definição:

```bash
vim execution-environment.yml
```

```yaml
---
version: 3

images:
  base_image:
    name: docker.io/redhat/ubi9:latest

dependencies:
  ansible_core:
    package_pip: ansible-core

  ansible_runner:
    package_pip: ansible-runner

  system: bindep.txt
```

O prefixo `docker.io` identifica o registry. Ele não significa que o Docker será usado: build e execução continuam sob responsabilidade do Podman.

## Gere e inspecione o contexto

Antes do build, gere somente o contexto:

```bash
rm -rf context
ansible-builder create -v 3
```

Veja os arquivos produzidos:

```bash
find context -type f
```

Confirme a base e a dependência SSH:

```bash
grep -n '^FROM' context/Containerfile
grep -R 'openssh-clients' context
```

E inspecione o `Containerfile`:

```bash
less context/Containerfile
```

O fluxo é:

```text
execution-environment.yml + bindep.txt
                |
                v
         ansible-builder
                |
                v
          Containerfile
```

---

# 15. Construindo a imagem com Podman

Construa a primeira versão funcional:

```bash
ansible-builder build \
    -t ee-lab:v1 \
    --container-runtime podman \
    -v 3
```

Confira:

```bash
podman images
```

Inspecione a imagem:

```bash
podman inspect ee-lab:v1 | less
podman history ee-lab:v1
```

## Validações obrigatórias antes do playbook

Valide o Python e a API que causou o erro na base antiga:

```bash
podman run --rm ee-lab:v1 python3 --version
podman run --rm ee-lab:v1 \
    python3 -c 'import functools; print(functools.cache)'
```

Valide o Ansible:

```bash
podman run --rm ee-lab:v1 ansible-playbook --version
```

Valide o cliente SSH:

```bash
podman run --rm ee-lab:v1 which ssh
podman run --rm ee-lab:v1 ssh -V
podman run --rm ee-lab:v1 rpm -q openssh-clients
```

O resultado esperado para `which ssh` é:

```text
/usr/bin/ssh
```

---

# 16. Executando com nossa própria EE

Volte ao projeto:

```bash
cd ~/ansible-ee-lab
```

Execute:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v1 \
    -m stdout \
    -vvv
```

O caminho completo é:

```text
execution-environment.yml + bindep.txt
                |
                v
         ansible-builder
                |
                v
           Containerfile
                |
                v
              Podman
                |
                v
            ee-lab:v1
                |
                v
       ansible-navigator
                |
                v
         ansible-runner
                |
                v
          ansible-core
                |
             /usr/bin/ssh
                |
                v
              target
```

## 16.1. Como a chave SSH chega ao container

A chave privada não deve ser incorporada à imagem. Durante o job, o `ansible-navigator` cria um container efêmero e monta o diretório `~/.ssh` do usuário da `control` nos diretórios SSH dos usuários internos:

```text
Host: /home/bravo/.ssh
          |
          +--------------------------+
          |                          |
          v                          v
Container: /root/.ssh/     /home/runner/.ssh/
```

Por isso, entrar numa instância comum da imagem não mostra as chaves:

```bash
podman run --rm -it ee-lab:v1 /bin/bash
```

Os mounts existem apenas no container criado para o job pelo Navigator.

Para observar isso, use temporariamente um playbook com pausa:

```yaml
---
- name: Manter EE em execucao para inspecao
  hosts: targets
  gather_facts: false

  tasks:
    - name: Aguardar 120 segundos
      ansible.builtin.pause:
        seconds: 120
```

Execute-o e, em outro terminal:

```bash
podman ps
CONTAINER=<id-do-container>

podman inspect "$CONTAINER" \
    --format '{{json .Mounts}}' | jq .
```

Procure mounts semelhantes a:

```text
Source:      /home/bravo/.ssh
Destination: /root/.ssh/

Source:      /home/bravo/.ssh
Destination: /home/runner/.ssh/
```

Também é possível entrar no container do job:

```bash
podman exec -it "$CONTAINER" /bin/bash
ls -la /root/.ssh
ls -la /home/runner/.ssh
```

A distinção essencial é:

| Elemento | Origem |
|---|---|
| Python, `ansible-core` e `ansible-runner` | Imagem EE |
| `/usr/bin/ssh` | Imagem EE, via `openssh-clients` |
| Collections e bibliotecas Python | Imagem EE |
| Playbook, inventory e configuração | Contexto do job |
| Chave SSH e `known_hosts` | Mount criado em runtime |
| Artifacts | Diretório de execução do Runner |

Nunca copie a chave privada para a imagem. Imagens podem ser publicadas em registries e reutilizadas por outras pessoas; credenciais devem permanecer separadas e ser fornecidas apenas em runtime.

---

# 17. Adicionando Collections

Crie:

```bash
vim collections.yml
```

```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
```

Altere `execution-environment.yml`:

```yaml
---
version: 3

dependencies:
  ansible_core:
    package_pip: ansible-core
  ansible_runner:
    package_pip: ansible-runner
  galaxy: collections.yml
```

Build:

```bash
ansible-builder build \
    -t ee-lab:v2 \
    --container-runtime podman \
    -v 3
```

Confira as Collections:

```bash
podman run --rm ee-lab:v2 ansible-galaxy collection list
```

Compare com a versão anterior:

```bash
podman run --rm ee-lab:v1 ansible-galaxy collection list
```

Agora você já tem duas versões reproduzíveis do ambiente Ansible.

---

# 18. Dependências Python

Crie:

```bash
vim requirements.txt
```

```text
jmespath
netaddr
```

Modifique:

```yaml
---
version: 3

dependencies:
  ansible_core:
    package_pip: ansible-core
  ansible_runner:
    package_pip: ansible-runner
  galaxy: collections.yml
  python: requirements.txt
```

Construa:

```bash
ansible-builder build \
    -t ee-lab:v3 \
    --container-runtime podman \
    -v 3
```

Valide:

```bash
podman run --rm ee-lab:v3 \
    python3 -c 'import jmespath; print(jmespath.__version__)'
```

Uma Collection pode estar instalada sem que todas as bibliotecas Python requeridas por seus módulos existam no control node. A EE permite empacotar essas dependências junto com a automação.

---

# 19. Dependências de sistema

O arquivo `bindep.txt` já foi introduzido na primeira EE para instalar `openssh-clients`. Ele pode reunir outras dependências do sistema operacional exigidas pelas automações.

Por exemplo:

```bash
vim bindep.txt
```

```text
openssh-clients
git
```

A definição permanece:

```yaml
---
version: 3

images:
  base_image:
    name: docker.io/redhat/ubi9:latest

dependencies:
  ansible_core:
    package_pip: ansible-core
  ansible_runner:
    package_pip: ansible-runner
  galaxy: collections.yml
  python: requirements.txt
  system: bindep.txt
```

Construa uma nova versão:

```bash
ansible-builder build \
    -t ee-lab:v4 \
    --container-runtime podman \
    -v 3
```

Teste:

```bash
podman run --rm ee-lab:v4 git --version
podman run --rm ee-lab:v4 ssh -V
```

O modelo completo fica:

```text
EE
├── sistema operacional/base image
├── RPMs (`bindep.txt`)
├── Python
├── módulos Python (`requirements.txt`)
├── ansible-core
├── ansible-runner
└── Collections (`collections.yml`)
```

---

# 20. Imagem de container tradicional × EE

Uma maneira útil de pensar nisso é:

> **Toda EE é uma imagem de container, mas nem toda imagem de container é uma EE.**

Por exemplo:

```bash
podman pull oraclelinux:9
```

é uma imagem OCI perfeitamente válida, mas não necessariamente possui `ansible-core`, `ansible-runner`, Collections e dependências necessárias ao nosso job.

Uma EE é uma imagem construída com o propósito específico de **ser o ambiente de execução do Ansible**.

---

# 21. EE não é simplesmente "Ansible dentro de Docker/Podman"

Seria perfeitamente possível criar manualmente um `Containerfile`:

```Dockerfile
FROM oraclelinux:9

RUN dnf install ...
RUN pip install ansible-core
```

Isso poderia funcionar. O modelo EE acrescenta uma estrutura padronizada para declarar e resolver:

```text
ansible-core
ansible-runner
Collections
Python dependencies
system dependencies
base image
custom build steps
```

Ferramentas como `ansible-builder`, `ansible-navigator` e `ansible-runner` entendem essa convenção.

---

# 22. Podman × Docker no contexto de EE

No conceito de EE, ambos cumprem essencialmente o papel de **container engine**.

O próprio `ansible-builder` suporta Podman e Docker e permite selecionar explicitamente o runtime.

### Docker

Historicamente:

```text
docker CLI
    |
 docker daemon
    |
 containers
```

Existe um daemon central: `dockerd`.

### Podman

```text
podman CLI
    |
 containers
```

Podman não depende de um daemon central persistente no mesmo modelo e possui forte suporte a containers **rootless**.

No nosso laboratório:

```bash
podman ps
```

não depende de:

```bash
systemctl status docker
```

porque não existe `dockerd` envolvido.

---

# 23. Por que preferir Podman neste laboratório

1. excelente integração com RHEL/Oracle Linux;
2. execução rootless;
3. ausência da dependência de `dockerd`;
4. suporte a imagens OCI;
5. integração direta com `ansible-builder`;
6. proximidade conceitual com ambientes Red Hat modernos.

Por isso usamos:

```bash
ansible-builder build \
    --container-runtime podman
```

---

# 24. Experimento fundamental: provar que o Ansible vem da EE

Veja no host:

```bash
which ansible-playbook
ansible-playbook --version
```

E dentro da EE:

```bash
podman run --rm ee-lab:v4 ansible-playbook --version
```

Pode até usar versões diferentes de `ansible-core` nas EEs e executar o mesmo playbook em cada uma:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v1 \
    -m stdout
```

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v2 \
    -m stdout
```

A versão do ambiente de automação passa a pertencer à imagem, não à máquina control node.

---

# 25. Experimento de falha proposital

Construa `ee-lab:v1` **sem** `community.general` e crie um playbook que use um módulo dessa Collection. Execute com `ee-lab:v1` e observe a falha.

Depois adicione:

```yaml
collections:
  - name: community.general
```

Faça novo build:

```bash
ansible-builder build -t ee-lab:v2
```

Execute novamente com `--eei ee-lab:v2`.

Você acabou de reproduzir a situação:

```text
"Na minha máquina funciona."

              ↓

"Agora funciona em qualquer lugar que execute esta EE."
```

---

# 26. Experimento com dependência Python

Faça algo semelhante com `jmespath`: crie uma EE com uma Collection, mas sem a biblioteca Python necessária. Observe a falha, adicione `jmespath` ao `requirements.txt`, reconstrua e execute novamente.

Isso reforça a distinção:

```text
Collection Ansible
        ≠
dependência Python
        ≠
dependência RPM
```

A EE empacota os três níveis.

---

# 27. Investigue os mounts

Execute o Navigator com alta verbosidade:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v4 \
    -m stdout \
    -vvvv
```

Observe também:

```bash
podman ps
podman inspect <container>
```

Procure por:

```text
Mounts
Env
Entrypoint
Cmd
NetworkSettings
```

Isso explica como um playbook que está no host acaba executando dentro do container.

---

# 28. O papel do ansible-runner

O `ansible-runner` fornece uma camada programática em torno da execução do Ansible.

Simplificando:

```text
AAP / AWX / ferramentas de automação
         |
         v
   ansible-runner
         |
         v
     ansible-core
```

No laboratório:

```text
ansible-navigator
       |
       v
ansible-runner
       |
       v
ansible-core
```

---

# 29. O que AAP/AWX/OLAM acrescentariam

Essas ferramentas acrescentam principalmente camadas de:

```text
UI
RBAC
credentials
inventory management
projects/Git
scheduling
API
audit
orchestration
execution nodes
container registry
```

Mas a execução continua seguindo aproximadamente:

```text
       Controller
           |
           | seleciona EE
           v
       EE container
           |
      ansible-runner
           |
       ansible-core
           |
           | SSH/API/etc.
           v
       managed nodes
```

---

# 30. Versão da EE é diferente da versão do playbook

Você poderia ter:

```text
Git
|
+-- baseline-linux/
|     playbook.yml
|
+-- nginx/
      playbook.yml
```

e imagens:

```text
registry/ee-linux:1.0
registry/ee-linux:1.1
registry/ee-oracle:2.0
```

Então um job poderia usar:

```text
playbook: baseline-linux/playbook.yml
EE: registry/ee-linux:1.1
```

O playbook e seu **runtime** são coisas independentes.

---

# 31. Evolução natural: registry

Depois de dominar o laboratório local, uma segunda etapa pode usar um registry:

```text
ansible-builder
      |
      v
    Podman
      |
 podman push
      |
      v
Registry
      |
 podman pull
      |
      v
Execution node
```

Não considero necessário para a primeira rodada do laboratório.

---

# 32. Ordem sugerida para o aprendizado

## Fase 1 — entender Podman

```bash
podman pull
podman run
podman ps
podman images
podman inspect
podman history
```

## Fase 2 — usar EE pronta

```bash
ansible-navigator images
ansible-navigator exec
ansible-navigator run
```

## Fase 3 — investigar a EE

Descubra Python, `ansible-core`, `ansible-runner`, Collections e RPMs.

## Fase 4 — criar EE

Aprenda:

```text
execution-environment.yml
collections.yml
requirements.txt
bindep.txt
```

e:

```bash
ansible-builder create
ansible-builder build
```

## Fase 5 — gerar falhas propositalmente

Remova uma Collection, um pacote Python e um RPM. Observe cada tipo de falha e depois corrija a definição da EE.

## Fase 6 — múltiplas versões

Crie `ee-lab:v1`, `ee-lab:v2`, `ee-lab:v3` e `ee-lab:v4`. Compare com `podman images` e `podman history` e execute o mesmo playbook em todas.

## Fase 7 — registry

Reproduza o ciclo Builder → Podman → Registry → control/execution node.

---

# 33. O principal modelo mental

```text
                       DEFINIÇÃO

              execution-environment.yml
                    /      |       \
                   /       |        \
          collections   Python     RPMs
                \          |         /
                 \         |        /
                  ansible-builder
                         |
                         v
                    Containerfile
                         |
                       Podman
                         |
                         v
                    EE IMAGE:v1


                       EXECUÇÃO

                     Playbook
                         |
                         v
                 ansible-navigator
                         |
                       Podman
                         |
                         v
                   +-----------+
                   |    EE     |
                   |-----------|
                   | Python    |
                   | runner    |
                   | core      |
                   | collection|
                   | libraries |
                   +-----+-----+
                         |
                        SSH
                         |
                         v
                      target
```

Quando isso estiver claro, AAP, AWX e OLAM deixam de parecer uma caixa-preta. Essas soluções podem ser entendidas como plataformas que selecionam, provisionam e orquestram runtimes Ansible baseados em imagens.

## Correções incorporadas nesta versão

Esta revisão já incorpora os resultados do troubleshooting prático:

1. a imagem base é declarada explicitamente como `docker.io/redhat/ubi9:latest`, evitando a antiga base com Python 3.8;
2. `openssh-clients` é instalado desde a primeira EE por meio de `bindep.txt`;
3. há validações de `functools.cache`, Python, `ansible-playbook` e `/usr/bin/ssh` antes do primeiro job;
4. o documento distingue o conteúdo persistente da imagem dos mounts criados pelo `ansible-navigator` em runtime;
5. as chaves SSH permanecem no host e não são incorporadas à imagem.

## Fontes

- [Python documentation: criação de virtual environments com `venv`](https://docs.python.org/3/library/venv.html): isolamento de pacotes Python por ambiente virtual.
- [Python Packaging User Guide: instalação de pacotes em virtual environments](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/): uso de `pip` dentro de ambientes virtuais.
- [Documentação do ansible-navigator](https://docs.ansible.com/projects/navigator/): conceitos de EE, execução com Podman/Docker e modos interativo/stdout.
- [Ansible Builder Guide](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.1/epub/ansible_builder_guide/assembly-definition-file-breakdown): finalidade do Builder, definição de dependências e construção de Execution Environments.
- [How to create execution environments using ansible-builder](https://developers.redhat.com/articles/2023/05/08/how-create-execution-environments-using-ansible-builder): instalação e uso do `ansible-builder` com Podman ou Docker.
- [Ansible Navigator documentation](https://ansible.github.io/vscode-ansible/python-tools/ansible-navigator/): composição e operação das EEs pelo `ansible-navigator`.
- [Configure Podman Containers with Oracle Linux Automation Engine](https://docs.oracle.com/en/learn/olae-podman/): referência da Oracle sobre Podman e Ansible no ecossistema Oracle Linux.

**Sugestão para a próxima etapa:** execute os experimentos exatamente nessa ordem, sem instalar AWX/AAP/OLAM. Em especial, não pule `ansible-builder create` com a inspeção do `context/Containerfile`, nem os testes de falha proposital. São os pontos que melhor transformam EE de um conceito abstrato em algo concreto.

