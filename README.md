# Remote Access Lab: WSL, VirtualBox and AWS EC2 | Laboratório de Acesso Remoto: WSL, VirtualBox e AWS EC2

## English

Practical Linux and cloud lab, done on December 20, 2026 as part of my Computer Networks, infrastructure and AWS Cloud Practitioner studies.

**Goal:** practice installing Linux in different environments and accessing servers remotely via SSH, with password and with key.

### What was done

| Step | Environment | Result |
|---|---|---|
| 1 | WSL on Windows 11 | Ubuntu running from the terminal, without dual boot |
| 2 | VM in VirtualBox | Ubuntu Server installed |
| 3 | VM + OpenSSH | SSH server active on port 22 |
| 4 | PuTTY (Windows) | Remote access to the VM by IP, with password |
| 5 | AWS EC2 | Ubuntu instance created and accessed by key |

### 1. WSL on Windows 11

WSL (Windows Subsystem for Linux) runs Linux inside Windows, without dual boot and without a heavy VM. Useful for studying the terminal, commands and scripts in day-to-day work.

<img src="imagens/01-wsl-erro-instalador-kernel.png" alt="WSL installation showing a kernel installer error" width="640">

*WSL installation: kernel installer error.*

<img src="imagens/02-wsl-install-powershell.png" alt="Installing WSL from PowerShell on Windows" width="640">

*Installing WSL from PowerShell.*

**What I learned:** basic commands (`ls`, `cd`, `pwd`, `whoami`), permissions and filesystem organization.

### 2. Ubuntu Server VM (VirtualBox)

I created a virtual machine with Ubuntu Server in VirtualBox, with the network configured in **Bridge** mode. That way, the VM gets its own IP on the local network (like another computer on the network) and can be accessed from Windows.

- Operating system: Ubuntu Server
- Network: Bridge
- Access: the VirtualBox local console itself, at the start

<img src="imagens/03-virtualbox-rede-bridge.png" alt="VirtualBox network settings configured in Bridge mode" width="640">

*VirtualBox network configured in Bridge mode.*

**What I learned:** difference between NAT and Bridge, installing an operating system in a VM, concept of virtual machine vs. physical machine.

### 3. SSH in the VM: OpenSSH + PuTTY (password)

To access the VM remotely from Windows, I installed and enabled the SSH server in Ubuntu:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

<img src="imagens/04-erro-404-apt.png" alt="404 error while updating packages with apt in Ubuntu" width="640">

*404 error while updating packages with apt.*

With SSH active on port 22, I connected from Windows using **PuTTY**, informing the VM's IP and username/password.

<img src="imagens/05-vm-ubuntu-server-ssh.jpg" alt="Ubuntu Server virtual machine accessed via SSH" width="640">

*Ubuntu Server VM accessed via SSH.*

**What I learned:** SSH is the standard protocol for remote server administration; port 22 is the default; username and password authenticate the access.

> ⚠️ Password access is practical for a lab, but in production the standard is key authentication (next step).

### 4. AWS EC2: SSH with key (.pem / .ppk)

I created an Ubuntu instance in **Amazon EC2** and accessed it remotely. In the cloud, authentication is by **key pair**: AWS generates the private key `.pem` when the instance is created.

Steps:

1. Create the instance in the EC2 console (Ubuntu image)
2. Download the private key `.pem` and keep it in a safe place
3. Configure the Security Group to release port 22 (SSH) **only for my IP**
4. Convert `.pem` to `.ppk` in PuTTYgen (PuTTY format)
5. Connect in PuTTY with the instance's public IP + `.ppk` key

<img src="imagens/06-putty-chave-ppk.jpg" alt="PuTTY configured with the .ppk private key for SSH access" width="640">

*PuTTY configured with the .ppk private key.*

<img src="imagens/07-ec2-ubuntu-conectada.jpg" alt="Connected via SSH to the Ubuntu instance in Amazon EC2" width="640">

*Connected to the Ubuntu instance in Amazon EC2.*

