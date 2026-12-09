# Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático da [Digital Innovation One (DIO)](https://www.dio.me/), com o objetivo de estudar e simular ataques de força bruta em um ambiente controlado, utilizando ferramentas de segurança ofensiva.

A atividade envolveu a utilização do Kali Linux, da ferramenta Medusa e de máquinas virtuais vulneráveis, permitindo explorar técnicas de autenticação, enumeração de usuários e tentativas automatizadas de acesso.

Os testes foram realizados com finalidade exclusivamente educacional, em ambiente isolado e autorizado.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Praticar auditorias de segurança em serviços de rede.
- Utilizar ferramentas do Kali Linux para testes de autenticação.
- Explorar técnicas de enumeração de usuários e password spraying.
- Identificar vulnerabilidades relacionadas ao uso de senhas fracas.
- Documentar procedimentos técnicos e propor medidas de mitigação.

## 3. Ambiente Utilizado

O laboratório foi planejado para utilizar máquinas virtuais no VirtualBox, com uma rede isolada para permitir a comunicação entre os ambientes de teste.

**Ferramentas e tecnologias:**

- Kali Linux
- Metasploitable 2
- DVWA (Damn Vulnerable Web Application)
- Medusa
- VirtualBox

## 4. Desenvolvimento do Laboratório

Nesta seção serão documentadas as etapas de configuração do ambiente, os comandos utilizados, os testes realizados e os resultados obtidos.

# Cenário 1 – Ataque de Força Bruta em FTP

## Objetivo

Realizar uma simulação de ataque de força bruta contra o serviço FTP da máquina Metasploitable 2, utilizando Kali Linux e a ferramenta Medusa, com o objetivo de identificar credenciais válidas.

## Ferramentas utilizadas

- Kali Linux
- Metasploitable 2
- Medusa
- Nmap
- VirtualBox

## Execução

**1. Verificação de rede**

```bash
ip a
ping -c 4 192.168.56.102
```

Verificação das interfaces de rede e da conectividade com a máquina de destino.

