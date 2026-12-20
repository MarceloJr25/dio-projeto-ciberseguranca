# Projeto de Cibersegurança — DIO

Laboratórios práticos de cibersegurança desenvolvidos como parte dos desafios da formação da Digital Innovation One (DIO).

## Objetivos

- Praticar conceitos de segurança da informação.
- Conhecer ferramentas de análise e auditoria de redes.
- Identificar serviços e possíveis vulnerabilidades.
- Desenvolver simulações educativas de ameaças.
- Aplicar conceitos de análise de vulnerabilidades e mitigação.

## Projeto 1 — Laboratório com Kali Linux, Metasploitable 2 e Medusa

### Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema de análise | Kali Linux |
| Sistema vulnerável | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-only |
| IP do Kali | 192.168.56.102 |
| IP do Metasploitable | 192.168.56.101 |

### Ferramentas

- Nmap: identificação de hosts, portas e serviços.
- Medusa: ferramenta de auditoria de autenticação.
- FTP: serviço utilizado na primeira etapa do laboratório.

### Atividades realizadas

- [x] Criação das máquinas virtuais.
- [x] Configuração da rede Host-only.
- [x] Teste de conectividade entre as máquinas.
- [x] Identificação do serviço FTP com Nmap.
- [x] Verificação do módulo FTP do Medusa.
- [x] Criação de uma wordlist de laboratório.
- [x] Teste manual de autenticação FTP.
- [ ] Auditoria controlada de autenticação com Medusa.
- [ ] Testes com DVWA.
- [ ] Enumeração e auditoria SMB.
- [ ] Documentação das medidas de mitigação.

### Primeiro reconhecimento de rede

Comando utilizado:

```bash
nmap -sV -p 21 192.168.56.101
```

Resultado observado:

- Porta: 21/tcp
- Estado: open
- Serviço: FTP
- Versão identificada: vsftpd 2.3.4

### Medusa

Versão instalada: 2.3.

Módulo FTP identificado: ftp.mod.

Comandos utilizados para verificar a ferramenta:

```bash
medusa -d
medusa -M ftp -q
```

### Evidências

As capturas de tela das atividades serão organizadas na pasta `evidencias/`.

## Projeto 2 — Simulação de malware com Python

Status: planejado.

Objetivos:
- Desenvolver uma simulação educativa de ransomware.
- Criar uma demonstração visível de captura de teclas, sem furtividade ou envio de dados.
- Documentar mecanismos de defesa e prevenção.

## Projeto 3 — Agente de IA para análise de vulnerabilidades

Status: planejado.

Objetivos:
- Desenvolver uma skill de análise de vulnerabilidades.
- Identificar problemas em códigos vulneráveis.
- Recomendar correções seguindo boas práticas de AppSec.
- Documentar testes e resultados.

## Segurança e escopo

Todas as atividades práticas são realizadas em ambiente virtual isolado e controlado, utilizando máquinas destinadas a testes de segurança.

Nenhum sistema de terceiros é alvo das atividades.

## Aprendizados

Este repositório documenta a evolução prática dos conhecimentos em cibersegurança, incluindo reconhecimento de rede, identificação de serviços, auditoria de autenticação, análise de vulnerabilidades e mitigação.

---

**Autor:** MarceloJr25  
**Formação:** Digital Innovation One (DIO)