Equivalent command in the terminal:

```bash
ssh -i chave.pem usuario@IP_PUBLICO
```

**What I learned:** difference between password and key; `.pem` vs. `.ppk`; Security Group works as the instance's firewall; public IP vs. private IP.

### Good practices applied

- SSH released in the Security Group only for my IP (never `0.0.0.0/0` for port 22)
- Private key stored outside the repository (never commit `.pem` or `.ppk`)
- Instance shut down/terminated after the lab to avoid unnecessary costs
- Passwords and keys outside versioning

### Commands used

| Command | What it is for |
|---|---|
| `sudo apt update` | Updates the package list |
| `sudo apt install openssh-server -y` | Installs the SSH server |
| `sudo systemctl enable ssh` | Enables SSH at boot |
| `sudo systemctl start ssh` | Starts the SSH service |
| `sudo systemctl status ssh` | Checks the SSH status |
| `ip a` | Shows the machine's IP addresses |
| `ssh usuario@IP` | Connects via SSH with password |
| `ssh -i chave.pem usuario@IP` | Connects via SSH with key |

### Technologies

- WSL (Ubuntu on Windows 11)
- VirtualBox
- Ubuntu Server
- OpenSSH
- PuTTY and PuTTYgen
- Amazon EC2 (AWS)
- SSH (password and key)

### Next steps

- Harden SSH: disable password login and use only key in the VM too
- Create a non-root user with sudo
- Test file transfer with SCP/SFTP
- Automate instance creation with AWS CLI

*Lab documented by Ana Caroliny Fernandes Machado — Computer Networks student, studying Infrastructure, Cloud and DevOps.*

---

## Português

Laboratório prático de Linux e nuvem, feito em 20/12/2026 como parte dos meus estudos de Redes de Computadores, infraestrutura e AWS Cloud Practitioner.

**Objetivo:** praticar instalação de Linux em diferentes ambientes e acessar servidores remotamente por SSH, com senha e com chave.

### O que foi feito

| Etapa | Ambiente | Resultado |
|---|---|---|
| 1 | WSL no Windows 11 | Ubuntu rodando pelo terminal, sem dual boot |
| 2 | VM no VirtualBox | Ubuntu Server instalado |
| 3 | VM + OpenSSH | Servidor SSH ativo na porta 22 |
| 4 | PuTTY (Windows) | Acesso remoto à VM por IP, com senha |
| 5 | AWS EC2 | Instância Ubuntu criada e acessada por chave |

### 1. WSL no Windows 11

O WSL (Subsistema do Windows para Linux) roda Linux dentro do Windows, sem dual boot e sem VM pesada. Útil para estudar terminal, comandos e scripts no dia a dia.

<img src="imagens/01-wsl-erro-instalador-kernel.png" alt="Instalação do WSL mostrando erro do instalador do kernel" width="640">

*Instalação do WSL: erro do instalador do kernel.*

<img src="imagens/02-wsl-install-powershell.png" alt="Instalação do WSL pelo PowerShell no Windows" width="640">

*Instalação do WSL pelo PowerShell.*

**O que aprendi:** comandos básicos (`ls`, `cd`, `pwd`, `whoami`), permissões e organização do sistema de arquivos.

### 2. VM Ubuntu Server (VirtualBox)

Criei uma máquina virtual com Ubuntu Server no VirtualBox, com a rede configurada em modo **Bridge**. Assim, a VM recebe um IP próprio na rede local (como outro computador na rede) e pode ser acessada a partir do Windows.

- Sistema operacional: Ubuntu Server
- Rede: Bridge
- Acesso: console local do próprio VirtualBox, no início

<img src="imagens/03-virtualbox-rede-bridge.png" alt="Configuração de rede do VirtualBox em modo Bridge" width="640">

*Rede do VirtualBox configurada em modo Bridge.*

**O que aprendi:** diferença entre NAT e Bridge, instalação de sistema operacional em VM, conceito de máquina virtual vs. máquina física.

