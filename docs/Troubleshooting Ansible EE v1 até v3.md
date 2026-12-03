# Troubleshooting da Execution Environment Ansible: `ee-lab:v1` até `v3`

Este documento registra a conversa a partir do erro encontrado na primeira imagem customizada, `ee-lab:v1`, até a validação do acesso à chave SSH do host por bind mount realizado pelo `ansible-navigator`.

---

## 1. Erro na `ee-lab:v1`: `functools.cache`

### Usuário

A imagem `ee-lab:v1` foi criada sem erros, mas ao executar:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v1 \
    -m stdout
```

Recebo o erro:

```text
ERROR! Unexpected Exception, this is probably a bug: module 'functools' has no attribute 'cache'
```

Com `-vvv`, as mensagens são:

```text
ansible-playbook [core 2.12.5.post0]
  config file = /home/bravo/ansible-ee-lab/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/local/lib/python3.8/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/local/bin/ansible-playbook
  python version = 3.8.12 (default, Sep 21 2021, 00:10:52) [GCC 8.5.0 20210514 (Red Hat 8.5.0-3)]
  jinja version = 2.10.3
  libyaml = True
Using /home/bravo/ansible-ee-lab/ansible.cfg as config file
host_list declined parsing /home/bravo/ansible-ee-lab/inventory as it did not pass its verify_file() method
script declined parsing /home/bravo/ansible-ee-lab/inventory as it did not pass its verify_file() method
auto declined parsing /home/bravo/ansible-ee-lab/inventory as it did not pass its verify_file() method
Parsed /home/bravo/ansible-ee-lab/inventory inventory source with ini plugin

ERROR! Unexpected Exception, this is probably a bug: module 'functools' has no attribute 'cache'
the full traceback was:
Traceback (most recent call last):
  File "/usr/local/bin/ansible-playbook", line 128, in <module>
    exit_code = cli.run()
  File "/usr/local/lib/python3.8/site-packages/ansible/cli/playbook.py", line 137, in run
    results = pbex.run()
  File "/usr/local/lib/python3.8/site-packages/ansible/executor/playbook_executor.py", line 119, in run
    self._tqm.load_callbacks()
  File "/usr/local/lib/python3.8/site-packages/ansible/executor/task_queue_manager.py", line 173, in load_callbacks
    self._stdout_callback = callback_loader.get(self._stdout_callback)
  File "/usr/local/lib/python3.8/site-packages/ansible/plugins/loader.py", line 807, in get
    return self.get_with_context(name, *args, **kwargs).object
  File "/usr/local/lib/python3.8/site-packages/ansible/plugins/loader.py", line 827, in get_with_context
    self._module_cache[path] = self._load_module_source(name, path)
  File "/usr/local/lib/python3.8/site-packages/ansible/plugins/loader.py", line 791, in _load_module_source
    spec.loader.exec_module(module)
  File "<frozen importlib._bootstrap_external>", line 843, in exec_module
  File "<frozen importlib._bootstrap>", line 219, in _call_with_frames_removed
  File "/runner/artifacts/2e65e5dd-562b-4524-bdcf-8a075320415d/callback/awx_display.py", line 266, in <module>
    @functools.cache
AttributeError: module 'functools' has no attribute 'cache'
Please review the log for errors.
```

Ao que parece, a imagem base `quay.io/ansible/ansible-runner:latest` usa Python 3.8.x e deve estar bem desatualizada.

### Assistente

O diagnóstico está correto: o problema não está no playbook, inventory, SSH ou target. Existe uma incompatibilidade entre o Python 3.8 presente na imagem e o callback `awx_display.py` disponibilizado pelo `ansible-runner`.

O traceback comprova a sequência:

```text
ansible-navigator
  └── ansible-runner
       └── callback/awx_display.py
            └── @functools.cache
                 └── Python 3.8 não possui functools.cache
```

O decorador `functools.cache` foi introduzido no Python 3.9. O trecho decisivo é:

```text
python version = 3.8.12
```

seguido de:

```text
@functools.cache
AttributeError: module 'functools' has no attribute 'cache'
```

A correção recomendada foi declarar explicitamente uma imagem base moderna no `execution-environment.yml`:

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
```

O endereço `docker.io` identifica o registry, não o container engine. O build e a execução continuam sendo feitos pelo Podman.

Para regenerar o contexto:

```bash
cd ~/ansible-ee-lab/ee
rm -rf context
ansible-builder create -v 3
grep -n '^FROM' context/Containerfile
```

Para construir uma nova versão:

```bash
ansible-builder build \
    -t ee-lab:v2 \
    --container-runtime podman \
    --no-cache \
    -v 3
```

Validações sugeridas:

```bash
podman run --rm ee-lab:v2 python3 --version
```

```bash
podman run --rm ee-lab:v2 \
    python3 -c 'import functools; print(functools.cache)'
```

```bash
podman run --rm ee-lab:v2 ansible-playbook --version
```

