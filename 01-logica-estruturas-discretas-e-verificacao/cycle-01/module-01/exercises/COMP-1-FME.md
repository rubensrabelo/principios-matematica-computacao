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

**Questão 06)**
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
  * 
* $(p \lor q) \lor r \Leftrightarrow p \lor (q \lor r)$
  * 
* $p \lor p \Leftrightarrow p$
  * 
* $p \lor v \Leftrightarrow v$
  * 
* $p \lor f \Leftrightarrow p$
  * 



### Desempenho

| Questão | Total de itens | Acertos | Erros | Itens para revisar |
| :--- | :---: | :---: | :---: | :--- |
| **Questão 01** | 8 | 7 | 1 | **1b** (valor lógico incorreto) |
| **Questão 02** | 8 | 7 | 1 | **2e** (erro de digitação na base) |
| **Questão 03** | 7 | 7 | 0 | — |
| **Questão 04** | 7 | 6 | 1 | **4g** (condicional $F \to F \equiv V$) |
| **Questão 05** | 8 | 8 | 0 | — |
| **Questão 06** | 4 | 4 | 0 | — *(ajustar justificativa de **P1**)* |
| **Total** | **42** | **39** | **3** | **92,9% de aproveitamento** |


---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