**2. Identificação dos serviços**

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
```

Verificação das portas e identificação dos serviços disponíveis, incluindo o FTP (porta 21).

**3. Criação dos diretórios**

```bash
mkdir -p ~/auditoria-autenticacao/wordlists
mkdir -p ~/auditoria-autenticacao/results
```

Organização dos arquivos utilizados na auditoria.

**4. Criação das wordlists**

```bash
nano ~/auditoria-autenticacao/wordlists/users.txt
nano ~/auditoria-autenticacao/wordlists/passwords.txt
```

Criação das listas de usuários e senhas utilizadas nos testes.

**5. Execução do ataque com Medusa**

```bash
medusa -h 192.168.56.102 -U ~/auditoria-autenticacao/wordlists/users.txt -P ~/auditoria-autenticacao/wordlists/passwords.txt -M ftp -t 2 -f -O ~/auditoria-autenticacao/results/audit.txt
```

Execução de tentativas automatizadas de autenticação no serviço FTP.

- `-h`: endereço IP do alvo.
- `-U`: lista de usuários.
- `-P`: lista de senhas.
- `-M ftp`: módulo FTP.
- `-t 2`: duas tarefas paralelas.
- `-f`: interrompe após encontrar uma credencial válida.
- `-O`: arquivo de saída dos resultados.

**6. Validação do acesso**

```bash
ftp 192.168.56.102
```

Conexão manual ao serviço FTP para validar as credenciais identificadas.

## Resultado obtido

O teste foi bem-sucedido. Foi identificada uma combinação válida de usuário e senha, posteriormente utilizada para validar o acesso ao serviço FTP.

## Aprendizados

- Reconhecimento de serviços com Nmap.
- Criação e utilização de wordlists.
- Execução de testes de força bruta com Medusa.
- Identificação de riscos relacionados a senhas fracas.

## Recomendações de segurança

- Utilizar senhas fortes e exclusivas.
- Limitar tentativas de autenticação.
- Monitorar logs de acesso.
- Restringir o acesso ao serviço FTP.
- Priorizar protocolos seguros, como SFTP.

# Cenário 2 – Automação de Tentativas em Formulário Web (DVWA)

## Objetivo

Realizar testes automatizados de autenticação no formulário de login da aplicação DVWA (Damn Vulnerable Web Application), utilizando a ferramenta Medusa para identificar credenciais válidas.

## Execução

**1. Acesso ao formulário web**

Foi acessada a página de login do DVWA pelo navegador Firefox:

```text
http://192.168.56.102/dvwa/login.php
```

Inicialmente, foram realizadas algumas tentativas manuais com diferentes senhas, porém não foi possível efetuar o login.

**2. Execução dos testes com Medusa**

Para automatizar as tentativas de autenticação, foi utilizado o seguinte comando:

```bash
medusa -h 192.168.56.102 -U auditoria-autenticacao/wordlists/users.txt -P auditoria-autenticacao/wordlists/passwords.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=login failed' -t 6
```

**Explicação dos principais parâmetros:**

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo os nomes de usuários.
- `-P`: arquivo contendo as senhas.
- `-M http`: seleciona o módulo HTTP.
- `-m PAGE`: indica o caminho da página de login.
- `-m FORM`: define os campos enviados pelo formulário.
- `^USER^`: representa o usuário testado.
- `^PASS^`: representa a senha testada.
- `-m FAIL`: define a mensagem que indica falha na autenticação.
- `-t 6`: define seis tarefas paralelas.

## Resultado obtido

As tentativas manuais iniciais não permitiram realizar o login. Em seguida, foi utilizada a ferramenta Medusa para automatizar os testes de autenticação no formulário web, identificando senhas de acesso legíveis.

## Aprendizados

- Identificação de formulários de autenticação web.
- Utilização do Medusa para automatizar tentativas de login.
- Compreensão dos parâmetros utilizados em testes de autenticação HTTP.
- Importância de mecanismos de proteção contra tentativas automatizadas.

## Recomendações de segurança

- Implementar limites de tentativas de login.
- Utilizar CAPTCHA após tentativas suspeitas.
- Adotar senhas fortes.
- Implementar mecanismos de bloqueio temporário.
- Monitorar tentativas de autenticação nos registros da aplicação.

# Cenário 3 – Password Spraying em SMB com Enumeração de Usuários

## Objetivo

Realizar a enumeração de usuários e simular um ataque de Password Spraying contra o serviço SMB da máquina Metasploitable 2, utilizando o Kali Linux e a ferramenta Medusa.

## Execução

**1. Enumeração de usuários e informações SMB**

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

Utiliza a ferramenta Enum4linux para coletar informações sobre o serviço SMB, incluindo possíveis usuários e compartilhamentos disponíveis.

- `-a`: executa uma enumeração abrangente.
- `|`: direciona a saída do comando.
- `tee`: exibe o resultado no terminal e salva uma cópia no arquivo `enum4_output.txt`.

**2. Criação da lista de usuários**

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

Cria o arquivo `smb_users.txt` com os nomes de usuários utilizados durante os testes.

**3. Criação da lista de senhas**

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

Cria o arquivo `senhas_spray.txt` com as senhas utilizadas nas tentativas de autenticação.

**4. Execução do Password Spraying com Medusa**

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

Executa tentativas automatizadas de autenticação no serviço SMB.

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo os usuários.
- `-P`: arquivo contendo as senhas.
- `-M smbnt`: seleciona o módulo de autenticação SMB.
- `-t 2`: define duas tarefas paralelas.
- `-T 50`: define o limite de tentativas de autenticação.

**5. Verificação dos compartilhamentos SMB**

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Utiliza o cliente SMB para listar os compartilhamentos disponíveis na máquina de destino, utilizando o usuário `msfadmin`.

## Resultado obtido

Nesta etapa, foram realizadas a enumeração de informações SMB, a criação de listas de usuários e senhas e as tentativas automatizadas de autenticação com Medusa.

O comando `smbclient` foi utilizado para verificar os compartilhamentos disponíveis.

## Aprendizados

- Utilização do Enum4linux para enumeração SMB.
- Identificação de possíveis usuários do sistema.
- Criação de wordlists no terminal Linux.
- Compreensão da técnica de Password Spraying.
- Utilização do Medusa para testes de autenticação SMB.
- Verificação de compartilhamentos com smbclient.

## Recomendações de segurança

- Utilizar senhas fortes e evitar credenciais previsíveis.
- Implementar políticas contra tentativas excessivas de autenticação.
- Restringir o acesso aos compartilhamentos.
- Desabilitar contas desnecessárias.
