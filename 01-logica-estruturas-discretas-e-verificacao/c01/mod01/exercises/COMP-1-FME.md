# Módulo 1 - Fundamentos: Conjuntos, Funções e Lógica Proposicional

## Capítulo I — Noções de lógica
### Exercícios

**Questão 01)**
São proposições os itens e os seus valores são:
a) V; **b) F *(marcado originalmente como V)***; c) V; d) V; e) V; f) F; g) V *(o item h não é proposição)*.

**Questão 02)**
a) $3 \cdot 7 \neq 21$ - F
b) $3 \cdot (11 - 7) = 5$ - F
c) $3 \cdot 2 + 1 \le 4$ - F
d) $5 \cdot 7 - 2 > 5 \cdot 6$ - V
e) $\left(\frac{1}{2}\right)^7 \ge \left(\frac{1}{2}\right)^3$ - F *(erro de digitação no denominador original: $\frac{1}{3}$)*
f) $\sqrt{2} \ge 1$ - V
g) $-(-4) < 7$ - V
h) $3 \nmid 7$ - V

**Questão 03)**
a) V; b) V; c) V; d) F; e) V; f) F; g) F

**Questão 04)**
a) V; b) V; c) V; d) V; e) F; f) F; g) V.

**Questão 05)**
a) F; b) V; c) V; d) V; e) F; f) V; g) V; h) V.

**Questão 06)**
**P1.** $p \to (r \lor s)$ é falsa.  
Logo, `p` é verdadeira e $(r \lor s)$ é falsa; sendo assim, `r` é falsa **e** `s` é falsa (para que a disjunção seja falsa, ambas precisam ser falsas).

**P2.** $(q \land \sim s) \leftrightarrow p$ é verdadeira.  
Logo, como `p` é verdadeira (por **P1**), então $(q \land \sim s)$ também é verdadeira. Como `s` é falsa, $\sim s$ é verdadeira, o que exige que `q` seja verdadeira para manter a conjunção verdadeira.

Dessa forma, `p` é verdadeira, `q` é verdadeira, `r` é falsa e `s` é falsa.

**Questão 07)**
a)
* $p \land q \Leftrightarrow q \land p$
  * Ambos os lados são `V` apenas quando $p = \text{V}$ e $q = \text{V}$ (e `F` nos demais casos); logo, a equivalência é válida.
* $(p \land q) \land r \Leftrightarrow p \land (q \land r)$
  * Ambos os lados são `V` apenas quando $p = \text{V}$, $q = \text{V}$ e $r = \text{V}$ (e `F` nos demais casos); logo, a equivalência é válida.
* $p \land p \Leftrightarrow p$
  * Como o valor está atrelado a `p`, ambos os lados vão ter o mesmo valor; logo, a equivalência é válida.
* $p \land v \Leftrightarrow p$
  * Como o valor está atrelado a `p`, pois `v` é uma tautologia, ambos os lados vão ter o mesmo valor; logo, a equivalência é válida.
* $p \land f \Leftrightarrow f$
  * Como `f` é sempre falsa, o valor de `p` não interfere no resultado, permanecendo falsa em ambos os lados; logo, a equivalência é válida.

b)
* $p \lor q \Leftrightarrow q \lor p$
  * Ambos os lados são `F` apenas quando `p` e `q` são `F` (e `V` nos demais casos); logo, a equivalência é válida.
* $(p \lor q) \lor r \Leftrightarrow p \lor (q \lor r)$
  * Ambos os lados são `F` apenas quando `p`, `q` e `r` são `F` (e `V` nos demais casos); logo, a equivalência é válida.
* $p \lor p \Leftrightarrow p$
  * Ambos os lados são `F` apenas quando `p` é `F` (e `V` caso contrário); logo, a equivalência é válida.
* $p \lor v \Leftrightarrow v$
  * Como `v` é sempre `V`, ambos os lados sempre serão verdadeiros, não dependendo do valor de `p`; logo, a equivalência é válida.
* $p \lor f \Leftrightarrow p$
  * Como `f` é sempre `F`, ambos os lados são `F` apenas quando `p` também for (e `V` caso contrário); logo, a equivalência é válida.

c)

