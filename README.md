### 1. Configuração do ambiente

O laboratório foi configurado utilizando Oracle VirtualBox, com duas máquinas virtuais: Kali Linux e Metasploitable 2.

As máquinas foram conectadas por meio de uma rede Host-Only, permitindo a comunicação entre elas em um ambiente isolado.

**Endereçamento IP:**

- Kali Linux: `192.168.56.101`
- Metasploitable 2: `192.168.56.102`

### 2. Teste de conectividade

Foi realizado um teste utilizando o comando `ping` a partir da Kali Linux em direção à Metasploitable 2.

O resultado apresentou 0% de perda de pacotes, confirmando a comunicação entre as máquinas.

### 3. Identificação de serviços

Foi utilizado o Nmap para identificar os serviços disponíveis no alvo.

Comando executado:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

Foram identificados os seguintes serviços:

- FTP na porta 21;
- HTTP na porta 80;
- NetBIOS/SMB nas portas 139 e 445.

Essa etapa permitiu confirmar que o ambiente está preparado para os testes de autenticação previstos no projeto.

**Evidência:** `images/ResultadoNmap`

### 4. Cenário 1 — Auditoria de autenticação FTP

**Objetivo:** avaliar a resistência do serviço FTP a tentativas de autenticação utilizando combinações de usuários e senhas de teste.

**Alvo:** Metasploitable 2  
**IP:** `192.168.56.102`  
**Porta:** `21/tcp`  
**Ferramenta:** Medusa

Foram criadas wordlists pequenas para simular tentativas de autenticação em um ambiente controlado.

O teste foi executado com o módulo FTP do Medusa, utilizando um número reduzido de tentativas simultâneas.

**Resultado observado:** O Medusa realizou os teste utilizando os usuários e senhas do arquivo Wordlists, e após algumas tentativas em descobrir o login do metasploit, obteve sucesso.

**Validação:** O acesso foi confirmado manualmente com o comando ftp.

**Evidências:**
- `images/ResultadoMedusa`
- `images/ValidacaoFTP`

### Cenário 2 — Auditoria de autenticação Web com DVWA

**Objetivo:** observar como uma aplicação web vulnerável responde a tentativas repetidas de autenticação.

**Aplicação:** Damn Vulnerable Web Application (DVWA)  
**Ambiente:** Metasploitable 2  
**Endereço:** `http://192.168.56.102/dvwa/`

A aplicação foi acessada a partir da Kali Linux, utilizando a rede isolada do laboratório.

O nível de segurança foi configurado como Low para fins de estudo, permitindo observar o comportamento do formulário em um cenário com proteções reduzidas.

**Página analisada:** Brute Force

**Resultado observado:** [Preencher após os testes]

**Recomendações:**
- Implementar limitação de tentativas de login;
- Utilizar autenticação multifator;
- Aplicar controles contra automação;
- Monitorar tentativas de autenticação;
- Evitar mensagens de erro que revelem informações desnecessárias.
