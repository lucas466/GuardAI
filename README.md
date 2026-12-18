# GuardAI

**Agente educacional baseado no [DIO Agent](https://www.dio.me)** — exercício de portfólio com foco em **Application Security** (Security Code Review) e laboratório de **SQL Injection** em Python/SQLite.

## Summary (English)

This repository is a **controlled educational portfolio** from the DIO cybersecurity learning track. It customizes the open **DIO Agent** pattern (persona, knowledge, skills) with an AppSec-oriented mentor and a minimal SQLite **login lab**: a deliberately vulnerable sample (`agent/examples/app-vulneravel.py`), a mitigated version using **parameterized queries** (`agent/app.py`), and structured review findings documented **in this README**—not as a production application.

> **Legal / ethical notice:** Use security analysis and any testing techniques **only** on systems you own or are explicitly authorized to assess. The agent is configured **not** to hand out ready-made exploits or challenge solutions for copy-paste ([`agent/persona.md`](agent/persona.md), [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md)). Unauthorized access to third-party systems is illegal and unethical.

---

## Sobre o projeto

Este repositório **não é um produto comercial**. É um **agente de exercício** construído sobre o **template e as convenções do DIO Agent**:

- Mentor em português do Brasil ([`agent/persona.md`](agent/persona.md))
- Conhecimento de domínio em [`agent/knowledge/`](agent/knowledge/) (incluindo [`security-basics.md`](agent/knowledge/security-basics.md))
- **Skills** em [`skills/`](skills/) no formato aberto (`SKILL.md` por pasta)
- Harness compatível com o padrão **[`AGENTS.md`](docs/glossary.md#agentsmd)** (Cursor, Claude Code, etc.)

**Objetivos demonstrados:**

- Configurar um agente alinhado ao padrão AGENTS.md / skills abertas
- Conduzir **Security Code Review** estruturada (OWASP, CWE)
- Preservar versão vulnerável e versão corrigida para comparação didática
- Documentar achados e mitigação no README para portfólio no GitHub

O nome **GuardAI** reflete o foco em **guardar** boas práticas de desenvolvimento seguro enquanto o agente **mentora** quem está aprendendo AppSec.

### Harness e `AGENTS.md`

Vários arquivos do template DIO Agent referenciam um [`AGENTS.md`](docs/glossary.md) na raiz como **fonte única de regras do agente** (veja também [`CLAUDE.md`](CLAUDE.md) e o [glossário](docs/glossary.md)). **Neste repositório, `AGENTS.md` não está versionado** na raiz; a persona, o conhecimento e as skills continuam definindo o comportamento quando você abre o projeto em um harness que lê esses artefatos. Para alinhar 100% ao template oficial da DIO, você pode adicionar o `AGENTS.md` do material do desafio e registrar as skills na tabela correspondente.

---

## Ambiente de laboratório

| Componente | Descrição |
|------------|-----------|
| Linguagem | Python **3.10+** (apenas biblioteca padrão no lab de login) |
| Banco | SQLite (`sqlite3`), arquivo local `agent/banco_de_dados.db` (não versionado) |
| Agente | Harness com suporte a instruções de projeto (AGENTS.md / regras / skills) |
| Escopo do código executável | Função `fazer_login` — sem servidor HTTP, sem `requirements.txt` |

Execute testes **somente** na pasta `agent/`, com banco de dados fictício criado para o lab.

---

## Estrutura do repositório

```text
├── agent/
│   ├── app.py                      # Login com consulta parametrizada (mitigação do lab)
│   ├── examples/
│   │   └── app-vulneravel.py       # Versão didática com SQL concatenado
│   ├── persona.md
│   └── knowledge/
│       ├── security-basics.md
│       ├── dio-platform.md
│       └── learning-experiences.md
├── skills/
│   ├── vulnerability-analysis/     # Skill central deste exercício (AppSec)
│   ├── unblock-challenge/
│   ├── study-plan/
│   ├── explain-concept/
│   ├── portfolio-review/
│   ├── web-search/
│   └── ai-builder-path/
├── docs/
│   └── glossary.md
├── CLAUDE.md
├── LICENSE
└── README.md
```

Artefatos gerados em runtime (ex.: `banco_de_dados.db`) devem permanecer locais e não ser enviados com dados reais.

### Skills relevantes para este lab

| Skill | Quando usar |
|-------|-------------|
| [`vulnerability-analysis`](skills/vulnerability-analysis/) | Pedidos de AppSec, OWASP, CWE, revisão de código, hardening |
| [`unblock-challenge`](skills/unblock-challenge/) | Travar em desafio DIO sem entregar solução pronta |
| [`explain-concept`](skills/explain-concept/) | Entender injeção SQL, hashing, OWASP Top 10 |
| Demais skills | Herdadas do template DIO Agent (plano de estudos, portfólio, etc.) |

---

## 1. Módulo — O agente (DIO Agent / GuardAI)

O estudante **não precisa invocar** o nome da skill: basta conversar. Para análise de segurança estruturada, veja o guia em [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md).

```mermaid
flowchart TB
    subgraph agente [DIO_Agent_GuardAI]
        persona[persona.md]
        knowledge[knowledge]
        skills[skills]
    end
    subgraph lab [Laboratorio_Python]
        vuln[app-vulneravel.py]
        fix[app.py]
        db[banco_de_dados.db_local]
    end
    estudante[Estudante_no_harness] --> agente
    agente --> lab
    vuln -->|Security_Code_Review| achados[Achados_documentados_no_README]
    fix -->|Revarredura| status[V01_resolvida_V02_pendente]
```

**Especialização em segurança:** além do papel de mentor, a persona orienta postura de **analista** (contexto, autorização, correções defensivas) — ver seção “Especialização em segurança” em [`agent/persona.md`](agent/persona.md).

### Exemplo de prompt (AppSec)

```
Preciso de uma análise de segurança (AppSec) / Security Code Review.
- Aplicação: agent/examples/app-vulneravel.py (versão de lab)
- Stack: Python 3, SQLite
- Contexto: desafio educacional DIO, laboratório local autorizado
- Foco: autenticação e SQL Injection
```

---

## 2. Módulo — Laboratório de autenticação (SQL Injection)

Fluxo didático: código com concatenação → revisão (achados abaixo) → correção por **parâmetros vinculados** em `agent/app.py` → reteste conceitual em lab.

```mermaid
flowchart LR
    vuln[app-vulneravel.py]
    review[Security_Code_Review]
    fix[app.py_parametrizado]
    retest[Reteste_em_lab]
    vuln --> review --> fix --> retest
```

### 2.1 Versão vulnerável (referência histórica)

Arquivo: [`agent/examples/app-vulneravel.py`](agent/examples/app-vulneravel.py)

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
cursor.execute(query)
```

Entrada do usuário é **interpretada como SQL** quando delimitadores são controlados — anti-padrão clássico (CWE-89).

### 2.2 Versão mitigada (escopo atual do lab)

Arquivo: [`agent/app.py`](agent/app.py)

```python
query = "SELECT * FROM usuarios WHERE username = ? AND password = ?"
cursor.execute(query, (usuario, senha))
```

Os valores passam como **dados**, não como fragmentos da instrução SQL.

### 2.3 Preparar o banco de teste

Na pasta `agent/`, crie um SQLite mínimo (dados fictícios):

```bash
cd agent
python3 - <<'PY'
import sqlite3
con = sqlite3.connect("banco_de_dados.db")
con.execute("CREATE TABLE IF NOT EXISTS usuarios (username TEXT, password TEXT)")
con.execute("INSERT OR REPLACE INTO usuarios VALUES ('admin', 'senha_lab_123')")
con.commit()
con.close()
print("OK: banco_de_dados.db criado para testes locais.")
PY
```

Para comparar versões, importe `fazer_login` do módulo desejado em um REPL ou script local — **sem** publicar credenciais reais. Em lab autorizado, a versão vulnerável pode permitir **bypass lógico** por concatenação; a versão corrigida não deve mais permitir esse bypass **na mesma query**.

---

## 3. Resultados da Security Code Review (lab)

**Escopo analisado:** função `fazer_login` e uso de SQLite (versão vulnerável em `agent/examples/app-vulneravel.py`; estado mitigado parcial em `agent/app.py`).

**Metodologia:** revisão manual (Secure Code Review), mapeamento OWASP Top 10 (2021), CWE e risco qualitativo.

**Limitações:** sem servidor HTTP, sem testes automatizados, esquema completo do banco não versionado; exposição de rede inferida a partir de uso típico de uma função de login.

### 3.1 Resumo executivo

| Métrica | Valor |
|--------|--------|
| **Total de achados** | 6 |
| **Crítica** | 2 |
| **Alta** | 1 |
| **Média** | 1 |
| **Baixa** | 1 |
| **Informativa** | 1 |

**Principais riscos:** bypass de login por **SQL Injection**, **senhas em texto claro** na verificação/banco, ausência de parametrização (na versão vulnerável), logging potencial de segredos na query concatenada.

**Maturidade de segurança (escopo analisado):** **muito baixa** na versão vulnerável; **parcial** após parametrização (injecção na query de login mitigada; hashing ainda pendente).

### 3.2 Inventário de vulnerabilidades

| ID | Nome | Criticidade | CWE | OWASP |
|----|------|-------------|-----|-------|
| V-01 | Injeção SQL em autenticação | **CRÍTICA** | CWE-89 | A03:2021 – Injection |
| V-02 | Verificação/armazenamento de senha em texto claro | **CRÍTICA** | CWE-256, CWE-521 | A02:2021 – Cryptographic Failures |
| V-03 | Credenciais na string SQL (logs/erros) | **ALTA** | CWE-532, CWE-209 | A09:2021 – Security Logging and Monitoring Failures |
| V-04 | Ausência de validação/normalização de entrada | **MÉDIA** | CWE-20 | A03:2021 – Injection (agravante) |
| V-05 | Gerenciamento frágil de conexão SQLite | **BAIXA** | CWE-404 | — |
| V-06 | Sem rate limiting / lockout no login | **INFORMATIVA** | CWE-307 | A07:2021 – Identification and Authentication Failures |

### 3.3 Destaque — V-01 (Injeção SQL)

| Campo | Conteúdo |
|--------|----------|
| **Descrição** | `usuario` e `senha` interpolados em SQL via f-string; `execute(query)` trata tudo como comando dinâmico. |
| **Causa raiz** | Confiança em entrada externa concatenada à query. |
| **Impacto** | Bypass de autenticação; possível leitura/alteração de dados conforme permissões do processo. |
| **Recomendação** | Consultas parametrizadas (`?` + tupla); nunca interpolar entrada do usuário em SQL. |
| **Status na versão de exemplo** | Confirmada em `app-vulneravel.py`. |

### 3.4 Demais achados (resumo)

- **V-02:** comparação `password = '...'` pressupõe armazenamento em claro — em produção, usar hash com KDF (Argon2id, bcrypt, scrypt) e comparação segura.
- **V-03:** query concatenada pode vazar usuário/senha em logs, APM ou tracebacks — usar parâmetros e não logar credenciais.
- **V-04:** sem limites de tamanho/formato — facilita abuso; **parametrização** é a defesa correta para SQL (não “sanitizar” no lugar).
- **V-05:** sem `with` / `try-finally` — risco de conexão não fechada sob exceção.
- **V-06:** função sem limite de tentativas — informativo no lab; relevante se exposta como API pública.

---

## 4. Status pós-mitigação (`agent/app.py`)

Revarredura focada em **V-01** após substituir concatenação por consulta parametrizada.

| Campo | Antes (`app-vulneravel.py`) | Depois (`app.py`) |
|-------|----------------------------|-------------------|
| **Impacto (injecção na query de login)** | Alto — entrada alterava a semântica do SQL | Reduzido — parâmetros vinculados; entrada não é interpretada como SQL |
| **Probabilidade (SQLi por concatenação)** | Alta quando há entrada do usuário | Baixa **neste trecho** |
| **Severidade V-01** | Crítica | **Resolvida** para CWE-89 na query de login |

| Achado | Status após mitigação atual |
|--------|----------------------------|
| V-01 SQL Injection (concatenação) | **Resolvida** na função corrigida |
| V-02 Senha em texto claro | **Pendente** — `app.py` ainda compara senha em claro na coluna |
| V-03 a V-06 | **Pendentes** ou parcialmente endereçáveis com hardening adicional |

**Reteste sugerido (lab):** na versão corrigida, tentativas de bypass por concatenação em `usuario` não devem mais alterar a lógica SQL. **Próximo passo realista para produção:** implementar hashing de senha (V-02) e `with sqlite3.connect(...)` (V-05).

---

## Reflexão sobre defesa

### Autenticação e banco de dados

- **Parametrização** em todas as queries com entrada externa (OWASP Injection).
- **Hash + salt** para senhas; nunca persistir ou comparar senha em texto claro no banco.
- **Mensagens de erro genéricas** e **logs sem segredos** (usuário/senha/ tokens).
- **Validação de entrada** (tamanho, charset) como camada complementar, não substituto da parametrização.

### Operação e abuso

- **Rate limiting**, lockout temporário e monitoramento de falhas de login em serviços expostos (V-06).
- **Backups** do `.db` tratados como dados sensíveis se senhas ainda estiverem em claro.
- Revisar dependências e superfície (aqui: apenas stdlib — em apps reais, incluir SCA e threat modeling).

### Uso do agente em desafios DIO

- O agente **conduz** com perguntas e priorização de riscos; em desafios avaliativos, **não substitui** seu raciocínio entregando exploit ou patch pronto para copiar.

---

## Comandos — referência rápida

```bash
# Criar banco de lab (em agent/)
cd agent
python3 - <<'PY'
import sqlite3
con = sqlite3.connect("banco_de_dados.db")
con.execute("CREATE TABLE IF NOT EXISTS usuarios (username TEXT, password TEXT)")
con.execute("INSERT OR REPLACE INTO usuarios VALUES ('admin', 'senha_lab_123')")
con.commit()
con.close()
PY

# Testar login mitigado (exemplo interativo)
python3 -c "from app import fazer_login; print(fazer_login('admin', 'senha_lab_123'))"
```

Abra o repositório no seu harness (Cursor, Claude Code, etc.) e converse com o agente usando as skills em `skills/`.

---

## Conclusão

O **GuardAI** reúne um **DIO Agent customizado para AppSec** com um laboratório mínimo de login em SQLite: versão vulnerável preservada para ensino, versão corrigida com **consulta parametrizada**, e achados de **Security Code Review** documentados neste README para portfólio. O objetivo é formar quem pensa como analista de segurança — criterioso, ético e capaz de priorizar correções — no contexto dos desafios e trilhas da DIO.

## Referências

- [DIO — Digital Innovation One](https://www.dio.me)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [Python sqlite3 — uso de placeholders](https://docs.python.org/3/library/sqlite3.html)
- [Glossário do projeto (AGENTS.md, skills, harness)](docs/glossary.md)
- [Skill vulnerability-analysis — guia do estudante](skills/vulnerability-analysis/README.md)

---

**Licença:** veja [LICENSE](LICENSE).