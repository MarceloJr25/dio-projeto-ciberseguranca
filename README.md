# FTP Security Lab — Auditoria de Serviços e Autenticação

> Laboratório prático de cibersegurança utilizando Kali Linux e Metasploitable 2.

## 1. Objetivo

Construir um ambiente controlado para estudar reconhecimento de serviços, enumeração de usuários, auditoria de autenticação e identificação de vulnerabilidades em serviços FTP, HTTP e SMB.

O projeto utiliza ferramentas comuns em atividades de análise de segurança, documentando os procedimentos, resultados e medidas de mitigação.

## 2. Ambiente de laboratório

Ambiente configurado no Oracle VirtualBox, com rede Host-only para manter as máquinas virtuais isoladas.

| Máquina | Sistema | Endereço IP |
|---|---|---|
| Máquina de análise | Kali Linux | `192.168.56.102` |
| Máquina de testes | Metasploitable 2 | `192.168.56.101` |

**Ferramentas utilizadas:**
- Nmap
- Medusa
- Hydra
- SMBClient
- FTP
- DVWA
- Oracle VirtualBox

## 3. Reconhecimento inicial

A conectividade entre as máquinas foi validada utilizando:

```bash
ping -c 4 192.168.56.101
```

Resultado: comunicação estabelecida, sem perda de pacotes.

## 4. Auditoria FTP

### Identificação do serviço

```bash
nmap -sV -p 21 192.168.56.101
```

Resultado:

| Informação | Resultado |
|---|---|
| Porta | 21/tcp |
| Estado | Open |
| Serviço | FTP |
| Versão | vsftpd 2.3.4 |

### Validação manual

Foi realizada uma conexão manual:

```bash
ftp 192.168.56.101
```

A autenticação com a conta de laboratório `msfadmin` foi bem-sucedida. O comando `ls` permitiu listar o diretório remoto.

### Auditoria com Medusa

Foi criada uma pequena wordlist com senhas fictícias para o laboratório.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/wordlist.txt -M ftp
```

Resultado: a ferramenta identificou uma credencial válida.

```text
ACCOUNT FOUND: [ftp]
Host: 192.168.56.101
User: msfadmin
Password: msfadmin
[SUCCESS]
```

**Conclusão:** foi identificada uma credencial de laboratório fraca, demonstrando o risco de manter senhas padrão.

## 5. Auditoria de aplicação web — DVWA

### Identificação do serviço HTTP

```bash
nmap -sV -p 80 192.168.56.101
```

Resultado:
- Porta: 80/tcp.
- Serviço: HTTP.
- Servidor: Apache 2.2.8.
- Sistema identificado: Ubuntu.

Aplicação acessada:

```text
http://192.168.56.101/dvwa/
```

### Análise do formulário Brute Force

Foi analisado o módulo Brute Force do DVWA, utilizando o nível de segurança Low.

O formulário utiliza o método HTTP GET e transmite os parâmetros:

- `username`
- `password`
- `Login`

A autenticação manual com a conta de laboratório `admin` e senha `password` foi validada com sucesso.

### Resultado e análise

A análise demonstrou:
- Utilização de credenciais previsíveis.
- Envio dos parâmetros de autenticação pela URL.
- Risco de exposição de informações em históricos e registros HTTP.
- Necessidade de mecanismos de proteção contra tentativas automatizadas.

A automação com Hydra foi tentada, mas não foi concluída devido a problemas de sintaxe e configuração do módulo. Portanto, não foi registrada como teste automatizado bem-sucedido.

## 6. Enumeração e auditoria SMB

### Identificação das portas

```bash
nmap -sV -p 139,445 192.168.56.101
```

Resultado:

| Porta | Serviço | Estado |
|---|---|---|
| 139/tcp | NetBIOS-SSN | Open |
| 445/tcp | Microsoft-DS | Open |

### Enumeração de usuários e compartilhamentos

```bash
nmap --script smb-os-discovery,smb-enum-shares,smb-enum-users -p 139,445 192.168.56.101
```

Informações identificadas:
- Sistema: Unix.
- Serviço: Samba 3.0.20-Debian.
- Nome do servidor: metasploitable.
- Usuários identificados: `msfadmin`, `user` e contas de sistema.
- Compartilhamentos encontrados: `ADMIN$`, `IPC$`, `opt`, `print$` e `tmp`.

O compartilhamento `tmp` apresentou acesso anônimo de leitura e escrita na enumeração.

### Validação com SMBClient

Listagem de compartilhamentos sem autenticação:

```bash
smbclient -L //192.168.56.101 -N
```

Verificação do compartilhamento temporário:

```bash
smbclient //192.168.56.101/tmp -N -c 'ls'
```

Autenticação com usuário conhecido:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

A autenticação foi realizada com sucesso e também foi identificado o compartilhamento pessoal `msfadmin`.

### Password spraying controlado com Hydra

Foi criada uma lista contendo duas contas identificadas no laboratório:

```bash
printf "msfadmin\nuser\n" > ~/smb-users.txt
```

Comando utilizado:

```bash
hydra -L ~/smb-users.txt -p 'msfadmin' -t 1 -V smb://192.168.56.101
```

Resultado:

```text
[445][smb] host: 192.168.56.101
login: msfadmin
password: msfadmin

