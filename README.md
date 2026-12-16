# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

> ⚠️ **AVISO LEGAL E ÉTICO**
> Este repositório tem finalidade **exclusivamente educacional**, destinado ao estudo de segurança ofensiva e defensiva em **ambientes de laboratório controlados** (ex: máquinas virtuais isoladas, VulnHub, HackTheBox, TryHackMe ou VMs próprias sem acesso à internet pública).
> **Nunca** execute as técnicas aqui descritas contra sistemas, redes ou credenciais que não sejam de sua propriedade ou para os quais você não tenha autorização explícita e por escrito. Fazer isso pode configurar crime previsto na Lei nº 12.737/2012 (Lei Carolina Dieckmann) e na Lei nº 14.155/2021, além de legislações equivalentes em outros países (ex: Computer Fraud and Abuse Act nos EUA).

---

## 1. Objetivo

Este projeto documenta, de forma didática, como funciona um **ataque de força bruta (brute force)** contra serviços de autenticação remota (SSH e FTP), utilizando a ferramenta **Medusa** no **Kali Linux**, e detalha as principais **medidas de defesa e mitigação** contra esse tipo de ataque.

O público-alvo são estudantes, analistas de segurança júnior e entusiastas que desejam entender:

- Como atacantes automatizam tentativas de login;
- Por que senhas fracas/reutilizadas são o principal vetor de comprometimento inicial;
- Como configurar defesas reais (Fail2ban, hardening de SSH, MFA) para mitigar esse risco.

---

## 2. Conceito: O que é um Ataque de Brute Force?

Um ataque de força bruta é uma técnica em que o atacante tenta, de forma sistemática e automatizada, **todas as combinações possíveis** (ou uma lista pré-definida — *dictionary attack*) de usuários e senhas até encontrar uma credencial válida.

Existem variações importantes:

| Tipo | Descrição |
|---|---|
| **Brute Force Puro** | Testa todas as combinações possíveis de caracteres (lento, geralmente inviável contra senhas longas). |
| **Dictionary Attack** | Usa uma wordlist com senhas comuns/vazadas (muito mais eficiente). |
| **Credential Stuffing** | Usa pares usuário:senha já vazados em outros serviços. |
| **Password Spraying** | Testa poucas senhas comuns contra muitos usuários diferentes, evitando bloqueios por tentativa excessiva em uma única conta. |

O **Medusa** é uma ferramenta de força bruta paralela e modular, similar ao Hydra, que suporta dezenas de protocolos (SSH, FTP, HTTP, RDP, MySQL, Telnet, SMB, entre outros).

---

## 3. Metodologia do Laboratório Controlado

### 3.1 Pré-requisitos

- **Máquina atacante**: Kali Linux (VM) com Medusa instalado (`sudo apt install medusa`).
- **Máquina alvo**: Uma VM **própria** e **isolada** (ex: Metasploitable2, uma VM Ubuntu/Debian criada para o laboratório) rodando os serviços SSH e/ou FTP.
- **Rede**: Rede interna/NAT isolada do VirtualBox, VMware ou similar — **sem exposição à internet**.
- Snapshot da VM alvo antes dos testes, para restaurar o estado original depois.

### 3.2 Topologia Recomendada

```
[Kali Linux - Atacante]  <---- Rede Interna/Host-Only ---->  [VM Alvo - SSH/FTP]
      192.168.56.10                                              192.168.56.20
```

> Os IPs usados em todos os exemplos deste repositório (`192.168.1.X`, `127.0.0.1`) são **placeholders**. Substitua sempre pelo IP real da **sua própria VM de laboratório**.

### 3.3 Etapas do Laboratório

1. Configurar a VM alvo com um serviço SSH ou FTP ativo e um usuário de teste com senha fraca conhecida (ex: `teste:123456`), criada especificamente para o exercício.
2. Criar/usar uma wordlist de teste (veja `wordlist_exemplo.txt`).
3. Executar o Medusa contra o alvo, observando tempo de resposta, taxa de sucesso e comportamento do serviço.
4. Analisar os logs gerados no alvo (`/var/log/auth.log`, logs do vsftpd/proftpd).
5. Aplicar as contramedidas (`comandos_medusa_e_defesa.sh`) e repetir o ataque para validar a eficácia da defesa.
6. Restaurar o snapshot da VM ao final dos testes.

---

## 4. Entendendo os Comandos do Medusa

Sintaxe básica:

```bash
medusa -h <alvo> -u <usuario> -P <wordlist> -M <módulo>
```

### 4.1 Principais parâmetros

