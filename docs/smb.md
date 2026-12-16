# 🖥️ Enumeração SMB e Password Spraying

## Visão Geral

O **SMB (Server Message Block)** é um protocolo amplamente utilizado em ambientes Windows para compartilhamento de arquivos, impressoras e outros recursos da rede.

Por estar presente em grande parte das infraestruturas corporativas, o SMB é frequentemente um dos primeiros serviços analisados durante testes de segurança autorizados.

Neste laboratório foram realizadas duas etapas principais:

- enumeração de usuários utilizando o **Enum4linux**;
- ataque de **Password Spraying** utilizando o **Medusa**.

O objetivo foi compreender como informações obtidas durante a enumeração podem ser utilizadas em ataques de autenticação e reforçar a importância da adoção de controles de segurança.

---

# Objetivos

Durante esta etapa foram realizados os seguintes procedimentos:

- Identificar informações disponíveis através do serviço SMB;
- Enumerar usuários existentes no sistema;
- Criar listas de usuários e senhas;
- Executar um ataque de Password Spraying;
- Validar as credenciais obtidas utilizando o smbclient.

---

# Enumeração com Enum4linux

Antes de realizar qualquer tentativa de autenticação foi executado o **Enum4linux**.

Essa ferramenta permite coletar diversas informações expostas por serviços SMB, como:

- usuários existentes;
- grupos;
- compartilhamentos;
- informações do domínio;
- políticas de senha (quando disponíveis).

A enumeração é uma das etapas mais importantes de um teste de segurança, pois fornece informações que podem ser utilizadas nas fases seguintes da avaliação.

---

# Resultado da Enumeração

Durante a execução do laboratório foi possível identificar diversos usuários existentes na máquina vulnerável.

Esses usuários foram posteriormente utilizados para a construção da wordlist empregada durante o ataque de Password Spraying.

Esse processo demonstra como uma etapa de reconhecimento pode aumentar significativamente a eficiência de um ataque de autenticação.

---

# Construção das Wordlists

Com base nas informações obtidas durante a enumeração, foram preparadas duas listas:

- **smb_users.txt** — contendo os usuários identificados;
- **senhas_spray.txt** — contendo um conjunto reduzido de senhas para o teste.

O objetivo foi simular um cenário onde um atacante possui conhecimento prévio sobre os usuários da organização.

---

# Password Spraying

Após a preparação das listas foi executado o ataque utilizando o Medusa.

Diferentemente de um ataque tradicional de força bruta, o Password Spraying busca reduzir as chances de bloqueio de contas.

Em vez de testar muitas senhas para um único usuário, a técnica utiliza uma mesma senha para vários usuários diferentes.

Esse comportamento dificulta mecanismos de detecção baseados apenas na quantidade de falhas de autenticação de uma única conta.

---

# Diferença entre Brute Force e Password Spraying

Embora ambas sejam técnicas de ataque contra autenticação, elas possuem objetivos e comportamentos diferentes.

| Brute Force | Password Spraying |
|-------------|-------------------|
| Muitas senhas para um único usuário | Uma ou poucas senhas para diversos usuários |
| Maior probabilidade de bloquear contas | Menor probabilidade de bloqueio |
| Mais fácil de detectar | Mais discreto |
| Bastante utilizado contra contas específicas | Bastante utilizado em ambientes corporativos |

Essa diferença torna o Password Spraying uma técnica relevante durante avaliações de segurança em redes corporativas.

---

# Resultado

Durante o laboratório foram identificadas credenciais válidas para acesso ao serviço SMB.

Após a descoberta das credenciais, foi realizada uma validação utilizando o **smbclient**.

O acesso ao compartilhamento foi concluído com sucesso, confirmando que as credenciais identificadas pelo Medusa eram válidas.

Essa etapa é importante para garantir que o resultado apresentado pela ferramenta corresponde a um acesso funcional.

---

# Riscos Identificados

A combinação entre enumeração de usuários e senhas fracas pode permitir que um invasor obtenha acesso inicial a uma rede corporativa.

Entre os principais riscos estão:

- acesso não autorizado a compartilhamentos de rede;
- vazamento de informações confidenciais;
- movimentação lateral entre máquinas;
- escalonamento de privilégios;
- comprometimento do ambiente corporativo.

Esses riscos tornam o SMB um dos serviços que exigem maior atenção por parte das equipes de Segurança da Informação.

---

# Medidas de Mitigação

As principais medidas para reduzir esse tipo de risco incluem:

- autenticação multifator (MFA), quando aplicável;
- políticas de senha forte;
- bloqueio temporário após múltiplas tentativas de autenticação;
- monitoramento contínuo de eventos de login;
- revisão periódica de contas de usuários;
- desativação de contas inativas;
- aplicação do princípio do menor privilégio;
- auditoria dos compartilhamentos SMB;
- utilização de soluções SIEM para correlação de eventos.

---

# Conclusão

Este laboratório demonstrou como informações obtidas durante a fase de enumeração podem aumentar significativamente a eficiência de ataques de autenticação.

Além da utilização do Medusa, foi possível compreender a importância da coleta de informações prévias, da construção de wordlists direcionadas e da validação dos resultados obtidos.

A atividade também reforçou a necessidade de implementar controles de segurança capazes de dificultar ataques automatizados e reduzir a exposição de informações sensíveis em serviços SMB.