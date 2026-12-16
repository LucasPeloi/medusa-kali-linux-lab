# 📁 Ataque de Força Bruta em Serviço FTP

## Visão Geral

O protocolo **FTP (File Transfer Protocol)** é utilizado para transferência de arquivos entre computadores em uma rede. Apesar de ainda ser encontrado em diversos ambientes, trata-se de um protocolo considerado inseguro quando utilizado sem mecanismos adicionais de proteção, pois transmite credenciais em texto claro.

Neste laboratório foi realizado um ataque de força bruta utilizando a ferramenta **Medusa** contra o serviço FTP disponibilizado pela máquina **Metasploitable 2**.

O objetivo foi compreender como ataques automatizados podem explorar credenciais fracas e demonstrar a importância da adoção de boas práticas de segurança.

---

# Objetivos

Durante esta etapa foram realizados os seguintes procedimentos:

- Verificar o funcionamento do serviço FTP;
- Criar uma lista de usuários e senhas para os testes;
- Automatizar tentativas de autenticação utilizando o Medusa;
- Identificar credenciais válidas;
- Validar manualmente o acesso obtido.

---

# Verificação Inicial

Antes da execução do ataque automatizado foi realizado um teste manual utilizando o cliente FTP.

Essa etapa possui dois objetivos:

- confirmar que o serviço está acessível;
- verificar o comportamento da autenticação.

O acesso com credenciais inválidas foi corretamente recusado pelo servidor.

Essa validação evita executar ataques contra um serviço indisponível ou configurado incorretamente.

---

# Construção das Wordlists

Foram criadas duas wordlists simples para utilização durante o laboratório:

- **users.txt** — contendo possíveis nomes de usuários;
- **pass.txt** — contendo possíveis senhas.

As listas foram mantidas pequenas por se tratar de um ambiente de testes, permitindo reduzir o tempo de execução do ataque.

Em ambientes reais, ferramentas como Medusa costumam ser utilizadas juntamente com wordlists muito maiores, contendo milhares ou até milhões de combinações.

---

# Ataque com Medusa

O comando utilizado foi:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

## Explicação dos parâmetros

| Parâmetro | Descrição |
|-----------|-----------|
| `-h` | Endereço IP do alvo |
| `-U` | Lista de usuários |
| `-P` | Lista de senhas |
| `-M ftp` | Módulo FTP do Medusa |
| `-t 6` | Número de conexões simultâneas |

O Medusa testou automaticamente cada combinação de usuário e senha presente nas listas até localizar credenciais válidas.

---

# Resultado

Durante a execução do ataque foram identificadas credenciais válidas para autenticação no serviço FTP.

Após a descoberta das credenciais, foi realizado um novo acesso manual utilizando o cliente FTP para confirmar o resultado obtido pela ferramenta.

A autenticação foi concluída com sucesso, comprovando que as credenciais encontradas eram válidas.

---

# Riscos Identificados

Este laboratório demonstra como serviços que utilizam senhas fracas ou previsíveis podem ser comprometidos rapidamente.

Os principais riscos observados são:

- acesso não autorizado;
- vazamento de arquivos;
- movimentação lateral dentro da rede;
- obtenção de informações sensíveis;
- comprometimento de outros serviços utilizando as mesmas credenciais.

---

# Medidas de Mitigação

Para reduzir os riscos de ataques semelhantes, recomenda-se:

- utilizar senhas fortes e únicas;
- limitar tentativas consecutivas de login;
- implementar autenticação multifator (quando possível);
- substituir FTP por protocolos seguros, como SFTP ou FTPS;
- monitorar tentativas repetidas de autenticação;
- revisar periodicamente contas de usuários e permissões.

---

# Conclusão

Este experimento demonstrou, de forma prática, como ataques automatizados de força bruta podem comprometer serviços que utilizam credenciais fracas.

Além de compreender o funcionamento da ferramenta Medusa, foi possível observar a importância da adoção de políticas de autenticação robustas e mecanismos de monitoramento para reduzir a superfície de ataque em ambientes corporativos.
