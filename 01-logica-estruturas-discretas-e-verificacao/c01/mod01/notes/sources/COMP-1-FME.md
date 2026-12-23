# Módulo 1 - Fundamentos: Conjuntos, Funções e Lógica Proposicional

## Capítulo I — Noções de lógica

### Definição de Proposição
* Sentença declarativa (afirmativa ou negativa) à qual se pode atribuir exatamente um valor lógico: **verdadeiro (V)** ou **falso (F)**.
* *Princípios fundamentais:* não contradição (não pode ser V e F simultaneamente) e terceiro excluído (ou é V, ou é F).

### Negação ($\sim p$)
* Inverte o valor lógico de uma proposição $p$: se $p$ é **V**, $\sim p$ é **F**; se $p$ é **F**, $\sim p$ é **V**.

### Proposição composta — Conectivos
* **Conjunção ($p \land q$ — "e"):** é **V** somente quando ambas as proposições ($p$ e $q$) são **V**.
* **Disjunção ($p \lor q$ — "ou"):** é **F** somente quando ambas as proposições ($p$ e $q$) são **F**.

### Condicionais
* **Condicional ($p \to q$ — "se $p$, então $q$"):** é **F** apenas no caso $V \to F$ (antecedente verdadeiro e consequente falso).
* **Bicondicional ($p \leftrightarrow q$ — "$p$ se, e somente se, $q$"):** é **V** quando $p$ e $q$ possuem valores lógicos iguais ($V \leftrightarrow V$ ou $F \leftrightarrow F$).

### Tautologias
* Proposição composta cujo valor lógico é sempre **V**, independentemente dos valores lógicos das proposições simples que a compõem.

### Proposições logicamente falsas (Contradições)
* Proposição composta cujo valor lógico é sempre **F**, independentemente dos valores lógicos das proposições simples que a compõem.

### Relação de implicação ($p \Rightarrow q$)
* Ocorre quando a condicional $p \to q$ é uma **tautologia** (não existe caso em que $p$ seja V e $q$ seja F).

### Relação de equivalência ($p \Leftrightarrow q$)
* Ocorre quando a bicondicional $p \leftrightarrow q$ é uma **tautologia** (as tabelas-verdade de $p$ e $q$ são idênticas).

### Sentenças abertas e quantificadores
* **Sentença aberta:** expressão com variáveis que só assume valor lógico (V ou F) quando substituímos as variáveis por elementos de um conjunto universo ou aplicamos quantificadores.
* **Quantificador universal ($\forall$ — "para todo"):** afirma que a propriedade vale para todos os elementos do conjunto.
* **Quantificador existencial ($\exists$ — "existe"):** afirma que pelo menos um elemento satisfaz a propriedade ($\exists|$ indica existência e unicidade: "existe um único").

### Como negar proposições
* **Conjunção (Leis de De Morgan):** $\sim(p \land q) \Leftrightarrow \sim p \lor \sim q$
* **Disjunção (Leis de De Morgan):** $\sim(p \lor q) \Leftrightarrow \sim p \land \sim q$
* **Condicional:** $\sim(p \to q) \Leftrightarrow p \land \sim q$ *(mantém a primeira e nega a segunda)*
* **Quantificadores:** troca-se o quantificador e nega-se a sentença aberta:
  * $\sim(\forall x)(p(x)) \Leftrightarrow (\exists x)(\sim p(x))$
  * $\sim(\exists x)(p(x)) \Leftrightarrow (\forall x)(\sim p(x))$


---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*. 