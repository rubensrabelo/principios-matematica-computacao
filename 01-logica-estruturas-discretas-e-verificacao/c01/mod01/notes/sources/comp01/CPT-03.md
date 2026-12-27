# Capítulo III — Conjuntos numéricos ¹

## Conjunto dos números naturais (\(\mathbb{N}\))

* **Definição:** \(\mathbb{N} = \{0, 1, 2, 3, 4, \dots\}\) e \(\mathbb{N}^* = \mathbb{N} - \{0\}\).
* **Propriedades (\(\forall a, b, c \in \mathbb{N}\)):**
  * **Fechamento:** \((a + b) \in \mathbb{N}\) e \((a \cdot b) \in \mathbb{N}\) *(não fechado para \(-\) e \(\div\))*.
  * **Comutativa:** \(a + b = b + a\) e \(a \cdot b = b \cdot a\).
  * **Associativa:** \((a + b) + c = a + (b + c)\) e \((a \cdot b) \cdot c = a \cdot (b \cdot c)\).
  * **Elemento neutro:** \(a + 0 = a\) e \(a \cdot 1 = a\).
  * **Distributiva:** \(a \cdot (b + c) = a \cdot b + a \cdot c\).
  * **Boa ordenação:** todo subconjunto não vazio de \(\mathbb{N}\) possui um menor elemento.

## Conjunto dos números inteiros (\(\mathbb{Z}\))

* **Definição:** \(\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}\) *(com \(\mathbb{N} \subset \mathbb{Z}\))*.
* **Subconjuntos:** \(\mathbb{Z}^* = \mathbb{Z} - \{0\}\), \(\mathbb{Z}_+ = \mathbb{N}\), \(\mathbb{Z}_+^* = \mathbb{N}^*\), \(\mathbb{Z}_- = \{\dots, -2, -1, 0\}\) e \(\mathbb{Z}_-^* = \{\dots, -2, -1\}\).
* **Novas propriedades (\(\forall a, b \in \mathbb{Z}\)):** mantém as de \(\mathbb{N}\) e ganha:
  * **Fechamento na subtração:** \((a - b) \in \mathbb{Z}\) *(ainda não fechado para \(\div\))*.
  * **Elemento oposto:** \(\forall a \in \mathbb{Z},\; \exists (-a) \in \mathbb{Z} \mid a + (-a) = 0\).
* **Reta orientada:** \(0\) é a origem; \(\mathbb{Z}_+^*\) à direita; \(\mathbb{Z}_-^*\) à esquerda. O simétrico \(-a\) tem a mesma distância de \(0\) que \(a\).

### Divisibilidade em \(\mathbb{Z}\)

* **Divisor (\(a \mid b\)):** \(a \mid b \Leftrightarrow (\exists c \in \mathbb{Z})(c \cdot a = b)\).
* **Conjunto dos divisores:** \(D(a) = \{x \in \mathbb{Z} \mid x \mid a\}\).
* **Número primo (\(p\)):** \(p \notin \{0, 1, -1\}\) e \(D(p) = \{1, -1, p, -p\}\).

## Conjunto dos números racionais (\(\mathbb{Q}\))

* **Definição:** \(\mathbb{Q} = \left\{ \frac{a}{b} \;\middle\vert{}\; a \in \mathbb{Z} \text{ e } b \in \mathbb{Z}^* \right\}\) *(com \(\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q}\))*.
* **Operações fundamentais** (\(b \neq 0, d \neq 0\)):
  * **Igualdade:** \(\frac{a}{b} = \frac{c}{d} \Leftrightarrow a \cdot d = b \cdot c\)
  * **Adição:** \(\frac{a}{b} + \frac{c}{d} = \frac{a \cdot d + b \cdot c}{b \cdot d}\)
  * **Multiplicação:** \(\frac{a}{b} \cdot \frac{c}{d} = \frac{a \cdot c}{b \cdot d}\)
* **Fração irredutível:** \(\frac{a}{b}\) com \(\text{mdc}(a, b) = 1\).
* **Novas propriedades (\(\forall x, y \in \mathbb{Q}\)):** mantém as de \(\mathbb{Z}\) e ganha:
  * **Elemento inverso:** \(\forall x \in \mathbb{Q}^*,\; \exists x^{-1} \in \mathbb{Q}^* \mid x \cdot x^{-1} = 1\).
  * **Fechamento na divisão:** para \(x \in \mathbb{Q}\) e \(y \in \mathbb{Q}^*\), \(\frac{x}{y} = x \cdot y^{-1} \in \mathbb{Q}\).
  * **Densidade:** entre dois racionais distintos sempre existe outro racional.