* $p \land (q \lor r) \Leftrightarrow (p \land q) \lor (p \land r)$
  * Ambos os lados são `V` apenas quando `p` é `V` e ao menos uma entre `q` ou `r` também é `V` (e `F` nos demais casos, ou seja, quando `p` é `F` ou quando `q` e `r` são ambas `F`); logo, a equivalência é válida.
* $p \lor (q \land r) \Leftrightarrow (p \lor q) \land (p \lor r)$
  * Ambos os lados são `F` apenas quando `p` é `F` e ao menos uma entre `q` ou `r` também é `F` (e `V` nos demais casos, ou seja, quando `p` é `V` ou quando `q` e `r` são ambas `V`); logo, a equivalência é válida.
* $p \land (p \lor q) \Leftrightarrow p$
  * Ambos os lados dependem apenas do valor de `p`, sendo `V` quando `p` for `V` e `F` caso contrário (independentemente de `q`); logo, a equivalência é válida.
* $p \lor (p \land q) \Leftrightarrow p$
  * Ambos os lados dependem apenas do valor de `p`, sendo `V` quando `p` for `V` e `F` caso contrário (independentemente de `q`); logo, a equivalência é válida.

d)
* $\sim(\sim p) \Leftrightarrow p$
  * Como a dupla negação se anula, ambos os lados assumem sempre o mesmo valor lógico de `p` (`V` quando `p` é `V` e `F` quando `p` é `F`); logo, a equivalência é válida.
* $\sim(p \land q) \Leftrightarrow \sim p \lor \sim q$
  * Ambos os lados são `F` apenas quando `p` e `q` são `V` (e `V` caso contrário); logo, a equivalência é válida.
* $\sim(p \lor q) \Leftrightarrow \sim p \land \sim q$
  * Ambos os lados são `V` apenas quando `p` e `q` são `F` (e `F` caso contrário); logo, a equivalência é válida.


**Questão 08)**
a) $x^2 - 5x + 4 = 0$
$(\exists x)(x^2 - 5x + 4 = 0)$

b) $(a + 1)(a - 1) = a^2 - 1$
$(\forall a)((a + 1)(a - 1) = a^2 - 1)$

c) $\frac{y}{3} + \frac{y}{4} \neq \frac{y}{7}$ *(estava $\forall y$, mas falha para $y = 0$)*
$(\exists y)\left(\frac{y}{3} + \frac{y}{4} \neq \frac{y}{7}\right)$

d) $\sqrt{m^2} + 9 \neq m + 3$
$(\forall m)(\sqrt{m^2} + 9 \neq m + 3)$

e) $-(-x) = x$
$(\forall x)(-(-x) = x)$

f) $5a + 4 \leqslant 11$ *(estava $\exists x$, variável incorreta)*
$(\exists a)(5a + 4 \leqslant 11)$

g) $\sqrt{x^2} = x$
$(\exists x)(\sqrt{x^2} = x)$

h) $\frac{a^2 - a}{a} = a - 1$ *(estava $\forall x$, variável incorreta e falha para $a = 0$)*
$(\exists a)\left(\frac{a^2 - a}{a} = a - 1\right)$





### Desempenho

| Questão | Total de itens | Acertos | Erros | Itens para revisar |
| :--- | :---: | :---: | :---: | :--- |
| **Questão 01** | 8 | 7 | 1 | **1b** (valor lógico incorreto) |
| **Questão 02** | 8 | 7 | 1 | **2e** (erro de digitação na base) |
| **Questão 03** | 7 | 7 | 0 | — |
| **Questão 04** | 7 | 6 | 1 | **4g** (condicional $F \to F \equiv V$) |
| **Questão 05** | 8 | 8 | 0 | — |
| **Questão 06** | 4 | 4 | 0 | — *(ajustar justificativa de **P1**)* |
| **Questão 07** | 17 | 17 | 0 | — *(refinar redação de **7b.5**, **7c.1**, **7c.3** e **7d.1**)* |
| **Questão 08** | 8 | 6 | 2 | **8c** (caso $y = 0$), **8h** (divisão por zero em $a = 0$) *(ajustar variável em **8f**)* |
| **Total** | **67** | **62** | **5** | **92,5% de aproveitamento** |




---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
