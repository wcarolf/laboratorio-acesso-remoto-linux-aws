# Laboratório de Acesso Remoto: WSL, VirtualBox e AWS EC2

Laboratório prático de Linux e nuvem, feito em 20/12/2026 como parte dos meus estudos de Redes de Computadores, infraestrutura e AWS Cloud Practitioner.

**Objetivo:** praticar instalação de Linux em diferentes ambientes e acessar servidores remotamente por SSH, com senha e com chave.

## O que foi feito

| Etapa | Ambiente | Resultado |
|---|---|---|
| 1 | WSL no Windows 11 | Ubuntu rodando pelo terminal, sem dual boot |
| 2 | VM no VirtualBox | Ubuntu Server instalado |
| 3 | VM + OpenSSH | Servidor SSH ativo na porta 22 |
| 4 | PuTTY (Windows) | Acesso remoto à VM por IP, com senha |
| 5 | AWS EC2 | Instância Ubuntu criada e acessada por chave |

## 1. WSL no Windows 11

O WSL (Subsistema do Windows para Linux) roda Linux dentro do Windows, sem dual boot e sem VM pesada.

```powershell
wsl --install
wsl --status
wsl -l -v
```

**Problema:** o instalador do kernel do WSL (`.msi`) deu o erro *"This update only applies to machines with the Windows Subsystem for Linux"*, mesmo com os recursos ativados e o PC reiniciado.

<p align="center"><img src="imagens/01-wsl-erro-instalador-kernel.png" alt="Erro do instalador do kernel do WSL" width="480"><br><em>Erro do instalador .msi do kernel do WSL</em></p>

**Solução:** o método do `.msi` é antigo. Rodar `wsl --install` direto no PowerShell (como administrador) instalou o WSL e o Ubuntu.

<p align="center"><img src="imagens/02-wsl-install-powershell.png" alt="wsl --install no PowerShell" width="700"><br><em>WSL e Ubuntu instalados com <code>wsl --install</code></em></p>

## 2. VM Ubuntu Server no VirtualBox

- Instalação do Ubuntu Server em uma máquina virtual.
- Rede em modo **Bridge** (a VM recebe um IP da rede local). Com **NAT**, o acesso de fora exige redirecionamento de portas.

<p align="center"><img src="imagens/03-virtualbox-rede-bridge.png" alt="Configuração de rede Bridge no VirtualBox" width="480"><br><em>Placa de rede em modo Bridge (MAC ocultado)</em></p>

## 3. OpenSSH na VM

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl status ssh
```

**Problema:** `apt install` retornou **404 Not Found** em alguns pacotes.

**Causa:** a lista de pacotes estava desatualizada.

**Solução:** rodar `sudo apt update` antes de instalar.

<p align="center"><img src="imagens/04-erro-404-apt.png" alt="Erro 404 no apt install" width="700"><br><em>Erro 404 na instalação do OpenSSH, resolvido com <code>sudo apt update</code></em></p>

## 4. Acesso remoto com senha

Descobrindo o IP da VM:

```bash
ip a
```

O IP aparece em `inet` na interface de rede (por exemplo `enp0s3`). O `/24` depois do IP é a máscara de rede, e não faz parte do endereço.

No **PuTTY**: Host Name = IP da VM, Port = `22`, Connection type = SSH.

<p align="center"><img src="imagens/05-vm-ubuntu-server-ssh.jpg" alt="Login na VM Ubuntu Server" width="380"><br><em>VM Ubuntu Server acessada (IPs ocultados)</em></p>

No terminal Linux:

```bash
ssh usuario@IP
```

## 5. AWS EC2 com Ubuntu

- Criação da conta AWS e de uma instância EC2 com Ubuntu.
- A AWS gera um par de chaves. A chave privada (`.pem`) é baixada uma única vez.
- O usuário padrão da imagem Ubuntu na AWS é `ubuntu`.

### Acesso por chave no Linux (`.pem`)

```bash
chmod 600 chave.pem
ssh -i chave.pem ubuntu@IP_PUBLICO
```

O `chmod 600` deixa só o dono ler e escrever a chave. Sem isso, o SSH recusa com `UNPROTECTED PRIVATE KEY FILE`.

### Acesso por chave no Windows (PuTTY, `.ppk`)

O PuTTY não lê `.pem`. Converti com o **PuTTYgen**:

1. PuTTYgen → Load → selecionar a `.pem`
2. Save private key → gera a `.ppk`
3. PuTTY → Connection → SSH → Auth → Credentials → escolher a `.ppk`
4. Host Name = IPv4 público da instância, Port = `22` → Open
5. Login as: `ubuntu`

<p align="center"><img src="imagens/06-putty-chave-ppk.jpg" alt="Seleção da chave .ppk no PuTTY" width="380">&nbsp;&nbsp;<img src="imagens/07-ec2-ubuntu-conectada.jpg" alt="EC2 Ubuntu conectada pelo PuTTY" width="380"><br><em>Chave .ppk no PuTTY e EC2 conectada (IPs, IDs e conta ocultados)</em></p>

## Senha ou chave?

| | Senha | Chave (`.pem` / `.ppk`) |
|---|---|---|
| Comando | `ssh usuario@IP` | `ssh -i chave.pem usuario@IP` |
| Onde usei | VM local | EC2 na AWS |
| Observação | simples, comum em laboratório | padrão em servidores na nuvem; na EC2 a senha vem desativada |

## Boas práticas que apliquei

- Nunca publicar a chave `.pem` ou `.ppk`, nem subir para o GitHub.
- Ocultar IPs, ID da instância e número da conta AWS em prints e vídeos.
- Liberar a porta 22 apenas para o meu IP no Security Group.
- Parar ou encerrar a instância quando não estiver em uso e manter um alerta de cobrança.

## Aprendizados

- Linux no Windows com `wsl --install`.
- Diferença entre rede Bridge e NAT no VirtualBox.
- Descobrir IP com `ip a` e acessar um servidor por SSH.
- Autenticação por senha e por chave, e a conversão `.pem` para `.ppk`.
- Diagnosticar erro lendo a mensagem: kernel do WSL e `404` no `apt`.

## Próximos passos

- Preparação para a certificação **AWS Cloud Practitioner**.
- Documentar os próximos laboratórios de EC2 (Security Groups, IP elástico, volumes).
- Python e SQL.

**Ferramentas:** WSL, Ubuntu Server, VirtualBox, OpenSSH, PuTTY, PuTTYgen, AWS EC2.
