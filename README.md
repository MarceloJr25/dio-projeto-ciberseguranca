# FTP Security Lab

Laboratório prático de cibersegurança desenvolvido durante os estudos de fundamentos de segurança da informação na DIO.

O projeto utiliza máquinas virtuais para simular um ambiente vulnerável e realizar testes controlados de reconhecimento de serviços e auditoria de autenticação FTP.

## Objetivo

Explorar ferramentas utilizadas em auditorias de segurança, compreender como serviços vulneráveis podem ser identificados e avaliar os riscos relacionados ao uso de credenciais fracas ou padrão.

## Ambiente utilizado

| Componente | Configuração |
|---|---|
| Virtualizador | Oracle VirtualBox |
| Sistema de auditoria | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Rede | Host-only |
| IP do Kali Linux | `192.168.56.102` |
| IP do Metasploitable 2 | `192.168.56.101` |

As máquinas foram configuradas em uma rede Host-only, mantendo os testes isolados da rede externa.

## Ferramentas

- **Nmap:** reconhecimento de hosts e identificação de serviços.
- **Medusa:** auditoria de autenticação.
- **FTP:** protocolo utilizado no teste de autenticação.
- **VirtualBox:** criação e gerenciamento do laboratório.

## 1. Configuração e reconhecimento do laboratório

Após configurar as máquinas virtuais, foi realizado um teste de conectividade entre o Kali Linux e o Metasploitable 2.

**Comando utilizado:**

```bash
ping -c 4 192.168.56.101
```

A comunicação entre as máquinas foi confirmada com sucesso.

### Identificação do serviço FTP

Foi utilizado o Nmap para verificar a porta 21:

```bash
nmap -sV -p 21 192.168.56.101
```

**Resultado identificado:**

- Porta: `21/tcp`
- Estado: `open`
- Serviço: FTP
- Versão identificada: `vsftpd 2.3.4`

O reconhecimento confirmou que o serviço FTP estava ativo na máquina vulnerável.

## 2. Preparação da auditoria com Medusa

Foi utilizada a versão 2.3 do Medusa, com o módulo FTP.

Para consultar os módulos disponíveis:

```bash
medusa -d
```

Para consultar as opções do módulo FTP:

```bash
medusa -M ftp -q
```

Também foi criada uma wordlist contendo senhas fictícias para os testes:

```text
senha123
admin123
teste123
qwerty123
laboratorio
allcaps123
msfadmin
```

## 3. Validação manual do FTP

Antes da auditoria automatizada, foi realizado um teste manual de autenticação:

```bash
ftp 192.168.56.101
```

Credenciais utilizadas no laboratório:

- Usuário: `msfadmin`
- Senha: `msfadmin`

A autenticação foi realizada com sucesso. Também foi possível executar o comando `ls` e visualizar o conteúdo disponível no servidor FTP.

## 4. Auditoria de autenticação com Medusa

Com o serviço identificado e a wordlist preparada, foi executado o seguinte comando:

```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/wordlist.txt -M ftp
```

**Parâmetros utilizados:**

- `-h`: endereço do host de destino.
- `-u`: usuário utilizado no teste.
- `-P`: arquivo contendo a lista de senhas.
- `-M ftp`: módulo responsável pela autenticação FTP.

### Resultado

Foram realizadas sete tentativas de autenticação.

- Seis tentativas não encontraram uma credencial válida.
- Uma tentativa foi bem-sucedida.

O Medusa identificou a credencial de laboratório:

```text
ACCOUNT FOUND: [ftp]
Host: 192.168.56.101
User: msfadmin
Password: msfadmin
[SUCCESS]
```

O resultado confirmou que a ferramenta conseguiu identificar uma credencial válida utilizando a wordlist.

## 5. Análise e medidas de segurança

O experimento demonstrou como o uso de credenciais padrão ou fracas pode comprometer a segurança de um serviço.

**Medidas de mitigação recomendadas:**

- Substituir senhas padrão por senhas fortes e exclusivas.
- Desabilitar contas e serviços desnecessários.
- Restringir o acesso ao serviço FTP.
- Implementar mecanismos de bloqueio ou limitação de tentativas de autenticação.
- Monitorar registros de acesso e tentativas de login.
- Preferir SFTP ou FTPS para proteger as credenciais durante a transmissão.

## 6. Evidências

As capturas de tela das atividades realizadas estão disponíveis na pasta:

`evidencias/`

As imagens documentam a configuração do ambiente, o reconhecimento com Nmap, os testes de conectividade e a auditoria de autenticação com Medusa.

## 7. Status do projeto

- [x] Configuração do Kali Linux.
- [x] Configuração do Metasploitable 2.
- [x] Configuração da rede Host-only.
- [x] Teste de conectividade entre as máquinas.
- [x] Reconhecimento de serviço com Nmap.
- [x] Preparação da wordlist.
- [x] Validação manual de autenticação FTP.
- [x] Auditoria FTP com Medusa.
- [x] Identificação de credencial válida.
- [x] Registro das evidências no GitHub.
- [ ] Automação de autenticação em formulário web com DVWA.
- [ ] Enumeração de usuários e auditoria SMB.
- [ ] Documentação das etapas restantes.

## Considerações finais

Este laboratório permitiu praticar conceitos de reconhecimento de serviços, análise de vulnerabilidades e auditoria de autenticação.

A atividade também demonstrou a importância de utilizar credenciais seguras e manter serviços de rede devidamente configurados.

Os testes foram realizados em ambiente virtual próprio e isolado, utilizando máquinas destinadas à prática de segurança da informação.

---

**Autor:** Marcelo Junior

**Formação:** DIO — Fundamentos de Cibersegurança
