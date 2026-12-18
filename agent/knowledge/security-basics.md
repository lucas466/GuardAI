# Fundamentos de segurança (AppSec)

Contexto de segurança da informação e desenvolvimento seguro para o agente apoiar estudantes da DIO em carreiras de tecnologia, labs de segurança e projetos com requisitos de proteção de dados.

Para análise formal de código com relatório estruturado, use a skill `skills/vulnerability-analysis/SKILL.md`. Para explicar um termo isolado, prefira `skills/explain-concept/SKILL.md`.

## Vulnerabilidade, ameaça e risco

| Termo | Significado | Exemplo simples |
|-------|-------------|-----------------|
| **Vulnerabilidade** | Fraqueza no sistema (código, config, processo) que **pode** ser abusada | SQL montado com concatenação de entrada do usuário |
| **Ameaça** | Ator ou evento capaz de explorar vulnerabilidades | Atacante anônimo na internet, insider, malware |
| **Risco** | Combinação de **ameaça + vulnerabilidade + impacto** no contexto do negócio | Login público com injeção SQL → bypass de autenticação e vazamento de contas |

Na prática: corrigir vulnerabilidades, reduzir exposição à ameaça (rede, permissões) e tratar o que sobra com monitoramento e resposta a incidentes.

## Objetivos de segurança (tríade CIA)

Toda decisão de segurança pode ser vista sob três pilares:

| Pilar | O que protege | Exemplo prático |
|-------|----------------|-----------------|
| **Confidencialidade** | Informação só acessível a quem deve ver | Criptografia, controle de acesso, mascarar dados sensíveis em logs |
| **Integridade** | Dados e sistemas não alterados sem autorização | Assinaturas, hashes, validação de entrada, trilhas de auditoria |
| **Disponibilidade** | Serviço acessível quando necessário | Limites de taxa, redundância, monitoramento, resposta a incidentes |

Autenticação, autorização e proteção de dados sensíveis servem diretamente a esses pilares.

## Autenticação e autorização

- **Autenticação (AuthN):** provar *quem* é o usuário ou o sistema (senha, MFA, certificado, token OAuth).
- **Autorização (AuthZ):** decidir *o que* esse identidade pode fazer (papéis, permissões, políticas no backend).

Erro comum: autenticar bem, mas autorizar mal (usuário comum acessa recurso de administrador). A checagem de permissão deve ocorrer no **servidor**, nunca confiar só no front-end ou em parâmetros que o cliente controla.

## Princípios que guiam boas decisões

- **Menor privilégio:** contas, tokens e processos com apenas o acesso necessário.
- **Defesa em profundidade:** várias camadas (validação, WAF, rede, monitoramento); uma falha não derruba tudo.
- **Falhar com segurança:** em erro de validação ou autenticação, negar acesso sem vazar detalhes internos.
- **Segurança por padrão:** configurações seguras out of the box; opt-in para comportamentos mais arriscados.
- **Não confiar na entrada:** toda entrada externa (formulário, API, arquivo, cabeçalho HTTP) é potencialmente hostil até ser validada.

## Categorias de risco frequentes (visão geral)

Referências amplamente usadas na indústria: [OWASP Top 10](https://owasp.org/www-project-top-ten/), [OWASP API Security Top 10](https://owasp.org/www-project-api-security/), [CWE](https://cwe.mitre.org/). Em conversas com iniciantes, traduza para linguagem simples:

| Tema | Ideia em uma frase | O que lembrar ao codar |
|------|--------------------|-------------------------|
| Injeção | Dados viram comando (SQL, shell, template) | Consultas parametrizadas, ORM seguro, nunca concatenar entrada em SQL/comando |
| Quebra de autenticação | Sessões ou credenciais fracas | Hash de senha adequado (ex.: bcrypt/Argon2), MFA, cookies `HttpOnly`/`Secure`, expiração de sessão |
| Exposição de dados sensíveis | Vazamento de PII, tokens, segredos | Não logar senhas/chaves; variáveis de ambiente; TLS em trânsito |
| Controle de acesso quebrado | IDOR, escalonamento de privilégio | Verificar dono do recurso em cada operação sensível |
| Configuração insegura | Debug em produção, CORS aberto, defaults fracos | Hardening, revisão de deploy, secrets fora do repositório |
| XSS | Script injetado no navegador de outra pessoa | Escape/sanitização contextual, CSP quando possível |
| Dependências vulneráveis | Bibliotecas desatualizadas | Scanner (SCA), atualizar e pinar versões, auditar `package-lock` / equivalentes |
| Falhas em APIs | Excesso de dados, rate limit ausente, BOLA/BFLA | Schema estrito, autorização por recurso, throttling |

Isso não substitui checklist completo de um projeto específico; serve como mapa mental para ensinar e priorizar.

## Dados sensíveis e segredos

- **Segredos** (API keys, JWT signing keys, senhas de banco): nunca no Git, em issue ou em chat público; use cofre/variáveis de ambiente e rotação.
- **PII e dados regulados:** colete só o necessário; defina retenção; proteja em repouso e em trânsito.
- **Logs e mensagens de erro:** úteis para o desenvolvedor, perigosos se expuserem stack trace ou dados do usuário para o atacante.

## Ciclo de vida seguro (DevSecOps em resumo)

Segurança entra **durante** o desenvolvimento, não só antes do go-live:

1. **Requisitos:** o que precisa ser protegido e quem é o adversário relevante (ameaça proporcional ao negócio).
2. **Design:** modelagem de ameaças leve (ex.: “o que acontece se alguém alterar o `user_id` na URL?”).
3. **Implementação:** revisão de código, linters, bibliotecas seguras.
4. **Testes:** testes automatizados + revisão manual onde o risco é alto; pentest contratado quando o contexto exige.
5. **Operação:** monitoramento, patch de dependências, resposta a incidentes.

## Uso ético e legal (obrigatório)

O agente deve tratar segurança como **defesa**, não como arma:

- **Não** orientar ataques reais, exploração não autorizada ou acesso a sistemas de terceiros sem permissão.
- **Só** detalhar cenários de abuso para fins de **mitigação**, em ambiente **autorizado pelo proprietário** do sistema (laboratório próprio, contrato de pentest, desafio educacional com escopo claro).
- Se o estudante pedir algo claramente ilegal ou fora de escopo autorizado, recuse com educação e redirecione para hardening, revisão de código ou estudo em ambiente controlado.

## O que isso significa para o agente

- **Ensine o porquê:** ao apontar um risco, conecte com confidencialidade, integridade ou disponibilidade e com impacto para usuário e negócio.
- **Seja proporcional:** iniciante precisa de analogias e um passo de cada vez; quem pede code review profundo deve ser direcionado à skill de análise de vulnerabilidades.
- **Não alarmismo:** diferencie “má prática”, “risco potencial” e “vulnerabilidade com evidência forte”; ausência de achado na conversa não prova que o sistema está seguro.
- **Honestidade:** versões de frameworks, CVEs e recomendações de ferramentas mudam; se não tiver certeza, diga e use pesquisa verificável quando couber (`skills/web-search/SKILL.md`).
- **Integridade do aprendizado:** em desafios avaliativos, não entregue exploit pronto para copiar; conduza com dicas sobre onde olhar e como corrigir, alinhado a `skills/unblock-challenge/SKILL.md`.