| Parâmetro | Função |
|---|---|
| `-h` | Host alvo (IP ou hostname) |
| `-H` | Arquivo com lista de hosts alvo |
| `-u` | Usuário único a testar |
| `-U` | Arquivo com lista de usuários |
| `-p` | Senha única |
| `-P` | Arquivo (wordlist) com lista de senhas |
| `-M` | Módulo do protocolo (ex: `ssh`, `ftp`, `http`, `mysql`) |
| `-t` | Número de hosts testados em paralelo (threads) |
| `-f` | Para a execução assim que encontrar a primeira credencial válida naquele host |
| `-F` | Para a execução assim que encontrar a primeira credencial válida em qualquer host |
| `-v` | Nível de verbosidade da saída (0 a 6) |
| `-n` | Porta não-padrão do serviço |

### 4.2 Exemplo contra SSH

```bash
medusa -h 192.168.1.50 -u teste -P wordlist_exemplo.txt -M ssh -t 4 -f
```

Isso testa o usuário `teste` com cada senha da wordlist contra o serviço SSH em `192.168.1.50`, usando 4 threads paralelas e parando ao primeiro sucesso.

### 4.3 Exemplo contra FTP

```bash
medusa -h 192.168.1.50 -u teste -P wordlist_exemplo.txt -M ftp -t 4 -f
```

Mesma lógica, mas direcionado ao serviço FTP.

### 4.4 Testando múltiplos usuários

```bash
medusa -h 192.168.1.50 -U usuarios.txt -P wordlist_exemplo.txt -M ssh -t 2
```

> Consulte `comandos_medusa_e_defesa.sh` para exemplos prontos e comentados.

---

## 5. Defesas e Mitigações (Seção Principal)

### 5.1 Fail2ban — Bloqueio automático de tentativas

O **Fail2ban** monitora logs de autenticação e bane temporariamente IPs que excedem um número de tentativas falhas, tornando ataques de força bruta impraticáveis em termos de tempo.

- Instalação: `sudo apt install fail2ban`
- Jail dedicada para SSH com `maxretry` baixo (ex: 3 a 5 tentativas) e `bantime` progressivo.
- Pode ser estendido para FTP (vsftpd/proftpd), painéis web, etc.

Veja a configuração completa comentada em `comandos_medusa_e_defesa.sh`.

### 5.2 Hardening de SSH

- Desabilitar login direto do `root` (`PermitRootLogin no`).
- Desabilitar autenticação por senha, preferindo **chaves públicas** (`PasswordAuthentication no`).
- Alterar a porta padrão (22) para reduzir ruído de scanners automatizados (*security through obscurity* — não substitui as demais medidas).
- Limitar usuários permitidos via `AllowUsers`.
- Usar `MaxAuthTries` baixo para encerrar a sessão após poucas tentativas falhas.

### 5.3 MFA (Autenticação Multifator)

Mesmo que a senha seja comprometida, um segundo fator (TOTP via Google Authenticator/`libpam-google-authenticator`, chaves FIDO2/WebAuthn, etc.) impede o acesso. É a mitigação mais robusta contra brute force bem-sucedido.

### 5.4 Políticas de senha e bloqueio de conta

- Políticas de complexidade mínima e histórico de senhas (impedir reuso).
- Bloqueio temporário de conta após N tentativas falhas (`pam_tally2` / `pam_faillock`).
- Monitoramento de senhas vazadas (ex: integração com bases tipo *Have I Been Pwned*).

### 5.5 Monitoramento e Detecção

- Centralizar logs de autenticação (SIEM: ELK, Wazuh, Graylog).
- Criar alertas para múltiplas tentativas falhas em curto intervalo de tempo.
- Rate limiting na camada de rede (iptables/nftables) para conexões repetidas na porta do serviço.
- Honeypots (ex: Cowrie) para detectar e estudar tentativas de brute force em ambientes de pesquisa.

### 5.6 Defesa em profundidade — resumo

| Camada | Controle |
|---|---|
| Rede | Firewall, rate limiting, VPN para acesso administrativo |
| Serviço | Hardening de configuração (SSH/FTP), portas não-padrão |
| Autenticação | Chaves/certificados, MFA, bloqueio de conta |
| Detecção | Fail2ban, SIEM, alertas, honeypots |
| Processo | Rotação de credenciais, auditoria periódica |

---

## 6. Estrutura do Repositório

```
.
├── README.md                       # Este documento
├── wordlist_exemplo.txt            # Wordlist didática para testes em laboratório
└── comandos_medusa_e_defesa.sh     # Script com exemplos de ataque e configuração de defesa
```

## 7. Referências para Estudo

- Documentação oficial do Medusa: `man medusa` / `medusa -h`
- OWASP — Credential Stuffing & Brute Force Prevention Cheat Sheet
- Documentação do Fail2ban: https://www.fail2ban.org
- CIS Benchmarks para hardening de SSH

---

**Licença de uso**: Material para fins educacionais. Use com responsabilidade e sempre dentro da lei.