A conclusão foi que uma EE precisa controlar não apenas a versão do Ansible, mas também a imagem base, Python, Runner e compatibilidade entre esses componentes.

---

## 2. Erro na `ee-lab:v2`: cliente SSH ausente

### Usuário

A execução evoluiu, mas passou a apresentar outro erro. Aparentemente, a imagem UBI 9 não possui o cliente SSH:

```text
fatal: [target]: FAILED! => {
    "msg": "Unable to execute ssh command line on a controller due to: [Errno 2] No such file or directory: b'ssh'"
}
```

### Assistente

O diagnóstico é direto: o `ansible-core`, executando dentro da EE, tentou criar o processo `ssh`, mas não encontrou o binário. A execução nem chegou a abrir uma conexão TCP/22 com a target.

Isso poderia ser confirmado com:

```bash
podman run --rm ee-lab:v2 which ssh
```

```bash
podman run --rm ee-lab:v2 rpm -q openssh-clients
```

A correção apropriada no `ansible-builder` é declarar a dependência de sistema em `bindep.txt`.

Arquivo `bindep.txt`:

```text
openssh-clients
```

Arquivo `execution-environment.yml`:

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

Depois, regenerar o contexto:

```bash
rm -rf context
ansible-builder create -v 3
grep -R openssh context
less context/Containerfile
```

E construir `v3`:

```bash
ansible-builder build \
    -t ee-lab:v3 \
    --container-runtime podman \
    --no-cache \
    -v 3
```

Validações antes de executar o playbook:

```bash
podman run --rm ee-lab:v3 which ssh
podman run --rm ee-lab:v3 ssh -V
podman run --rm ee-lab:v3 rpm -q openssh-clients
```

Em seguida:

```bash
cd ~/ansible-ee-lab

ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v3 \
    -m stdout \
    -vvv
```

A evolução das imagens ficou assim:

```text
ee-lab:v1    Python 3.8 incompatível
ee-lab:v2    UBI 9, mas sem cliente SSH
ee-lab:v3    UBI 9 + openssh-clients
```

---

## 3. A `ee-lab:v3` funciona e usa a chave SSH do host

### Usuário

A `v3` funcionou sem erros e não reclamou da chave SSH.

### Assistente

Isso confirmou que o erro anterior era somente a ausência de `openssh-clients` na EE. Também indicou que a autenticação SSH necessária estava sendo disponibilizada ao ambiente de execução, sem necessidade de configurar inicialmente um mount manual.

O estado da EE ficou:

```text
ee-lab:v3
│
├── UBI 9
├── Python
├── ansible-core
├── ansible-runner
└── openssh-clients
       │
       └── /usr/bin/ssh
              │
              │ autenticação OK
              v
           target
```

Para investigar como a autenticação chegava ao container, foram sugeridos:

```bash
echo "$SSH_AUTH_SOCK"
ssh-add -l
ansible-navigator settings --effective
```

E uma nova execução com alta verbosidade:

```bash
ansible-navigator run playbooks/01-ping.yml \
    -i inventory \
    --eei ee-lab:v3 \
    -m stdout \
    -vvvv
```

---

## 4. Evidência de que `~/.ssh` é montado no container

### Usuário

O log mostrou várias referências a `/root/.ssh/...`. Ao entrar diretamente na imagem, o diretório `/root/.ssh` não existia.

Para testar, a chave `id_ed25519` do host foi renomeada e o playbook foi executado novamente. Dessa vez, a execução falhou. Isso indicou que `/root/.ssh` no container estava relacionado a `~/.ssh` no host.

### Assistente

O teste fechou o diagnóstico e explicou por que um container iniciado diretamente com:

```bash
podman run --rm -it ee-lab:v3 /bin/bash
```

não tinha `/root/.ssh`.

A imagem `ee-lab:v3` não contém a chave. O diretório é disponibilizado no container específico criado pelo `ansible-navigator`, em runtime:

```text
Host control
/home/bravo/.ssh/
├── id_ed25519
├── id_ed25519.pub
├── known_hosts
└── ...
        │
        │ bind mount
        ▼
Execution Environment
/root/.ssh/
├── id_ed25519
├── id_ed25519.pub
├── known_hosts
└── ...
```

A chave SSH não faz parte da imagem. Ela é fornecida ao container durante a execução, o que evita incorporar credenciais privadas na EE.

Foi sugerido manter um job ativo temporariamente para inspecionar o container:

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

Execução:

```bash
ansible-navigator run playbooks/03-pause.yml \
    -i inventory \
    --eei ee-lab:v3 \
    -m stdout
```

Em outro terminal:

```bash
podman ps
CONTAINER=<id>
podman inspect "$CONTAINER"
podman inspect "$CONTAINER" --format '{{json .Mounts}}'
podman exec -it "$CONTAINER" /bin/bash
```

Dentro do container:

```bash
ls -la /root/.ssh
mount | grep ssh
findmnt /root/.ssh
stat /root/.ssh/id_ed25519
```

No host:

```bash
stat ~/.ssh/id_ed25519
```

