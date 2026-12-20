## Auditoria de autenticação FTP com Medusa

Após identificar o serviço FTP ativo na máquina Metasploitable 2, foi realizada uma auditoria controlada utilizando o Medusa.

**Configuração do teste:**
- Ferramenta: Medusa 2.3
- Módulo: FTP
- Host: `192.168.56.101`
- Usuário testado: `msfadmin`
- Wordlist: `wordlist.txt`

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/wordlist.txt -M ftp
```

**Resultado:**

O Medusa realizou sete tentativas de autenticação. Seis falharam e uma foi bem-sucedida, identificando a credencial padrão do laboratório.

A ferramenta retornou `ACCOUNT FOUND` e `SUCCESS`, confirmando a autenticação.

**Análise de segurança:**

O teste demonstrou como credenciais padrão ou fracas podem comprometer a segurança de serviços FTP.

**Medidas de mitigação:**
- Substituir credenciais padrão por senhas fortes e exclusivas.
- Desabilitar contas desnecessárias.
- Restringir o acesso ao serviço FTP.
- Preferir SFTP ou FTPS para proteger as credenciais em trânsito.
- Monitorar tentativas repetidas de autenticação.

**Evidência:** `evidencias/medusa-ftp-success.png`
