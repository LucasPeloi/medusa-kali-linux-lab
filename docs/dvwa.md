# 🌐 Ataque de Força Bruta em Formulário Web (DVWA)

## Visão Geral

O **DVWA (Damn Vulnerable Web Application)** é uma aplicação web desenvolvida especificamente para estudos de Segurança da Informação. Seu objetivo é fornecer um ambiente controlado onde seja possível praticar testes de segurança e compreender vulnerabilidades comuns encontradas em aplicações web.

Nesta etapa do laboratório foi utilizado o **Medusa** para automatizar tentativas de autenticação contra o formulário de login do DVWA, simulando um ataque de força bruta em uma aplicação web.

Diferentemente do ataque realizado contra o serviço FTP, foi necessário compreender como o formulário enviava as informações ao servidor antes de configurar corretamente a ferramenta.

---

# Objetivos

Durante esta etapa foram realizados os seguintes procedimentos:

- Identificar o funcionamento do formulário de autenticação;
- Analisar a requisição HTTP enviada ao servidor;
- Configurar corretamente o módulo `web-form` do Medusa;
- Automatizar tentativas de autenticação;
- Validar os resultados obtidos.

---

# Análise do Formulário

Antes da execução do ataque foi realizada uma análise do formulário de login utilizando as ferramentas de desenvolvedor do navegador.

Essa etapa permitiu identificar informações importantes para a configuração do Medusa, como:

- método HTTP utilizado;
- URL responsável pelo processamento do login;
- parâmetros enviados pelo formulário;
- comportamento da aplicação quando ocorre falha na autenticação.

Essas informações são fundamentais para que a ferramenta consiga reproduzir corretamente as requisições realizadas por um usuário legítimo.

---

# Configuração do Medusa

Após compreender o funcionamento do formulário, foi possível configurar o Medusa utilizando o módulo destinado a aplicações web.

Durante a configuração foram informados:

- endereço do servidor;
- caminho da página de login;
- listas de usuários e senhas;
- parâmetros utilizados pelo formulário;
- mensagem de erro apresentada quando a autenticação falha.

Essas informações permitem que o Medusa diferencie tentativas bem-sucedidas de tentativas inválidas.

---

# Execução do Ataque

Após a configuração, o Medusa iniciou automaticamente o envio de requisições HTTP utilizando diferentes combinações de usuários e senhas presentes nas wordlists.

Cada resposta recebida do servidor foi analisada pela ferramenta para verificar se o login havia sido realizado com sucesso ou se a aplicação retornava uma mensagem de erro.

Esse processo foi repetido até que fossem encontradas credenciais válidas.

---

# Resultado

Durante a execução do laboratório, o Medusa conseguiu identificar múltiplas combinações válidas de usuário e senha disponibilizadas pelo ambiente vulnerável.

Esse comportamento é esperado no DVWA, pois a aplicação foi desenvolvida especificamente para fins educacionais e contém vulnerabilidades intencionais.

Após a identificação das credenciais, foi possível confirmar que o processo de autenticação havia sido realizado com sucesso.

---

# Diferenças em Relação ao Ataque FTP

Embora ambos utilizem a técnica de força bruta, existem diferenças importantes entre um ataque contra um serviço FTP e um formulário web.

| FTP | Formulário Web |
|------|----------------|
| Utiliza protocolo FTP | Utiliza protocolo HTTP/HTTPS |
| Comunicação direta com o serviço | Comunicação através de uma aplicação web |
| Configuração simples | Configuração mais detalhada |
| Não depende de parâmetros HTTP | Necessita identificar parâmetros do formulário |
| Não possui páginas HTML | Depende do comportamento da aplicação |

Essa comparação evidencia que ataques contra aplicações web normalmente exigem uma etapa adicional de reconhecimento antes da automação.

---

# Riscos Identificados

Caso uma aplicação web não possua mecanismos de proteção adequados, ataques de força bruta podem resultar em:

- acesso não autorizado;
- comprometimento de contas de usuários;
- vazamento de informações sensíveis;
- escalonamento de privilégios;
- comprometimento de aplicações corporativas.

Esses riscos aumentam significativamente quando usuários reutilizam senhas em diferentes sistemas.

---

# Medidas de Mitigação

Para reduzir os riscos desse tipo de ataque, recomenda-se:

- implementar autenticação multifator (MFA);
- aplicar políticas de senha forte;
- limitar tentativas consecutivas de login;
- utilizar CAPTCHA após múltiplas falhas;
- aplicar Rate Limiting;
- monitorar eventos de autenticação;
- registrar logs de acesso;
- implementar mecanismos de detecção de ataques automatizados.

---

# Conclusão

Este laboratório demonstrou que ataques contra aplicações web exigem um entendimento maior sobre o funcionamento do processo de autenticação.

Além da utilização do Medusa, foi necessário analisar o comportamento do formulário, identificar os parâmetros corretos e compreender como a aplicação respondia às tentativas de login.

Essa etapa reforça a importância da segurança no desenvolvimento de aplicações web e da implementação de mecanismos capazes de dificultar ataques automatizados de autenticação.