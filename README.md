# 🗣️ Conversa com Grana 

*Conceito de Assistente Conversacional para Finanças Pessoais desenvolvido com Vibe Coding*

![Generative AI](https://img.shields.io/badge/Generative%20AI-Product%20Concept-8A2BE2)
![Prompt Engineering](https://img.shields.io/badge/AI-Prompt%20Engineering-412991)
![Vibe Coding](https://img.shields.io/badge/Development-Vibe%20Coding-6C63FF) 
![Product Design](https://img.shields.io/badge/Product-MVP%20Design-2E8B57)
![DIO](https://img.shields.io/badge/DIO-LUPO%20Bootcamp-5A0FC8)
![Status](https://img.shields.io/badge/Status-Conceito-blue)

O **Conversa com Grana** é um conceito de produto digital criado para explorar como
Inteligência Artificial Generativa e Vibe Coding podem ser utilizados na concepção 
de uma experiência de organização financeira baseada em linguagem natural.

A proposta substitui formulários e fluxos complexos por uma interação conversacional,
na qual o usuário poderia registrar gastos, definir metas e consultar informações
financeiras utilizando texto ou voz.

O projeto foi desenvolvido durante o desafio **Automatizando Processos**, do
Bootcamp **LUPO — Primeiros Passos com Inteligência Artificial**, na DIO.

> Este repositório documenta o conceito, PRD e processo de criação do produto.
> A aplicação completa não está implementada nesta versão.

## English Overview

A product concept for a conversational personal finance assistant. It explores how natural-language interactions and AI-assisted prototyping could help users organize financial information.

---

## 🎯 Problema

Aplicativos de finanças pessoais frequentemente exigem :

- Cadastro manual de gastos
- Categorização
- Criação de orçamentos
- Navegação por diferentes telas
- Conhecimento de termos financeiros

Essa complexidade pode dificultar a adoção por usuários que desejam apenas organizar
suas finanças de maneira simples.

---

## 💡 Proposta

O **Conversa com Grana** explora uma experiência baseada em conversa.

Exemplo :

> “Gastei R$ 50 no iFood ontem.”

A experiência conceitual prevê que o sistema:

1. Interprete a mensagem
2. Identifique valor e contexto
3. Categorize a despesa
4. Registre a informação
5. Responda de forma simples e amigável

---

## 👥 Público-Alvo

O conceito foi pensado principalmente para :

- Jovens adultos
- Pessoas iniciando sua organização financeira
- Usuários que evitam planilhas
- Pessoas que preferem interações conversacionais
- Usuários com pouca familiaridade com ferramentas financeiras

---

## ✨ Funcionalidades Prioritárias do MVP

💬 Registro por Linguagem Natural

Exemplo:

`Gastei 50 reais no iFood ontem.`

🏷️ Categorização

O sistema identifica uma possível categoria para o gasto.

🎯 Metas Financeiras

Exemplo:

`Quero economizar R$ 1.000 em dois meses.`

🤖 Agente com Personalidade

Tom:

- Amigável
- Motivador
- Claro
- Não julgador

📊 Relatórios Conversacionais

Exemplo:

`Qual foi meu maior gasto do mês?`

---

## 🏗️ Arquitetura Visual

A arquitetura abaixo representa uma possível evolução do **Conversa com Grana**
para uma aplicação conversacional completa, conectando interface, IA, regras
de negócio e persistência de dados.

<img width="800" height="400" alt="ChatGPT Image 12 de ago  de 2026, 20_41_38" src="https://github.com/user-attachments/assets/73006662-f934-4af6-9773-68683187e965" />


> ⚠️ A arquitetura é conceitual e representa a visão de evolução do produto.
> Esses componentes não estão integralmente implementados na versão atual.



## 🧠 PRD — Product Requirements Document

O projeto foi estruturado a partir de um PRD contendo :

- Contexto
- Problema
- Público-alvo
- Funcionalidades prioritárias
- Diferenciais
- Comportamento do agente
- Estrutura de MVP
- Estratégia inicial de validação

O PRD foi utilizado como instrumento de comunicação com a IA durante o processo
de Vibe Coding.

---

## 🔄 Fluxo Conceitual

```text
Usuário
   ↓
Mensagem / Voz
   ↓
Interpretação em Linguagem Natural
   ↓
Identificação da Intenção
   ↓
┌──────────────────────────┐
│ Registrar gasto          │
│ Criar meta               │
│ Consultar informação     │
│ Solicitar recomendação   │
└─────────────┬────────────┘
              ↓
       Processamento
              ↓
        Resposta Natural
              ↓
           Usuário

```
---

## 🤖 Comportamento do Agente

O agente foi concebido para utilizar uma comunicação :

- Simples
- Positiva
- Direta
- Sem julgamentos
- Sem excesso de jargões financeiros

A personalidade faz parte da proposta de experiência do produto.

---

## 🧪 Processo de Vibe Coding

O desenvolvimento conceitual seguiu um ciclo iterativo:

```text
Ideia
 ↓
Prompt inicial
 ↓
Resposta da IA
 ↓
Avaliação
 ↓
Ajuste do contexto
 ↓
Novo prompt
 ↓
Refinamento
 ↓
PRD e MVP
```
---

## 💡 Aprendizados

Durante o processo, alguns aprendizados foram especialmente relevantes:

Contexto melhora a resposta

Instruções genéricas geraram resultados genéricos.

Ao detalhar comportamento, público e exemplos de interação, as respostas se tornaram
mais alinhadas à proposta do produto.

Exemplos ajudam a controlar o tom

Fornecer exemplos do que o agente deveria ou não fazer ajudou a tornar a personalidade
mais consistente.

Iteração é parte do processo

O projeto reforçou a ideia de que Vibe Coding não depende de um único prompt perfeito,
mas de ciclos rápidos de tentativa, avaliação e refinamento.

---

## 🧩 Diferencial Conceitual

O produto foi pensado para reduzir a fricção existente em ferramentas tradicionais
de finanças pessoais.

Em vez de :

```tex
Formulário
 ↓
Categoria
 ↓
Valor
 ↓
Data
 ↓
Descrição
```
A experiência proposta seria :

```text
Conversa
 ↓
Interpretação
 ↓
Registro
```
---

## 🛠️ Conceitos Aplicados

**Generative AI** - Apoio à concepção do produto

**Prompt Engineering** - Estruturação das instruções 

**Vibe Coding** - Processo iterativo de criação

**PRD** - Definição do produto

**MVP** - Priorização de funcionalidades

**Agent Design** - Personalidade e comportamento

**Product Thinking** - Definição de problema e solução

---

## 🚀 Possíveis Evoluções

O conceito pode evoluir para uma aplicação real incorporando :

- Interface de chat
- Speech-to-Text
- LLM
- Persistência de transações
- Banco de dados
- Classificação automática de despesas
- Dashboard
- Metas financeiras
- Histórico de conversas
- APIs bancárias
- Autenticação
- Guardrails
- Privacidade de dados
- Avaliação das respostas do agente

Uma arquitetura futura poderia assumir :

```text
Usuário
  ↓
Chat / Voz
  ↓
LLM
  ↓
Ferramentas
  ↓
Banco de Dados
  ↓
Regras Financeiras
  ↓
Resposta
```
---

## ⚠️ Escopo

O **Conversa com Grana** é atualmente um **conceito de produto e exercício de Vibe Coding**.

O projeto documenta :

- Problema
- Solução proposta
- PRD
- Funcionalidades de MVP
- Personalidade do agente
- Processo de prompting
- Reflexões sobre a experiência

A versão atual não representa um aplicativo financeiro funcional.

---

## 🎓 Contexto Acadêmico

Projeto desenvolvido no desafio **Automatizando Processos**, integrante do
Bootcamp:

**LUPO — Primeiros Passos com Inteligência Artificial | DIO**

---

## 📚 Documentação do Projeto

O **Conversa com Grana** foi estruturado como um conceito de produto, com documentação voltada à definição da experiência, requisitos e comportamento esperado do assistente.

### 📄 Product Requirements Document (PRD)

O PRD apresenta a visão do produto, problema, público-alvo, proposta de valor, funcionalidades do MVP, requisitos, guardrails, métricas e possíveis caminhos para uma implementação futura.

➡️ [Consultar o PRD](docs/PRD.md)

### 💬 Conversas de exemplo

Os cenários conversacionais demonstram como o assistente poderia interpretar registros de despesas, metas, consultas, mensagens ambíguas e correções, além de exemplificar os limites de atuação do agente.

➡️ [Ver conversas de exemplo](examples/conversas-exemplo.md)

> **Status:** este repositório representa um conceito de produto e não uma aplicação financeira funcional.

---

## 👨‍💻 Autor

**Marcus Guedes**

Marketing | Data Science | Inteligência Artificial | Gestão de Projetos

GitHub: MCLG1661

LinkedIn: Marcus Guedes

---

💬 **Conversa com Grana — transformando organização financeira em uma experiência conversacional.**
