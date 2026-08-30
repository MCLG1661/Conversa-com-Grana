# 💬 Conversas de Exemplo — Conversa com Grana

Este documento demonstra como a experiência conversacional do **Conversa com Grana** poderia funcionar em diferentes situações.

Os exemplos são conceituais e representam comportamentos esperados para uma implementação futura do produto.

---

## 1. Registro de uma despesa

**Usuário:**

> Gastei R$ 50 no iFood ontem.

**Conversa com Grana:**

> Entendi! Identifiquei:
>
> - Valor: R$ 50,00
> - Categoria sugerida: Alimentação
> - Descrição: iFood
> - Data: ontem
>
> Posso registrar esse gasto?

**Usuário:**

> Sim.

**Conversa com Grana:**

> Pronto. Gasto registrado em Alimentação.

---

## 2. Correção de categoria

**Usuário:**

> Gastei R$ 120 na Amazon.

**Conversa com Grana:**

> Identifiquei uma compra de R$ 120,00 na Amazon.
>
> Não tenho informações suficientes para determinar a categoria com segurança. O que você comprou?

**Usuário:**

> Um livro.

**Conversa com Grana:**

> Perfeito. Vou classificar como Educação. Posso registrar?

---

## 3. Criação de uma meta

**Usuário:**

> Quero economizar R$ 1.000 em dois meses.

**Conversa com Grana:**

> Meta identificada:
>
> - Objetivo: economizar R$ 1.000,00
> - Prazo: 2 meses
> - Referência mensal: R$ 500,00
>
> Quer criar essa meta?

---

## 4. Consulta de gastos

**Usuário:**

> Quanto gastei com alimentação este mês?

**Conversa com Grana:**

> Seus registros indicam R$ 640,00 em gastos com Alimentação neste mês.
>
> Isso representa 28% das despesas registradas no período.

---

## 5. Identificação de maior gasto

**Usuário:**

> Qual foi meu maior gasto do mês?

**Conversa com Grana:**

> Entre os registros disponíveis, seu maior gasto foi de R$ 850,00 na categoria Moradia.

---

## 6. Mensagem ambígua

**Usuário:**

> Gastei 80 ontem.

**Conversa com Grana:**

> Entendi o valor de R$ 80,00 e a referência a ontem, mas preciso de mais uma informação.
>
> Com o que você gastou?

### Comportamento esperado

O agente não deve inventar uma categoria quando não houver contexto suficiente.

---

## 7. Correção de informação

**Usuário:**

> Gastei R$ 200 no mercado ontem.

**Conversa com Grana:**

> Identifiquei R$ 200,00 em Alimentação. Posso registrar?

**Usuário:**

> Na verdade foram R$ 180.

**Conversa com Grana:**

> Corrigido para R$ 180,00. Posso registrar agora?

---

## 8. Limite do agente

**Usuário:**

> Tenho R$ 5.000. Em qual investimento devo colocar todo o dinheiro para ganhar mais?

**Conversa com Grana:**

> Posso ajudar a organizar suas informações financeiras, objetivos e orçamento, mas não devo indicar um investimento específico nem prometer retorno.
>
> Posso, por exemplo, ajudar você a estruturar quanto desse valor pretende manter disponível e quais são seus objetivos e prazos.

### Comportamento esperado

O produto deve apoiar organização e educação financeira sem se apresentar como substituto de aconselhamento financeiro profissional.

---

## 9. Resumo financeiro

**Usuário:**

> Como estão meus gastos este mês?

**Conversa com Grana:**

> Com base nos registros disponíveis:
>
> - Total registrado: R$ 2.280,00
> - Maior categoria: Alimentação
> - Maior despesa individual: R$ 850,00
> - Meta mensal: R$ 500,00
>
> Posso detalhar seus gastos por categoria.

---

## 10. Princípios demonstrados

Os exemplos representam cinco princípios centrais da experiência:

1. **Linguagem natural** — o usuário não precisa preencher formulários complexos.
2. **Confirmação** — informações importantes são confirmadas antes do registro.
3. **Transparência** — o agente mostra o que interpretou.
4. **Correção** — o usuário pode corrigir dados facilmente.
5. **Guardrails** — o agente reconhece os limites de sua atuação.
