# 🔐 Medusa Security Lab

![Platform](https://img.shields.io/badge/Platform-Kali_Linux-blue?logo=kalilinux)
![Tool](https://img.shields.io/badge/Tool-Medusa-red)
![Target](https://img.shields.io/badge/Target-Metasploitable_2-orange)
![Application](https://img.shields.io/badge/Application-DVWA-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

Projeto desenvolvido durante a formação de **Cybersecurity da DIO**, com o objetivo de estudar ataques de autenticação utilizando a ferramenta **Medusa** em um ambiente totalmente controlado.

O laboratório foi montado utilizando **Kali Linux**, **Metasploitable 2**, **DVWA (Damn Vulnerable Web Application)** e **VirtualBox**, permitindo simular ataques de força bruta contra diferentes serviços e compreender suas vulnerabilidades e possíveis medidas de mitigação.

---

## 📖 Sobre o Projeto

Este repositório documenta um laboratório prático de Segurança da Informação desenvolvido para demonstrar técnicas de auditoria de autenticação em um ambiente controlado.

Durante o laboratório foram realizados ataques simulados utilizando a ferramenta Medusa contra serviços FTP, aplicações Web (DVWA) e SMB, sempre em máquinas propositalmente vulneráveis e destinadas ao aprendizado.

Além da execução dos testes, o projeto apresenta a metodologia utilizada, evidências das etapas executadas e recomendações de mitigação para reduzir os riscos desse tipo de ataque.

---

## 📌 Resumo

Neste laboratório foram executadas as seguintes atividades:

| Etapa | Status |
|--------|--------|
| Configuração do laboratório | ✅ |
| Teste de conectividade | ✅ |
| Enumeração com Nmap | ✅ |
| Ataque FTP | ✅ |
| Ataque HTTP (DVWA) | ✅ |
| Enumeração SMB | ✅ |
| Password Spraying | ✅ |
| Validação dos acessos | ✅ |
| Documentação técnica | ✅ |

---

## 📚 Índice

- [Objetivos](#objetivos)
- [Ambiente do Laboratório](#ambiente-do-laboratorio)
- [Ferramentas Utilizadas](#ferramentas-utilizadas)
- [Topologia](#topologia)
- [Teste de Conectividade](#teste-de-conectividade)
- [Enumeração de Serviços](#enumeracao-de-servicos)
- [Ataque FTP](#ataque-ftp)
- [Ataque ao Formulário Web (DVWA)](#ataque-dvwa)
- [Enumeração SMB](#enumeracao-smb)
- [Password Spraying](#password-spraying)
- [Resultados Obtidos](#resultados-obtidos)
- [Medidas de Mitigação](#medidas-de-mitigacao)
- [Lições Aprendidas](#licoes-aprendidas)
- [Competências Demonstradas](#competencias-demonstradas)
- [Aviso Legal](#aviso-legal)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Sobre o Autor](#sobre-o-autor)
- [Referências](#referencias)

---

<h1 id="objetivos">🎯 Objetivos</h1>

Este laboratório teve como objetivo:

- Configurar um ambiente de testes utilizando VirtualBox;
- Identificar serviços disponíveis na máquina vulnerável;
- Executar ataques de força bruta utilizando Medusa;
- Validar credenciais obtidas;
- Estudar ataques contra FTP, HTTP e SMB;
- Documentar todas as etapas do processo;
- Compreender formas de mitigação desses ataques.

---

<h1 id="ambiente-do-laboratorio">🖥️ Ambiente do Laboratório</h1>

| Máquina | Sistema Operacional | IP | Função |
|----------|--------------------|----|--------|
| Kali Linux | Kali Linux | 192.168.56.xxx | Máquina Atacante |
| Metasploitable 2 | Ubuntu Linux | 192.168.56.101 | Máquina Vulnerável |

Rede utilizada:

- Host-Only Adapter (VirtualBox)

---

<h1 id="ferramentas-utilizadas">🛠️ Ferramentas Utilizadas</h1>

| Ferramenta | Finalidade |
|------------|------------|
| Kali Linux | Sistema operacional da máquina atacante |
| Medusa | Ataques de autenticação (Brute Force e Password Spraying) |
| Nmap | Enumeração de portas e serviços |
| Enum4linux | Enumeração de usuários e compartilhamentos SMB |
| FTP | Serviço utilizado nos testes de autenticação |
| DVWA | Aplicação web vulnerável para testes |
| SMBClient | Validação das credenciais SMB encontradas |
| VirtualBox | Virtualização do ambiente de laboratório |

---

<h1 id="topologia">🌐 Topologia</h1>

```
                    Host-Only Network

┌──────────────────────┐          ┌──────────────────────────┐
│      Kali Linux      │──────────│     Metasploitable 2     │
│   Máquina Atacante   │          │    Máquina Vulnerável    │
│                      │          │                          │
│ Medusa               │          │ FTP                      │
│ Nmap                 │          │ DVWA                     │
│ Enum4linux           │          │ SMB                      │
└──────────────────────┘          └──────────────────────────┘
```

---

<h1 id="teste-de-conectividade">📡 Teste de Conectividade</h1>

Antes de iniciar os testes foi realizada a verificação da comunicação entre as máquinas utilizando o protocolo ICMP.

Comando utilizado:

```bash
ping -c 3 192.168.56.101
```

Resultado:

![Ping](images/01-ping.png)

A comunicação foi estabelecida com sucesso, confirmando que ambas as máquinas estavam na mesma rede.

---

<h1 id="enumeracao-de-servicos">🔎 Enumeração de Serviços</h1>

Após confirmar a conectividade, foi realizado um reconhecimento inicial utilizando o Nmap.

Comando:

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.101
```

Resultado:

![Nmap](images/02-nmap.png)

Serviços identificados:

| Porta | Serviço |
|--------|----------|
|21|FTP|
|22|SSH|
|80|HTTP|
|139|NetBIOS|
|445|SMB|

A enumeração permitiu identificar os serviços que seriam utilizados durante os testes de autenticação.

---

<h1 id="ataque-ftp">📁 Ataque FTP</h1>

## Teste Manual

Antes da automação foi realizado um teste manual para verificar o funcionamento do serviço FTP.

![FTP](images/03-ftp-login-failed.png)

O acesso foi corretamente negado para credenciais inválidas.

---

## Construção das Wordlists

Foram criadas listas simples de usuários e senhas para utilização nos testes.

![Wordlists](images/04-wordlists.png)

---

## Brute Force com Medusa

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Resultado:

![Medusa FTP](images/05-medusa-ftp.png)

O Medusa conseguiu identificar credenciais válidas para o serviço FTP.

---

## Validação

Após a descoberta das credenciais, foi realizado um novo login manual para validar o resultado.

![FTP Success](images/06-ftp-success.png)

O acesso foi realizado com sucesso.

---

<h1 id="ataque-dvwa">🌐 Ataque ao Formulário Web (DVWA)</h1>

Inicialmente foi realizada a inspeção da requisição HTTP do formulário de login utilizando as ferramentas do navegador.

![DVWA](images/07-dvwa-form.png)

Essa etapa permitiu identificar:

- método HTTP utilizado;
- parâmetros enviados;
- comportamento da aplicação após falha de autenticação.

---

## Ataque com Medusa

Após identificar os parâmetros necessários, foi executado o ataque automatizado utilizando o Medusa.

Resultado:

![HTTP](images/08-medusa-http.png)

O ambiente vulnerável apresentou múltiplas credenciais válidas, demonstrando a ausência de mecanismos eficientes de proteção contra ataques de autenticação.

---

<h1 id="enumeracao-smb">🖥️ Enumeração SMB</h1>

Antes do Password Spraying foi realizada a enumeração de usuários utilizando o Enum4linux.

Execução:

![Enum4linux](images/09-enum4linux-execution.png)

Usuários identificados:

![Users](images/10-enum4linux-users.png)

A enumeração permitiu identificar diversas contas existentes no sistema, que posteriormente foram utilizadas durante os testes de autenticação.

---

<h1 id="password-spraying">🔐 Password Spraying</h1>

Foram criadas novas listas específicas para o ataque.

![Wordlists SMB](images/11-smb-wordlists.png)

Em seguida foi executado o Password Spraying.

![Password Spraying](images/12-password-spraying.png)

Durante o teste foi possível identificar credenciais válidas para acesso ao serviço SMB.

---

## Validação do Acesso

Após a identificação das credenciais foi realizada uma conexão utilizando o smbclient.

![SMBClient](images/13-smbclient-success.png)

O acesso foi validado com sucesso.

---

<h1 id="resultados-obtidos">📊 Resultados Obtidos</h1>

| Serviço | Técnica | Resultado |
|----------|---------|-----------|
| FTP | Brute Force | ✅ Credenciais válidas encontradas |
| HTTP (DVWA) | Brute Force em formulário Web | ✅ Credenciais válidas encontradas |
| SMB | Password Spraying | ✅ Credenciais válidas encontradas |

---

<h1 id="medidas-de-mitigacao">🛡️ Medidas de Mitigação</h1>

As seguintes medidas ajudam a reduzir significativamente os riscos de ataques de autenticação:

- Implementação de MFA (Autenticação Multifator);
- Políticas de senha forte;
- Bloqueio temporário após múltiplas tentativas inválidas;
- Rate Limiting;
- CAPTCHA em aplicações Web;
- Monitoramento contínuo através de SIEM;
- Auditoria de logs;
- Utilização de protocolos seguros como SFTP em substituição ao FTP;
- Desativação de contas não utilizadas;
- Princípio do menor privilégio.

---

<h1 id="licoes-aprendidas">📖 Lições Aprendidas</h1>

Durante este laboratório foi possível compreender:

- importância da enumeração de serviços;
- identificação de usuários existentes;
- construção de wordlists;
- utilização da ferramenta Medusa;
- diferenças entre Brute Force e Password Spraying;
- validação das credenciais obtidas;
- principais medidas defensivas contra ataques de autenticação.

Além da execução prática dos ataques, o laboratório reforçou a importância da implementação de controles de segurança capazes de dificultar ou impedir esse tipo de ameaça.

---

<h1 id="competencias-demonstradas">💼 Competências Demonstradas</h1>

Durante este projeto foram praticadas as seguintes habilidades:

- Configuração de laboratório em VirtualBox;
- Reconhecimento de serviços utilizando Nmap;
- Enumeração de usuários com Enum4linux;
- Construção de Wordlists;
- Ataques de autenticação utilizando Medusa;
- Password Spraying;
- Validação de credenciais obtidas;
- Documentação técnica em Markdown;
- Identificação de vulnerabilidades;
- Recomendações de mitigação.

---

<h1 id="aviso-legal">⚠️ Aviso Legal</h1>

Este projeto foi desenvolvido exclusivamente para fins educacionais em um ambiente controlado utilizando máquinas propositalmente vulneráveis.

Nenhum teste foi realizado contra sistemas de terceiros ou sem autorização.

---

<h1 id="estrutura-do-projeto">📁 Estrutura do Projeto</h1>

```text
medusa-security-lab
│
├── README.md
├── LICENSE
├── docs
├── images
└── wordlists
```

---

<h1 id="sobre-o-autor">👨‍💻 Sobre o Autor</h1>

**Lucas Peloi**

Estudante de Engenharia de Software com foco em Segurança da Informação e interesse em Blue Team, SOC e Cloud Security.

- GitHub: https://github.com/LucasPeloi
- LinkedIn: (adicione quando estiver atualizado)

Projeto desenvolvido durante a Formação em Cybersecurity da Digital Innovation One (DIO).

---

<h1 id="referencias">📚 Referências</h1>

- Kali Linux – https://www.kali.org/
- Medusa – http://foofus.net/jmk/medusa/medusa.html
- Nmap – https://nmap.org/
- DVWA – https://github.com/digininja/DVWA
- Digital Innovation One – https://www.dio.me/
