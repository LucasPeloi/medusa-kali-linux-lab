# 🛡️ Medidas de Mitigação para Ataques de Autenticação

## Visão Geral

Ataques de autenticação, como **Brute Force** e **Password Spraying**, estão entre as técnicas mais utilizadas para obtenção de acesso inicial a sistemas.

Embora ferramentas como o Medusa automatizem esse processo, a implementação de controles de segurança adequados pode reduzir significativamente o risco de comprometimento.

Este documento apresenta as principais medidas de mitigação observadas durante o laboratório e as boas práticas recomendadas para proteger serviços de autenticação.

---

# Autenticação Multifator (MFA)

A autenticação multifator adiciona uma camada extra de segurança ao processo de login.

Mesmo que um invasor descubra uma senha válida, será necessário fornecer um segundo fator de autenticação para concluir o acesso.

Exemplos:

- Aplicativos autenticadores;
- Tokens físicos;
- Códigos temporários;
- Chaves de segurança (FIDO2/WebAuthn).

### Benefícios

- Reduz drasticamente o impacto do comprometimento de senhas.
- Dificulta ataques automatizados.
- Protege contas privilegiadas.

---

# Políticas de Senha Forte

Senhas fracas são uma das principais causas de comprometimento de contas.

Uma política de senha adequada deve incentivar o uso de senhas longas, únicas e difíceis de adivinhar.

Boas práticas incluem:

- mínimo de 12 caracteres;
- combinação de letras, números e símbolos;
- evitar informações pessoais;
- impedir reutilização de senhas.

---

# Bloqueio Temporário de Conta

O bloqueio temporário após múltiplas tentativas inválidas reduz significativamente a eficiência de ataques de força bruta.

Exemplo:

- bloquear a conta por alguns minutos após determinado número de falhas consecutivas.

Esse mecanismo aumenta o tempo necessário para um ataque automatizado e dificulta sua execução.

---

# Rate Limiting

O Rate Limiting limita a quantidade de requisições permitidas em um determinado período.

Essa técnica reduz a velocidade de ataques automatizados sem impactar significativamente usuários legítimos.

Pode ser aplicada em:

- formulários web;
- APIs;
- autenticação SSH;
- VPNs;
- serviços administrativos.

---

# CAPTCHA

O CAPTCHA ajuda a diferenciar usuários humanos de ferramentas automatizadas.

Após várias tentativas consecutivas de autenticação, a aplicação pode solicitar uma verificação adicional antes de permitir novas tentativas.

Essa medida dificulta ataques automatizados contra formulários web.

---

# Monitoramento Contínuo

O monitoramento dos eventos de autenticação permite identificar comportamentos suspeitos rapidamente.

Alguns indicadores incluem:

- elevado número de falhas de login;
- tentativas em múltiplas contas utilizando a mesma senha;
- acessos fora do horário habitual;
- autenticações originadas de locais incomuns.

Esses eventos podem indicar tentativas de Brute Force ou Password Spraying.

---

# Auditoria de Logs

Os registros de autenticação devem ser armazenados e analisados regularmente.

Esses registros auxiliam na:

- identificação de ataques;
- investigação de incidentes;
- geração de evidências;
- resposta a incidentes de segurança.

Ferramentas SIEM podem automatizar a correlação desses eventos.

---

# Utilização de Protocolos Seguros

Sempre que possível, protocolos inseguros devem ser substituídos por alternativas modernas.

Exemplos:

| Evitar | Utilizar |
|---------|-----------|
| FTP | SFTP ou FTPS |
| HTTP | HTTPS |
| Telnet | SSH |

Além de proteger as credenciais durante a transmissão, esses protocolos oferecem mecanismos adicionais de segurança.

---

# Princípio do Menor Privilégio

Os usuários devem possuir apenas as permissões necessárias para executar suas atividades.

Essa prática reduz os impactos caso uma conta seja comprometida.

Também é recomendado:

- revisar permissões periodicamente;
- remover contas não utilizadas;
- desativar contas de ex-colaboradores.

---

# Conscientização dos Usuários

A tecnologia sozinha não elimina os riscos.

Treinamentos periódicos ajudam os usuários a:

- criar senhas mais fortes;
- evitar reutilização de credenciais;
- reconhecer tentativas de phishing;
- compreender a importância da autenticação multifator.

A conscientização reduz significativamente a probabilidade de comprometimento por erro humano.

---

# Considerações Finais

Os testes realizados durante este laboratório demonstram como credenciais fracas e configurações inadequadas podem facilitar ataques de autenticação.

Entretanto, a combinação de boas práticas, políticas de segurança e monitoramento contínuo é capaz de reduzir significativamente a superfície de ataque.

A adoção dessas medidas fortalece a segurança dos serviços, protege os usuários e dificulta a atuação de ferramentas automatizadas como o Medusa.

---

# Referências

- OWASP Authentication Cheat Sheet
- NIST Digital Identity Guidelines (SP 800-63B)
- Kali Linux Documentation
- Medusa Documentation
- Nmap Documentation
- Microsoft Security Baselines