# Capítulo II — Conjuntos ¹

## Conjunto – Elemento – Pertinência
* **Noções primitivas:** conjunto, elemento e relação de pertinência são conceitos aceitos sem definição formal.
* **Relação de pertinência ($\in$ e $\notin$):** relaciona exclusivamente **elemento** e **conjunto** ($x \in A$ lê-se "$x$ pertence a $A$").

## Descrição de um conjunto
* **Pela citação dos elementos:** lista-se os elementos entre chaves e separados por vírgula (ex.: $A = \{a, e, i, o, u\}$). A ordem e a repetição não alteram o conjunto.
* **Por uma propriedade:** define-se o conjunto por uma propriedade $P$ que caracteriza seus elementos (ex.: $A = \{x \mid x \text{ tem a propriedade } P\}$).

## Conjunto unitário – Conjunto vazio
* **Conjunto unitário:** possui exatamente um único elemento (ex.: $\{x \mid 2x + 1 = 7\} = \{3\}$).
* **Conjunto vazio ($\varnothing$ ou $\{\}$):** não possui nenhum elemento; é obtido por uma propriedade logicamente falsa (ex.: $\{x \mid x \neq x\} = \varnothing$).

## Conjunto universo ($U$)
* Conjunto ao qual pertencem todos os elementos envolvidos em um determinado estudo ou problema. A solução de uma equação ou sentença aberta depende diretamente de $U$.

## Conjuntos iguais ($A = B$)
* Dois conjuntos $A$ e $B$ são iguais quando possuem exatamente os mesmos elementos:
  $$A = B \Leftrightarrow (\forall x)(x \in A \Leftrightarrow x \in B)$$

## Subconjuntos ($A \subset B$)
* Um conjunto $A$ é subconjunto de $B$ ($A$ está contido em $B$) se todo elemento de $A$ também pertence a $B$:
  $$A \subset B \Leftrightarrow (\forall x)(x \in A \Rightarrow x \in B)$$
* *Observação:* $\subset$ e $\supset$ relacionam **conjunto** com **conjunto**.

## Conjuntos iguais (via inclusão)
* Como todo elemento de $A$ é elemento de $B$ ($A \subset B$) e vice-versa ($B \subset A$), reescrevemos a igualdade por meio da inclusão:
  $$A = B \Leftrightarrow (A \subset B \text{ e } B \subset A)$$
* **Método de demonstração:** para provar que $A = B$, devemos provar que $A \subset B$ e $B \subset A$.

## Propriedades da inclusão
* **Reflexiva:** $\forall A,\; A \subset A$
* **Antissimétrica:** $(A \subset B \text{ e } B \subset A) \Rightarrow A = B$
* **Transitiva:** $(A \subset B \text{ e } B \subset C) \Rightarrow A \subset C$
* **Conjunto vazio:** $\varnothing \subset A$, para qualquer conjunto $A$.

## Conjunto das partes ($\mathscr{P}(A)$)
* É o conjunto formado por **todos os subconjuntos** de um conjunto $A$ (incluindo $\varnothing$ e o próprio $A$):
  $$\mathscr{P}(A) = \{X \mid X \subset A\}$$
* **Número de elementos:** se $A$ tem $n$ elementos, então $\mathscr{P}(A)$ possui $2^n$ elementos.

## Reunião de conjuntos ($A \cup B$)
* Dados dois conjuntos $A$ e $B$, chama-se **reunião** (ou **união**) de $A$ e $B$ o conjunto formado pelos elementos que pertencem a $A$ **ou** a $B$:
  $$A \cup B = \{x \mid x \in A \text{ ou } x \in B\}$$

## Propriedades da reunião
Sendo $A$, $B$ e $C$ conjuntos quaisquer, valem as seguintes propriedades:
* **Idempotente:** $A \cup A = A$
* **Elemento neutro:** $A \cup \varnothing = A$
* **Comutativa:** $A \cup B = B \cup A$
* **Associativa:** $(A \cup B) \cup C = A \cup (B \cup C)$

## Interseção de conjuntos ($A \cap B$)
* Dados dois conjuntos $A$ e $B$, chama-se **interseção** de $A$ e $B$ o conjunto formado pelos elementos que pertencem a $A$ **e** a $B$ simultaneamente:
  $$A \cap B = \{x \mid x \in A \text{ e } x \in B\}$$

## Propriedades da interseção
Sendo $A$, $B$ e $C$ conjuntos quaisquer, valem as seguintes propriedades:
* **Idempotente:** $A \cap A = A$
* **Elemento neutro:** $A \cap U = A$ *(onde $U$ é o conjunto universo)*
* **Comutativa:** $A \cap B = B \cap A$
* **Associativa:** $(A \cap B) \cap C = A \cap (B \cap C)$

## Conjuntos disjuntos
* Dois conjuntos $A$ e $B$ são chamados **disjuntos** quando não possuem nenhum elemento em comum, isto é, quando sua interseção é o conjunto vazio:
  $$A \text{ e } B \text{ são disjuntos} \Leftrightarrow A \cap B = \varnothing$$

## Propriedades (Reunião e Interseção)
Sendo $A$, $B$ e $C$ conjuntos quaisquer, relacionamos as duas operações por meio de:
* **Absorção:**
  * $A \cup (A \cap B) = A$
  * $A \cap (A \cup B) = A$
* **Distributiva da reunião em relação à interseção:**
  $$A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$$
* **Distributiva da interseção em relação à reunião:**
  $$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$$

## Diferença de conjuntos ($A - B$)
* Dados dois conjuntos $A$ e $B$, chama-se **diferença** entre $A$ e $B$ o conjunto formado pelos elementos de $A$ que **não** pertencem a $B$:
  $$A - B = \{x \mid x \in A \text{ e } x \notin B\}$$

## Complementar de $B$ em $A$ ($\complement_A^B$)
* Dados dois conjuntos $A$ e $B$, tais que **$B \subset A$**, chama-se **complementar de $B$ em relação a $A$** o conjunto $A - B$, ou seja, o conjunto dos elementos de $A$ que não pertencem a $B$:
  $$\complement_A^B = A - B \quad (\text{definido apenas quando } B \subset A)$$
* *Notação simplificada:* quando o conjunto maior é o conjunto universo ($U$), escrevemos o complementar de $B$ em $U$ como $\complement_U^B = \overline{B} = B' = U - B$.

## Propriedades da complementação
Sendo $B$ e $C$ subconjuntos de $A$ ($B \subset A$ e $C \subset A$), valem as seguintes propriedades:
* **Complementar e interseção/reunião:**
  * $\complement_A^B \cap B = \varnothing$
  * $\complement_A^B \cup B = A$
* **Complementar dos extremos:**
  * $\complement_A^A = \varnothing$
  * $\complement_A^\varnothing = A$
* **Complementar do complementar (involução):**
  $$\complement_A^{(\complement_A^B)} = B$$
* **Leis de De Morgan (para conjuntos):**
  * $\complement_A^{(B \cap C)} = \complement_A^B \cup \complement_A^C$
  * $\complement_A^{(B \cup C)} = \complement_A^B \cap \complement_A^C$

---

¹ Voltar a estudar

---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
