# FTP Security Lab

> Um laboratório prático de análise de segurança e auditoria de autenticação FTP.

Este projeto documenta a montagem de um ambiente controlado para estudar reconhecimento de serviços, autenticação FTP e identificação de possíveis fragilidades em configurações de rede.

A proposta é trabalhar diretamente com ferramentas utilizadas em auditorias de segurança, registrar os resultados obtidos e compreender como reduzir os riscos identificados.

## 01. Ambiente de laboratório

O ambiente foi construído no Oracle VirtualBox, utilizando duas máquinas virtuais conectadas por uma rede isolada (*Host-only*).

| Máquina | Sistema | Endereço IP |
|---|---|---|
| Máquina de análise | Kali Linux | `192.168.56.102` |
| Máquina de testes | Metasploitable 2 | `192.168.56.101` |

**Isolamento:** os testes são realizados exclusivamente entre as máquinas virtuais do laboratório.

## 02. Ferramentas utilizadas

- **Nmap:** reconhecimento de portas e identificação de serviços.
- **Medusa:** auditoria de autenticação.
- **FTP:** protocolo utilizado como objeto de estudo.
- **VirtualBox:** virtualização e isolamento do ambiente.

## 03. Reconhecimento inicial

O primeiro passo foi verificar a conectividade entre as máquinas e identificar os serviços disponíveis no alvo.

Comando utilizado:

```bash
ping -c 4 192.168.56.101
```

Para identificar o serviço FTP:

```bash
nmap -sV -p 21 192.168.56.101
```

### Resultado encontrado

| Informação | Resultado |
|---|---|
| Host | `192.168.56.101` |
| Porta | `21/tcp` |
| Estado | Open |
| Serviço | FTP |
| Versão | vsftpd 2.3.4 |

A porta 21 estava aberta, indicando que o serviço FTP estava disponível para análise.

## 04. Preparação do Medusa

O Medusa foi utilizado como ferramenta de auditoria de autenticação.

Versão instalada: `2.3`

Verificação dos módulos disponíveis:

```bash
medusa -d
```

Consulta das opções do módulo FTP:

```bash
medusa -M ftp -q
```

O módulo `ftp.mod` foi localizado e suas opções foram verificadas.

Também foi criada uma pequena wordlist com senhas fictícias para uso no laboratório.

## 05. Validação manual do FTP

Antes da auditoria automatizada, foi realizada uma conexão manual para verificar o funcionamento do serviço.

```bash
ftp 192.168.56.101
```

A autenticação de laboratório foi realizada com sucesso.

O comando `ls` confirmou que o servidor permitia listar o diretório remoto, retornando uma pasta chamada `vulnerable`.

## 06. Evidências

As capturas de tela registram as etapas executadas durante a montagem e validação do ambiente.

As imagens serão organizadas em:

`evidencias/`

## 07. Próximas etapas

- [x] Preparação das máquinas virtuais.
- [x] Configuração da rede isolada.
- [x] Teste de conectividade.
- [x] Reconhecimento do serviço FTP com Nmap.
- [x] Instalação e verificação do Medusa.
- [x] Criação da wordlist.
- [x] Validação manual do FTP.
- [ ] Auditoria controlada de autenticação.
- [ ] Análise do DVWA.
- [ ] Enumeração e análise do SMB.
- [ ] Recomendações de mitigação.

## 08. Considerações de segurança

O ambiente utiliza uma máquina intencionalmente vulnerável. Por isso, permanece isolado de redes externas.

O objetivo é compreender técnicas de auditoria e, principalmente, identificar medidas que ajudam a proteger serviços de autenticação.

---

**Autor:** MarceloJr25  
**Formação:** Digital Innovation One — DIO  
**Projeto:** Laboratório prático de cibersegurança