1 of 1 target successfully completed,
1 valid password found
```

A credencial `msfadmin` foi identificada como válida. A combinação testada para `user` não foi identificada como válida.

**Conclusão:** a auditoria demonstrou riscos associados a credenciais fracas, exposição de usuários e permissões excessivas em compartilhamentos.

## 7. Recomendações de segurança

Com base nos resultados obtidos, recomenda-se:

- Substituir senhas padrão por senhas fortes e exclusivas.
- Desabilitar contas desnecessárias.
- Restringir o acesso aos serviços FTP e SMB.
- Desabilitar acesso anônimo quando não for necessário.
- Revisar permissões de leitura e escrita nos compartilhamentos.
- Implementar limitação de tentativas de autenticação.
- Monitorar logs e tentativas de acesso malsucedidas.
- Utilizar protocolos seguros, como SFTP, em substituição ao FTP tradicional.
- Implementar autenticação multifator quando disponível.
- Evitar o envio de credenciais em parâmetros de URL.

## 8. Evidências

As capturas de tela das atividades estão organizadas no diretório:

```text
evidencias/
```

As evidências incluem reconhecimento de serviços, auditoria FTP, análise do DVWA, enumeração SMB e validação com Hydra.

## 9. Status do projeto

- [x] Configuração das máquinas virtuais.
- [x] Configuração da rede Host-only.
- [x] Teste de conectividade.
- [x] Reconhecimento FTP com Nmap.
- [x] Auditoria FTP com Medusa.
- [x] Validação manual de autenticação FTP.
- [x] Identificação do serviço HTTP.
- [x] Análise manual do formulário DVWA.
- [x] Enumeração SMB com Nmap.
- [x] Identificação de usuários e compartilhamentos.
- [x] Validação de acesso com SMBClient.
- [x] Password spraying controlado com Hydra.
- [x] Organização das evidências.
- [x] Documentação dos resultados e recomendações.
- [ ] Automação do teste de formulário DVWA com Hydra.

## 10. Considerações finais

O laboratório permitiu praticar reconhecimento de serviços, enumeração, auditoria de autenticação e análise de aplicações vulneráveis.

Os resultados demonstram como configurações inseguras, credenciais fracas e permissões inadequadas podem comprometer a segurança de sistemas.

Todos os testes foram realizados em ambiente virtual isolado, utilizando máquinas destinadas à prática de segurança.

---
Autor: Marcelo Junior
Formação: Digital Innovation One (DIO)
Projeto: Laboratório prático de cibersegurança