O modelo mental foi refinado para separar a imagem do contexto fornecido no runtime:

```text
Host: control
│
├── projeto
│   ├── inventory
│   ├── ansible.cfg
│   └── playbooks/
│
├── ~/.ssh/
│   └── id_ed25519
│
└── ansible-navigator
          │
          │ prepara runtime
          ▼
        Podman
          │
          ├── image: ee-lab:v3
          ├── mounts
          ├── Runner artifacts
          └── outras configurações
                    │
                    ▼
             Container do job
             ├── ansible-core
             ├── ansible-runner
             ├── /usr/bin/ssh
             ├── /root/.ssh
             └── /runner/...
                    │
                    │ SSH
                    ▼
                  target
```

---

## 5. Confirmação pelo `podman inspect`

### Usuário

Todos os testes mostraram o bind mount que dá acesso à chave do host. Um dos exemplos foi:

```console
[bravo@control ~]$ podman inspect "653e6ec66e1a" \
    --format '{{json .Mounts}}' | jq . | \
    grep -B2 -A9 "/home/bravo/.ssh"
```

Saída:

```json
{
  "Type": "bind",
  "Source": "/home/bravo/.ssh",
  "Destination": "/root/.ssh/",
  "Driver": "",
  "Mode": "",
  "Options": [
    "rbind"
  ],
  "RW": true,
  "Propagation": "rprivate"
}
```

E também:

```json
{
  "Type": "bind",
  "Source": "/home/bravo/.ssh",
  "Destination": "/home/runner/.ssh/",
  "Driver": "",
  "Mode": "",
  "Options": [
    "rbind"
  ],
  "RW": true,
  "Propagation": "rprivate"
}
```

### Assistente

A evidência mostrou que o `ansible-navigator` cria dois bind mounts do mesmo diretório `~/.ssh` da control:

```text
Host
/home/bravo/.ssh
        |
        +------------------------+
        |                        |
        v                        v
/root/.ssh/              /home/runner/.ssh/
        \                        /
         \                      /
          +---- container EE ---+
```

Isso confirmou que:

- a imagem `ee-lab:v3` não contém a chave;
- os diretórios são montados somente no container efêmero do job;
- o mesmo diretório do host é disponibilizado para os usuários `root` e `runner` no container;
- o mount aparece como gravável, pois `RW` é `true`;
- `rbind` indica recursive bind;
- `rprivate` indica propagação privada dos eventos de montagem.

Foi observado que um teste controlado poderia confirmar a escrita no bind mount:

```bash
podman exec -it 653e6ec66e1a /bin/bash
```

Dentro do container:

```bash
touch /root/.ssh/teste-ee
```

No host:

```bash
ls -l ~/.ssh/teste-ee
rm ~/.ssh/teste-ee
```

A separação final ficou:

| Elemento | Pertence à EE? |
|---|---:|
| Python | Sim |
| `ansible-core` | Sim |
| `ansible-runner` | Sim |
| `/usr/bin/ssh` | Sim |
| Collections | Sim |
| Bibliotecas Python requeridas | Sim |
| RPMs requeridos | Sim |
| Chave SSH privada | Não |
| Inventory | Não |
| Playbook | Não |
| Credenciais | Não |
| Artifacts do job | Não |

Os primeiros elementos constituem o runtime reproduzível da EE. Os demais pertencem ao contexto do job e são disponibilizados em runtime.

---

## Conclusões do troubleshooting

A sequência de erros e testes produziu três versões didaticamente úteis:

```text
v1  → falha por incompatibilidade entre Python 3.8 e functools.cache
v2  → usa UBI 9 e Python moderno, mas não possui /usr/bin/ssh
v3  → inclui openssh-clients e executa o playbook com sucesso
```

O laboratório demonstrou empiricamente que uma Execution Environment é composta por duas partes distintas:

1. **Conteúdo persistente da imagem**
   - sistema operacional base;
   - Python;
   - `ansible-core`;
   - `ansible-runner`;
   - Collections;
   - dependências Python;
   - dependências de sistema, como `openssh-clients`.

2. **Contexto injetado no container em runtime**
   - playbooks;
   - inventory;
   - configuração Ansible;
   - artifacts do Runner;
   - credenciais SSH e outros mounts.

Essa separação ajuda a entender por que plataformas como AAP, AWX e OLAM tratam Execution Environment, Project, Inventory, Credentials e Job Template como objetos distintos.

## Fontes usadas durante o diagnóstico

- [Python documentation: `functools.cache`](https://docs.python.org/3/library/functools.html#functools.cache)
- [Ansible Builder documentation](https://ansible.readthedocs.io/projects/builder/en/stable/)
- [Ansible Navigator documentation](https://ansible.readthedocs.io/projects/navigator/)
- [Ansible Runner documentation](https://ansible.readthedocs.io/projects/runner/en/stable/)
- Evidências coletadas no laboratório com `ansible-navigator`, `podman inspect`, `podman exec`, `rpm`, `python3` e os logs apresentados nesta conversa.