* **Representação decimal e geratriz:**
  * **Decimal exata:** finitas casas após a vírgula *(denominador irredutível só com fatores \(2\) e/ou \(5\))*.
  * **Dízima periódica:** infinitas casas com período repetitivo.
  * **Fração geratriz:** numerador = *(inteiro + antiperíodo + período) \(-\) (inteiro + antiperíodo)*; denominador = um \(9\) por algarismo do período seguido de um \(0\) por algarismo do antiperíodo.

## Conjunto dos números reais (\(\mathbb{R}\))

* **Definição:** \(\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} - \mathbb{Q})\), com \(\mathbb{Q} \cap (\mathbb{R} - \mathbb{Q}) = \emptyset\).
* **Irracionais (\(\mathbb{R} - \mathbb{Q}\)):** representação decimal infinita e não periódica.
  * Se \(p\) é primo positivo, \(\sqrt{p} \notin \mathbb{Q}\).
  * Se \(\alpha \notin \mathbb{Q}\) e \(r \in \mathbb{Q}^*\), então \(\alpha \pm r\), \(\alpha \cdot r\), \(\frac{\alpha}{r}\) e \(\frac{r}{\alpha}\) são irracionais *(operações entre dois irracionais podem dar racional)*.
* **Propriedades:** corpo ordenado completo; \(\forall a \in \mathbb{R}_+\) e \(n \in \mathbb{N}^*\), existe \(\sqrt[n]{a} \in \mathbb{R}_+\).
* **Reta real:** correspondência biunívoca com \(\mathbb{R}\). \(a < x\) se \(x\) está à direita de \(a\), e \(a > x\) se está à esquerda.

## Intervalos

Dados \(a, b \in \mathbb{R}\) com \(a < b\):

| Notação | Descrição | Conjunto |
| :--- | :--- | :--- |
| \([a, b]\) | Fechado | \(\{x \in \mathbb{R} \mid a \leqslant x \leqslant b\}\) |
| \(]a, b[\) ou \((a, b)\) | Aberto | \(\{x \in \mathbb{R} \mid a < x < b\}\) |
| \([a, b[\) ou \([a, b)\) | Fechado à esq., aberto à dir. | \(\{x \in \mathbb{R} \mid a \leqslant x < b\}\) |
| \(]a, b]\) ou \((a, b]\) | Aberto à esq., fechado à dir. | \(\{x \in \mathbb{R} \mid a < x \leqslant b\}\) |
| \([a, +\infty[\) | Fechado à esq. até \(+\infty\) | \(\{x \in \mathbb{R} \mid x \geqslant a\}\) |
| \(]a, +\infty[\) | Aberto à esq. até \(+\infty\) | \(\{x \in \mathbb{R} \mid x > a\}\) |
| \(]-\infty, b]\) | De \(-\infty\) até fechado à dir. | \(\{x \in \mathbb{R} \mid x \leqslant b\}\) |
| \(]-\infty, b[\) | De \(-\infty\) até aberto à dir. | \(\{x \in \mathbb{R} \mid x < b\}\) |
| \(]-\infty, +\infty[\) | Reta real completa | \(\mathbb{R}\) |

## Conjunto dos números complexos (\(\mathbb{C}\))

* **Definição:** \(\mathbb{C} = \{a + bi \mid a \in \mathbb{R},\; b \in \mathbb{R} \text{ e } i^2 = -1\}\), com \(\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}\).
* **Componentes de \(z = a + bi\):** \(a = \text{Re}(z)\) (parte real) e \(b = \text{Im}(z)\) (parte imaginária).
* **Casos particulares:** \(b = 0 \implies z \in \mathbb{R}\); \(a = 0 \text{ e } b \neq 0 \implies z = bi\) (imaginário puro).

## Apêndice — Princípio da indução finita (PIF)

* **Indução vulgar:** generalização por casos particulares *(não serve como prova matemática)*.
* **Princípio da indução finita:** para provar \(P(n)\) para todo \(n \in \mathbb{N}\) com \(n \geqslant n_0\):
  1. **Base de indução:** verificar que \(P(n_0)\) é verdadeira.
  2. **Passo indutivo:** provar que \(\forall k \geqslant n_0,\; P(k) \implies P(k + 1)\) *(assumindo \(P(k)\) como Hipótese de Indução)*.

---

¹ Voltar a estudar

---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
