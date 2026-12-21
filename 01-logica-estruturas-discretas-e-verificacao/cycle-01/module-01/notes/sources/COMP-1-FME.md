# Módulo 1 - Fundamentos: Conjuntos, Funções e Lógica Proposicional

## Capítulo I — Noções de lógica

Definição de Proposição

Negação

Proposição composta - Conectivos
1. Conectivo $\land$
2. Conectivo $\lor$

Condicionais
1. Condicional $\to$
2. Condicional $\leftrightarrow$

Tautologias
Proposições logicamente falsas

Relação de implicação $\Rightarrow$
Relação de equivalência $\Leftrightarrow$

**Questão 07)**

**a) Propriedades da conjunção**
* $p \land q \Leftrightarrow q \land p$: Ambos os lados só são `V` quando $p = \text{V}$ e $q = \text{V}$ simultaneamente; nos demais casos, ambos são `F` *(Comutativa)*.
* $(p \land q) \land r \Leftrightarrow p \land (q \land r)$: Ambos os lados só são `V` no único caso em que $p, q, r$ são todas `V`; se qualquer uma for `F`, ambos os lados resultam em `F` *(Associativa)*.
* $p \land p \Leftrightarrow p$: Se $p = \text{V}$, temos $\text{V} \land \text{V} \equiv \text{V}$; se $p = \text{F}$, temos $\text{F} \land \text{F} \equiv \text{F}$ *(Idempotência)*.
* $p \land v \Leftrightarrow p$: Como $v$ é sempre `V`, o valor de $p \land \text{V}$ depende exclusivamente de $p$ (se $p=\text{V} \to \text{V}$; se $p=\text{F} \to \text{F}$) *(Elemento neutro)*.
* $p \land f \Leftrightarrow f$: Como $f$ é sempre `F`, a conjunção $p \land \text{F}$ será sempre `F`, independentemente de $p$ *(Elemento absorvente)*.



---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*. 