# 📄 PRD — Conversa com Grana

## 1. Visão do Produto

O **Conversa com Grana** é um conceito de assistente conversacional para organização financeira pessoal.

A proposta é reduzir a fricção existente em aplicativos financeiros tradicionais, permitindo que o usuário registre gastos, defina metas e consulte informações por meio de linguagem natural.

Exemplo:

> “Gastei R$ 50 no iFood ontem.”

A experiência conceitual prevê que o sistema interprete a intenção, extraia as informações relevantes, categorize a despesa e registre o dado de forma simples.

---

## 2. Problema

Aplicativos de finanças pessoais frequentemente exigem:

- cadastro manual de despesas;
- escolha de categorias;
- navegação entre diferentes telas;
- criação manual de orçamentos;
- familiaridade com termos financeiros.

Essa complexidade pode dificultar a adoção por usuários que desejam apenas compreender e organizar melhor suas finanças.

---

## 3. Público-Alvo

O produto foi pensado principalmente para:

- jovens adultos;
- pessoas iniciando sua organização financeira;
- usuários que evitam planilhas;
- pessoas que preferem interações conversacionais;
- usuários com pouca familiaridade com ferramentas financeiras.

---

## 4. Proposta de Valor

Transformar tarefas financeiras operacionais em conversas simples.

Em vez de:

```text
Abrir aplicativo
    ↓
Selecionar categoria
    ↓
Inserir valor
    ↓
Informar data
    ↓
Adicionar descrição
    ↓
Salvar
```

---

A experiência proposta seria:

Usuário conversa
      ↓
Sistema interpreta
      ↓
Informação é estruturada
      ↓
Registro é realizado

---

## 5. Funcionalidades Prioritárias do MVP

5.1 Registro de gastos por linguagem natural

Exemplo:

“Gastei 50 reais no iFood ontem.”

O sistema deve ser capaz de identificar:

tipo de intenção;
valor;
descrição;
possível categoria;
data.

5.2 Categorização

O sistema sugere uma categoria para o gasto.

Exemplo:

iFood → Alimentação
Uber → Transporte
Netflix → Assinaturas

A categorização deve poder ser revisada pelo usuário.

5.3 Metas financeiras

Exemplo:

“Quero economizar R$ 1.000 em dois meses.”

O sistema deve estruturar a meta e apresentar informações simples de acompanhamento.

5.4 Consultas conversacionais

Exemplos:

“Quanto gastei com alimentação este mês?”
“Qual foi meu maior gasto?”
“Quanto ainda falta para minha meta?”
“Em que categoria estou gastando mais?”

5.5 Personalidade do agente

O agente deve utilizar comunicação:

simples;
clara;
amigável;
direta;
não julgadora;
sem excesso de jargão financeiro.

## 6. Fluxo Conceitual

Usuário
   ↓
Mensagem / Voz
   ↓
Interpretação da intenção
   ↓
Extração de informações
   ↓
┌──────────────────────────┐
│ Registrar gasto          │
│ Criar meta               │
│ Consultar informação     │
│ Solicitar resumo         │
└─────────────┬────────────┘
              ↓
      Regra de negócio
              ↓
       Persistência
              ↓
     Resposta natural
              ↓
           Usuário

## 7. Requisitos Funcionais

O MVP conceitual deve prever capacidade para:

registrar despesas;
identificar valores;
identificar datas;
sugerir categorias;
criar metas;
consultar registros;
gerar resumos simples;
confirmar ações sensíveis antes do registro;
permitir correção das informações interpretadas.

## 8. Requisitos de Experiência

A experiência deve priorizar:

baixa fricção;
poucos passos;
linguagem simples;
confirmação quando houver ambiguidade;
transparência sobre o que foi interpretado;
possibilidade de correção;
respostas curtas e acionáveis.

## 9. Guardrails

O agente deve evitar:

prometer retorno financeiro;
recomendar investimentos como garantia de resultado;
apresentar-se como consultor financeiro certificado;
induzir decisões de alto risco;
ocultar incertezas;
registrar informações ambíguas sem confirmação.

Quando necessário, o sistema deve utilizar linguagem de apoio à organização financeira, e não de aconselhamento financeiro profissional.

## 10. Dados e Privacidade

Uma implementação futura deverá considerar:

autenticação;
proteção de dados pessoais;
criptografia;
consentimento;
minimização de dados;
controle de acesso;
histórico de alterações;
conformidade com requisitos de privacidade aplicáveis.

## 11. Métricas de Produto

Possíveis métricas futuras:

taxa de conclusão de registros;
taxa de correção de categorias;
frequência de uso;
quantidade de registros por usuário;
retenção;
uso das metas;
tempo médio para registrar uma despesa;
taxa de mensagens ambíguas;
satisfação com as respostas.

## 12. Critérios de Validação do MVP

O conceito pode ser considerado validado inicialmente se usuários conseguirem:

registrar despesas sem utilizar formulário;
compreender a resposta do agente;
corrigir interpretações;
consultar informações financeiras;
criar metas simples;
perceber redução de esforço em comparação com processos manuais.

## 13. Possível Arquitetura Futura

Interface de Chat
      ↓
Orquestração
      ↓
LLM / Interpretação
      ↓
Regras de Negócio
      ↓
Banco de Dados
      ↓
Relatórios / Metas
      ↓
Resposta Conversacional

