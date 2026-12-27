# Capítulo IV — Relações

## Par ordenado

* **Definição:** objeto \((a, b)\) em que a ordem importa (\(a\) é o 1º elemento; \(b\) é o 2º).
* **Igualdade:** \((a, b) = (c, d) \Leftrightarrow a = c \text{ e } b = d\).
* **Diferença para conjunto:** \(\{a, b\} = \{b, a\}\), mas \((a, b) \neq (b, a)\) (para \(a \neq b\)).

## Representação gráfica

* **Plano cartesiano:** dois eixos perpendiculares na origem \(O(0, 0)\):
  * **Eixo \(Ox\) (horizontal):** abscissas.
  * **Eixo \(Oy\) (vertical):** ordenadas.
* **Correspondência biunívoca (\(P \leftrightarrow \mathbb{R}^2\)):** cada ponto \(P\) corresponde a um único par \((x, y)\) e vice-versa.

| Posição no plano | Condição |
| :--- | :--- |
| **Origem (\(O\))** | \(x = 0 \text{ e } y = 0\) |
| **Eixo \(Ox\)** | \(y = 0\) |
| **Eixo \(Oy\)** | \(x = 0\) |
| **1º Quadrante** | \(x > 0 \text{ e } y > 0\) |
| **2º Quadrante** | \(x < 0 \text{ e } y > 0\) |
| **3º Quadrante** | \(x < 0 \text{ e } y < 0\) |
| **4º Quadrante** | \(x > 0 \text{ e } y < 0\) |
| **Bissetriz ímpar (\(b_{13}\))** | \(x = y\) |
| **Bissetriz par (\(b_{24}\))** | \(x = -y\) |

## Produto cartesiano

* **Definição:** \(A \times B = \{(x, y) \mid x \in A \text{ e } y \in B\}\).
* **Caso particular:** \(A \times A = A^2\).
* **Propriedades:**
  * \(A \times B \neq B \times A\) *(exceto se \(A = B\), \(A = \emptyset\) ou \(B = \emptyset\))*.
  * \(A \times \emptyset = \emptyset\) e \(\emptyset \times B = \emptyset\).
  * \(n(A \times B) = n(A) \cdot n(B)\).

## Relação binária

* **Definição:** todo subconjunto \(R\) de \(A \times B\) (\(R \subset A \times B\)).
* **Termos:** \(A\) é o conjunto de partida; \(B\) é o conjunto de chegada (contradomínio).
* **Total de relações de \(A\) em \(B\):** \(2^{m \cdot n}\), onde \(m = n(A)\) e \(n = n(B)\).

## Domínio e imagem

Seja \(R \subset A \times B\):

* **Domínio (\(D\)):** \(x \in D \Leftrightarrow \exists y,\; y \in B \mid (x, y) \in R\) *(com \(D \subset A\))*.
* **Imagem (\(\text{Im}\)):** \(y \in \text{Im} \Leftrightarrow \exists x,\; x \in A \mid (x, y) \in R\) *(com \(\text{Im} \subset B\))*.

## Relação inversa

* **Definição:** \(R^{-1} = \{(y, x) \in B \times A \mid (x, y) \in R\}\).
* **Equivalência:** \((y, x) \in R^{-1} \Leftrightarrow (x, y) \in R\).

## Propriedades

1. \(D(R^{-1}) = \text{Im}(R)\)
2. \(\text{Im}(R^{-1}) = D(R)\)
3. \((R^{-1})^{-1} = R\)



---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