### 3. SSH na VM: OpenSSH + PuTTY (senha)

Para acessar a VM remotamente a partir do Windows, instalei e habilitei o servidor SSH no Ubuntu:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

<img src="imagens/04-erro-404-apt.png" alt="Erro 404 ao atualizar pacotes com o apt no Ubuntu" width="640">

*Erro 404 ao atualizar pacotes com o apt.*

Com o SSH ativo na porta 22, conectei pelo Windows usando o **PuTTY**, informando o IP da VM e usuário/senha.

<img src="imagens/05-vm-ubuntu-server-ssh.jpg" alt="Máquina virtual Ubuntu Server acessada via SSH" width="640">

*VM Ubuntu Server acessada via SSH.*

**O que aprendi:** SSH é o protocolo padrão de administração remota de servidores; a porta 22 é a padrão; usuário e senha autenticam o acesso.

> ⚠️ Acesso por senha é prático para laboratório, mas em produção o padrão é autenticação por chave (próxima etapa).

### 4. AWS EC2: SSH com chave (.pem / .ppk)

Criei uma instância Ubuntu no **Amazon EC2** e acessei remotamente. Na nuvem, a autenticação é por **par de chaves**: a AWS gera a chave privada `.pem` na criação da instância.

Passos:

1. Criar a instância no console do EC2 (imagem Ubuntu)
2. Baixar a chave privada `.pem` e guardar em local seguro
3. Configurar o Security Group para liberar a porta 22 (SSH) **somente para o meu IP**
4. Converter `.pem` para `.ppk` no PuTTYgen (formato do PuTTY)
5. Conectar no PuTTY com o IP público da instância + chave `.ppk`

<img src="imagens/06-putty-chave-ppk.jpg" alt="PuTTY configurado com a chave privada .ppk para acesso SSH" width="640">

*PuTTY configurado com a chave privada .ppk.*

<img src="imagens/07-ec2-ubuntu-conectada.jpg" alt="Conectada via SSH à instância Ubuntu no Amazon EC2" width="640">

*Conectada à instância Ubuntu no Amazon EC2.*

Comando equivalente no terminal:

```bash
ssh -i chave.pem usuario@IP_PUBLICO
```

**O que aprendi:** diferença entre senha e chave; `.pem` vs. `.ppk`; Security Group funciona como firewall da instância; IP público vs. IP privado.

### Boas práticas aplicadas

- SSH liberado no Security Group somente para o meu IP (nunca `0.0.0.0/0` para a porta 22)
- Chave privada guardada fora do repositório (nunca commitar `.pem` ou `.ppk`)
- Instância desligada/terminada após o laboratório para evitar custos desnecessários
- Senhas e chaves fora do versionamento

### Comandos utilizados

| Comando | Para que serve |
|---|---|
| `sudo apt update` | Atualiza a lista de pacotes |
| `sudo apt install openssh-server -y` | Instala o servidor SSH |
| `sudo systemctl enable ssh` | Habilita o SSH na inicialização |
| `sudo systemctl start ssh` | Inicia o serviço SSH |
| `sudo systemctl status ssh` | Verifica o status do SSH |
| `ip a` | Mostra os endereços IP da máquina |
| `ssh usuario@IP` | Conecta via SSH com senha |
| `ssh -i chave.pem usuario@IP` | Conecta via SSH com chave |

### Tecnologias

- WSL (Ubuntu no Windows 11)
- VirtualBox
- Ubuntu Server
- OpenSSH
- PuTTY e PuTTYgen
- Amazon EC2 (AWS)
- SSH (senha e chave)

### Próximos passos

- Endurecer o SSH: desabilitar login por senha e usar só chave também na VM
- Criar usuário não-root com sudo
- Testar transferência de arquivos com SCP/SFTP
- Automatizar a criação da instância com AWS CLI

*Laboratório documentado por Ana Caroliny Fernandes Machado — estudante de Redes de Computadores, estudando Infraestrutura, Cloud e DevOps.*
