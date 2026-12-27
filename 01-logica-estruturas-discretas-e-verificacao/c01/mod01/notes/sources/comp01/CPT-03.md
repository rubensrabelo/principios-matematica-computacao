# Capítulo III — Conjuntos numéricos ¹

## Conjunto dos números naturais ($\mathbb{N}$)
* **Definição:** $\mathbb{N} = \{0, 1, 2, 3, 4, \dots\}$
* **Naturais não nulos:** $\mathbb{N}^* = \{1, 2, 3, 4, \dots\} = \mathbb{N} - \{0\}$

### Propriedades ($\forall a, b, c \in \mathbb{N}$)
* **Fechamento:** $(a + b) \in \mathbb{N}$ e $(a \cdot b) \in \mathbb{N}$ *(não fechado para $-$ e $\div$)*.
* **Comutativa:** $a + b = b + a$ e $a \cdot b = b \cdot a$
* **Associativa:** $(a + b) + c = a + (b + c)$ e $(a \cdot b) \cdot c = a \cdot (b \cdot c)$
* **Elemento neutro:** $a + 0 = a$ *(adição)* e $a \cdot 1 = a$ *(multiplicação)*
* **Distributiva:** $a \cdot (b + c) = a \cdot b + a \cdot c$
* **Boa Ordenação:** todo subconjunto não vazio de $\mathbb{N}$ possui um menor elemento.

## Conjunto dos números inteiros ($\mathbb{Z}$)
* **Definição:** $\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}$ *(note que $\mathbb{N} \subset \mathbb{Z}$)*.
* **Subconjuntos notáveis:**
  * Inteiros não nulos: $\mathbb{Z}^* = \mathbb{Z} - \{0\}$
  * Inteiros não negativos: $\mathbb{Z}_+ = \{0, 1, 2, 3, \dots\} = \mathbb{N}$
  * Inteiros positivos: $\mathbb{Z}_+^* = \{1, 2, 3, \dots\} = \mathbb{N}^*$
  * Inteiros não positivos: $\mathbb{Z}_- = \{\dots, -3, -2, -1, 0\}$
  * Inteiros negativos: $\mathbb{Z}_-^* = \{\dots, -3, -2, -1\}$

### Propriedades ($\forall a, b, c \in \mathbb{Z}$)
* Além das propriedades de $\mathbb{N}$ (fechamento para $+$ e $\cdot$, comutativa, associativa, elemento neutro e distributiva), $\mathbb{Z}$ possui:
* **Fechamento na subtração:** $(a - b) \in \mathbb{Z}$ *(ainda não fechado para $\div$)*.
* **Elemento oposto (simétrico aditivo):** $\forall a \in \mathbb{Z},\; \exists (-a) \in \mathbb{Z} \mid a + (-a) = 0$

### Os números inteiros e a reta
* Cada número inteiro corresponde a um ponto na reta orientada: o \(0\) é a origem, os positivos (\(\mathbb{Z}_+^*\)) ficam à direita e os negativos (\(\mathbb{Z}_-^*\)) ficam à esquerda, mantendo a mesma unidade de distância entre consecutivos.
* **Simétrico de um ponto:** a distância de \(-a\) até a origem \(0\) é igual à distância de \(a\) até \(0\).

```text
          ◄─────── distância d ───────►◄─────── distância d ───────►
  ◄───●───────●───────●───────●───────●───────●───────●───────●───────●───►
     -4      -3      -2      -1       0       1       2       3       4
             (-a)                  (origem)                  (a)
      ◄── Negativos (Z*₋) ──                  ── Positivos (Z*₊) ──►
```

### Divisibilidade
* **Divisor ($a \mid b$):** dados $a, b \in \mathbb{Z}$, dizemos que $a$ é divisor de $b$ ($b$ é divisível por $a$, ou $b$ é múltiplo de $a$) se existe um inteiro $c$ que multiplica $a$ resultando em $b$:
  $$a \mid b \Leftrightarrow (\exists c \in \mathbb{Z})(c \cdot a = b)$$
* **Conjunto dos divisores ($D(a)$):** conjunto de todos os inteiros que dividem $a$:
  $$D(a) = \{x \in \mathbb{Z} \mid x \mid a\}$$
* **Número primo ($p$):** um inteiro $p$ é primo quando possui exatamente quatro divisores inteiros:
  $$p \text{ é primo} \Leftrightarrow p \notin \{0, 1, -1\} \text{ e } D(p) = \{1, -1, p, -p\}$$

---

¹ Voltar a estudar

---

## Referência

Gelson Iezzi, Carlos Murakami. *Fundamentos de matemática elementar, 1: conjuntos e funções*.
