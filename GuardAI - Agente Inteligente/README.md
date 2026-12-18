# GuardAI: Agente Inteligente de Segurança de Código

> **Agente especializado em revisão de segurança de aplicações Python (AppSec).**
> Evolução do agente Expert: ele recebeu uma **skill**, uma **base de conhecimento** e uma **persona** próprias para encontrar, explicar e corrigir vulnerabilidades em código como o `app.py`.

🔗 **Repositório:** `https://github.com/<seu-usuario>/guardai-agente-inteligente`

---

## ⚠️ Aviso Ético

Todos os testes deste projeto usam **apenas código e servidores meus, em laboratório** (aplicação local em `localhost`). O GuardAI foi feito para **defender**, revisando e corrigindo código. Ele não deve ser usado para atacar sistemas de terceiros.

---

## 📑 Sumário

1. [A Especialização e o Porquê](#-a-especialização-e-o-porquê)
2. [Estrutura do Projeto](#-estrutura-do-projeto)
3. [Arquivos Criados e Alterados](#-arquivos-criados-e-alterados)
4. [Como Rodar o Agente no Harness](#-como-rodar-o-agente-no-harness)
5. [A Melhoria Escolhida](#-a-melhoria-escolhida)
6. [Evidências (Prints)](#-evidências-prints)
7. [GuardAI x Chat Genérico](#-guardai-x-chat-genérico)
8. [Checklist de Entrega](#-checklist-de-entrega)
9. [Aprendizados](#-aprendizados)

---

## 🎯 A Especialização e o Porquê

### O que o GuardAI faz

O GuardAI é um **revisor de segurança de código Python/Flask**. Quando recebe um arquivo como o `app.py`, ele:

1. **Pergunta o contexto** antes de analisar (onde a aplicação roda, quem a usa, que dados ela trata);
2. **Procura vulnerabilidades** com base no **OWASP Top 10**: SQL Injection, XSS, segredos no código, autenticação fraca, `debug=True` em produção, entre outras;
3. **Classifica cada achado por severidade** (Crítica, Alta, Média, Baixa) e explica o risco;
4. **Propõe a correção** com o trecho de código antes e depois;
5. **Gera um relatório** padronizado.

### Por que essa especialização

- **Continuidade com a minha trilha:** nos projetos anteriores (força bruta com Medusa e estudo de malware) estudei o lado do ataque. O GuardAI fecha o ciclo pelo lado da **defesa**, encontrando a falha antes do atacante.
- **Um chat genérico responde de forma genérica:** sem saber o contexto, ele lista "boas práticas" soltas. Com skill, conhecimento e persona, o agente segue um **método fixo**, faz as **perguntas certas** e entrega um resultado **comparável e verificável**.
- **Problema real e frequente:** falhas de injeção e configuração insegura continuam entre as mais exploradas, e a revisão de código é uma das defesas mais baratas.

---

## 🗂️ Estrutura do Projeto

```
guardai-agente-inteligente/
├── AGENTS.md                         # Instruções gerais e tabela de skills
├── README.md                         # Este arquivo
├── persona/
│   └── guardai.md                    # Persona do agente
├── skills/
│   └── revisao-seguranca-python/
│       └── SKILL.md                  # Skill nova (name + description)
├── conhecimento/
│   ├── owasp-top10-resumo.md         # Base: OWASP Top 10 aplicado a Python
│   ├── checklist-flask.md            # Configurações seguras de Flask
│   └── modelo-relatorio.md           # Formato padrão do relatório
├── lab/
│   └── app.py                        # Aplicação vulnerável de laboratório (minha)
└── prints/
    ├── 01-perguntas-contexto.png
    ├── 02-analise-app-py.png
    ├── 03-relatorio-final.png
    └── 04-comparacao-chat-generico.png
```

---

## 📝 Arquivos Criados e Alterados

| Arquivo | Tipo | Ação | O que contém |
|---|---|---|---|
| `skills/revisao-seguranca-python/SKILL.md` | **Skill** | Criado | O passo a passo da revisão de segurança: perguntas de contexto, varredura, classificação, correção e relatório |
| `conhecimento/owasp-top10-resumo.md` | **Conhecimento** | Criado | OWASP Top 10 resumido, com exemplos de código vulnerável e corrigido em Python |
| `conhecimento/checklist-flask.md` | **Conhecimento** | Criado | Itens de configuração segura do Flask (`debug`, `SECRET_KEY`, cookies, cabeçalhos) |
| `conhecimento/modelo-relatorio.md` | **Conhecimento** | Criado | Modelo do relatório final, para que toda análise saia no mesmo formato |
| `persona/guardai.md` | **Persona** | Criado | Tom, limites éticos e forma de responder do agente |
| `AGENTS.md` | **Instruções** | Alterado | Inclui a persona, aponta para a pasta `conhecimento/` e registra a skill nova na tabela |
| `lab/app.py` | **Laboratório** | Criado | Aplicação Flask **intencionalmente vulnerável**, escrita por mim, usada nos testes |

### Skill: `SKILL.md`

O cabeçalho da skill traz `name` e `description`, que o harness usa para decidir quando acioná-la:

```markdown
---
name: revisao-seguranca-python
description: Revisa código Python/Flask em busca de vulnerabilidades (OWASP Top 10), classifica por severidade e propõe correções. Use quando o usuário pedir análise de segurança de um arquivo .py.
---

# Revisão de Segurança Python

1. Antes de analisar, faça as perguntas de contexto (ambiente, usuários, dados sensíveis).
2. Leia o arquivo inteiro e consulte conhecimento/owasp-top10-resumo.md e conhecimento/checklist-flask.md.
3. Para cada achado: linha, categoria OWASP, severidade, risco e correção (antes/depois).
4. Entregue o relatório no formato de conhecimento/modelo-relatorio.md.
```

### Persona: `persona/guardai.md`

- **Quem é:** um analista de AppSec didático, que explica o porquê de cada falha;
- **Tom:** direto, em português, sem alarmismo;
- **Limites:** só analisa código do próprio usuário ou de laboratório e não gera exploits para alvos reais;
- **Hábito principal:** **pergunta o contexto antes de concluir**.

### `AGENTS.md`: tabela de skills

| Skill | Pasta | Quando usar |
|---|---|---|
| `revisao-seguranca-python` | `skills/revisao-seguranca-python/` | Análise de segurança de arquivos Python/Flask |

---

## ▶️ Como Rodar o Agente no Harness

### Pré-requisitos

- O harness usado na atividade, instalado e configurado;
- Python 3.10+ (só para rodar a aplicação de laboratório, se quiser testar as correções).

### Passo a passo

```bash
# 1. Clonar o repositório
git clone https://github.com/<seu-usuario>/guardai-agente-inteligente.git
cd guardai-agente-inteligente

# 2. Abrir o harness na raiz do projeto
#    (ele lê o AGENTS.md, a persona e a tabela de skills automaticamente)
<comando-do-harness>

# 3. Pedir a análise
> Analise a segurança do arquivo lab/app.py
```

### O que esperar

1. O agente **aciona a skill** `revisao-seguranca-python`;
2. Faz as **perguntas de contexto** e aguarda as respostas;
3. Analisa o `lab/app.py` consultando a base de conhecimento;
4. Entrega o **relatório** com os achados, as severidades e as correções.

---

## 🚀 A Melhoria Escolhida

**Melhoria: perguntas de contexto + relatório padronizado por severidade.**

| Antes (agente Expert original) | Depois (GuardAI) |
|---|---|
| Analisava o código direto, sem saber onde ele roda | **Pergunta o contexto** primeiro (produção ou teste? dados pessoais? acesso público?) |
| Resposta em texto livre, diferente a cada vez | **Relatório fixo**: linha, categoria OWASP, severidade, risco e correção |
| Severidade implícita | Severidade **ajustada ao contexto** (ex.: `debug=True` é Crítica em produção e Baixa em laboratório) |

**Por que essa melhoria:** a mesma falha tem riscos diferentes dependendo de onde o código roda. Perguntar o contexto evita alarmes falsos e prioriza o que realmente importa. O relatório padronizado permite comparar análises e acompanhar as correções.

---

## 📸 Evidências (Prints)

### 1. Perguntas de contexto que o agente faz

![Perguntas de contexto](prints/01-perguntas-contexto.png)

### 2. Análise do `app.py`

![Análise do app.py](prints/02-analise-app-py.png)

Principais achados no `lab/app.py`:

| # | Vulnerabilidade | Categoria OWASP | Severidade |
|---|---|---|---|
| 1 | SQL montada por concatenação de strings | A03: Injection | 🔴 Crítica |
| 2 | `SECRET_KEY` escrita direto no código | A02: Cryptographic Failures | 🟠 Alta |
| 3 | `debug=True` ativo | A05: Security Misconfiguration | 🟠 Alta |
| 4 | Entrada do usuário exibida sem escape (XSS) | A03: Injection | 🟠 Alta |
| 5 | Senhas guardadas sem hash | A07: Identification and Authentication Failures | 🔴 Crítica |

> Ajuste esta tabela com os achados reais que aparecem no seu print.

### 3. Relatório final

![Relatório final](prints/03-relatorio-final.png)

---

## ⚖️ GuardAI x Chat Genérico

Mesma pergunta nos dois: *"Analise a segurança deste app.py"*.

![Comparação com chat genérico](prints/04-comparacao-chat-generico.png)

| Critério | Chat genérico | GuardAI |
|---|---|---|
| Pergunta o contexto? | ❌ Não | ✅ Sim, antes de analisar |
| Aponta a linha exata? | Às vezes | ✅ Sempre |
| Classifica por severidade? | ❌ Não | ✅ Crítica / Alta / Média / Baixa |
| Relaciona com o OWASP? | Genérico | ✅ Categoria por achado |
| Mostra a correção? | Dicas gerais | ✅ Código antes e depois |
| Formato consistente? | ❌ Varia | ✅ Modelo fixo de relatório |

---

## ✅ Checklist de Entrega

- [ ] A skill nova tem `SKILL.md` com `name` e `description` e aparece na tabela do `AGENTS.md`;
- [ ] Os testes usam só código e servidores meus, de laboratório (`lab/app.py` em `localhost`);
- [ ] Todo arquivo e toda pasta citada neste README existem e têm conteúdo (incluindo os prints);
- [ ] O link enviado é o do **repositório**, não o de um arquivo dentro dele;
- [ ] O repositório está na minha conta e é **público**;
- [ ] O nome do repositório é legível, em minúsculas e sem acento: `guardai-agente-inteligente`.

---

## 💭 Aprendizados

- **Skill, conhecimento e persona têm papéis diferentes:** a skill define o **método**, o conhecimento dá a **referência** e a persona define o **comportamento**. Juntas, transformam um chat genérico num especialista.
- **Contexto muda a resposta:** a mesma linha de código pode ser crítica ou inofensiva dependendo de onde roda.
- **Padronizar gera evidência:** um relatório fixo deixa os resultados comparáveis e fáceis de mostrar no portfólio.
- **Ataque e defesa se completam:** entender força bruta e malware tornou mais fácil reconhecer as falhas que o GuardAI procura.

---

> **Projeto de estudo** · Portfólio de segurança da informação e agentes de IA.
> Testes feitos apenas em código e servidores próprios, em ambiente de laboratório.
