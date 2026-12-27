# Plano de Estudos: Lógica, Estruturas Discretas e Verificação Formal

---

## 1. Classificação da Bibliografia

Para estruturar esta trilha em nível de graduação em Ciência da Computação e Engenharia de Software (com aplicações diretas em segurança, criptografia e verificação de sistemas), a bibliografia foi hierarquizada da seguinte forma:

* **Livro Base: *Matemática Discreta e suas Aplicações* (Kenneth H. Rosen)**
  * **Justificativa:** É o padrão-ouro mundial para estruturar cursos universitários de Matemática Discreta. Ele fornece o rigor formal, as técnicas de demonstração (indução, contradição, contrapositiva), a álgebra discreta (teoria dos números, relações, grafos) e uma quantidade massiva de exercícios graduados que conectam matemática pura diretamente à computação.
* **Livro Complementar 1 (Nivelamento e Alicerce): *Fundamentos de Matemática Elementar — Vol. 1: Conjuntos e Funções* (Gelson Iezzi & Carlos Murakami)**
  * **Papel na Trilha:** Nivelamento algébrico e funcional. Garante que definições de domínio, contradomínio, imagem, injetividade, sobrejetividade, bijetividade e composição de funções estejam automatizadas antes de enfrentar demonstrações formais e análise assintótica.
* **Livro Complementar 2 (Treino Combinatório): *Fundamentos de Matemática Elementar — Vol. 5: Combinatória e Probabilidade* (Gelson Iezzi & Samuel Hazzan)**
  * **Papel na Trilha:** Aquecimento intensivo de raciocínio de contagem. Serve para destravar a intuição em permutações, combinações e princípio da inclusão-exclusão através de problemas clássicos, preparando o terreno para a combinatória avançada e relações de recorrência do Rosen.
* **Livro Complementar 3 (Aplicação Computacional e Engenharia de Verificação): *Logic in Computer Science: Modelling and Reasoning about Systems* (Michael Huth & Mark Ryan)**
  * **Papel na Trilha:** Aprofundamento técnico e prático. Enquanto o Rosen apresenta a lógica como ferramenta matemática, Huth & Ryan transformam a lógica em engenharia: dedução natural, resolvedores SAT, lógica temporal (LTL/CTL) e verificação formal de modelos (*Model Checking*) para provar que sistemas concorrentes e protocolos não possuem *bugs* críticos.

---

## 2. Cronograma Modular

A trilha está dividida em **8 Módulos Lógicos**, organizados por densidade conceitual e encadeamento prático, com entregas de código em todos os módulos.

| Módulo | Tópico Central | Leitura (Base + Complementos) | Prática / Exercícios (Papel & Código) | Ideia de Post no LinkedIn (Build in Public) |
| :--- | :--- | :--- | :--- | :--- |
| **Módulo 1** | **Fundamentos: Conjuntos, Funções e Lógica Proposicional** | **Base:** Rosen Cap. 1 (1.1 a 1.3) e Cap. 2 (2.1 a 2.3)<br>**Comp. 1:** FME Vol. 1 (Caps. I a IV e Apêndice: Princípio da indução finita) | * Traduzir especificações de requisitos em fórmulas proposicionais.<br>* Demonstrar bijetividade de funções e invertibilidade.<br>* **Código:** Implementar um avaliador de tabelas-verdade e verificador de tautologias/equivalências lógicas do zero (em C, Python ou Rust). | **"Como transformar requisitos ambíguos de software em álgebra booleana verificável"** — Mostrar um trecho de código do seu avaliador de tabelas-verdade detectando contradições em regras de negócio. |
| **Módulo 2** | **Lógica de Predicados, Quantificadores e Métodos de Prova** | **Base:** Rosen Cap. 1 (1.4 a 1.8)<br>**Comp. 3:** Huth & Ryan Cap. 1 (1.1 a 1.4 - Dedução Natural) | * Negar declarações com quantificadores aninhados ($\forall, \exists$).<br>* Escrever provas formais por contrapositiva, contradição e exaustão.<br>* Aplicar regras de Dedução Natural (eliminação e introdução de conectivos).<br>* **Código:** Implementar um verificador de passos de Dedução Natural (validando *Modus Ponens*, introdução/eliminação de $\land, \lor, \to$ e avaliação de quantificadores sobre um domínio finito). | **"Por que testar 1.000 casos não prova que seu código funciona (e como a lógica de predicados resolve isso)"** — Explicar a diferença entre teste empírico e prova matemática usando um exemplo real de invariante de loop e seu verificador de provas. |
| **Módulo 3** | **Indução Matemática, Recursão e Corretude de Algoritmos** | **Base:** Rosen Cap. 5 (5.1 a 5.4)<br>**Comp. 1:** FME Vol. 1 (Apêndice sobre Princípio da Indução Finita) | * Provar propriedades numéricas e estruturais usando Indução Fraca, Forte e Estrutural.<br>* Definir estruturas recursivas (árvores, listas) e provar suas propriedades.<br>* **Código:** Escrever algoritmos recursivos e anotar formalmente suas pré-condições, pós-condições e invariantes (com asserções verificáveis em tempo de execução). | **"Provando matematicamente que um algoritmo recursivo sempre termina e retorna o resultado certo"** — Passo a passo visual de uma prova por indução estrutural aplicada a uma árvore binária. |
| **Módulo 4** | **Teoria dos Números, Aritmética Modular e Criptografia** | **Base:** Rosen Cap. 4 (4.1 a 4.6)<br>**Comp. 1:** FME Vol. 1 (Noções de divisibilidade/inteiros, se necessário revisar) | * Executar manualmente o Algoritmo de Euclides Estendido, Pequeno Teorema de Fermat e Teorema Chinês do Resto.<br>* Resolver congruências lineares.<br>* **Código:** Implementar exponenciação modular rápida (*Square-and-Multiply*) e o esquema RSA didático sem bibliotecas criptográficas prontas. | **"A matemática por trás da segurança digital: implementando Exponenciação Modular e RSA do zero"** — Explicar o custo computacional de fatoração vs. eficiência da aritmética modular com benchmarks do seu código. |
| **Módulo 5** | **Combinatória, Contagem Avançada e Recorrências** | **Base:** Rosen Cap. 6 (6.1 a 6.5) e Cap. 8 (8.1 a 8.5)<br>**Comp. 2:** FME Vol. 5 (Caps. I a V - Princípio Fundamental, Permutações, Combinações, Binômio) | * Resolver problemas de contagem usando Princípio da Casa dos Pombos e Inclusão-Exclusão.<br>* Resolver relações de recorrência lineares homogêneas e não-homogêneas.<br>* **Código:** Modelar relações de recorrência e comparar o crescimento assintótico empírico vs. teórico. | **"O Princípio da Casa dos Pombos na Engenharia de Software: colisões de hash e limites de compressão"** — Post prático demonstrando por que colisões em tabelas hash são matematicamente inevitáveis. |
| **Módulo 6** | **Relações, Ordens Parciais e Teoria dos Grafos** | **Base:** Rosen Cap. 9 (9.1, 9.3, 9.5, 9.6) e Cap. 10 (10.1 a 10.6) | * Identificar propriedades de relações (reflexiva, simétrica, transitiva), fechos e equivalências.<br>* Representar grafos (matrizes e listas de adjacência), detectar ciclos, conectividade e caminhos mínimos.<br>* **Código:** Implementar busca (BFS/DFS), ordenação topológica (aplicada a dependências de build/DAGs) e Dijkstra. | **"Como gerenciadores de pacotes (npm, cargo, pip) resolvem dependências usando Grafos Direcionados Acíclicos (DAGs)"** — Diagrama + código de ordenação topológica detectando dependências circulares. |
| **Módulo 7** | **Árvores, Máquinas de Estado Finito e Linguagens Formais** | **Base:** Rosen Cap. 11 (11.1 a 11.4) e Cap. 13 (13.1 a 13.4) | * Construir árvores geradoras mínimas (Prim/Kruskal) e códigos de Huffman.<br>* Desenhar Autômatos Finitos Determinísticos (AFD) e Não-Determinísticos (AFN) para reconhecer padrões.<br>* **Código:** Implementar um motor simples de Expressões Regulares (Regex) baseado em autômatos finitos. | **"Por dentro de um motor de Regex: construindo um Autômato Finito do zero"** — Explicar como autômatos processam strings em tempo linear $O(n)$ e evitar armadilhas de *catastrophic backtracking*. |
| **Módulo 8** | **Lógica Computacional Avançada e Verificação Formal (Model Checking)** | **Base:** Huth & Ryan Cap. 2 (Lógica de Predicados), Cap. 3 (LTL/CTL Model Checking) e Cap. 4 (Hoare Logic) | * Especificar propriedades de segurança (*Safety*) e vivacidade (*Liveness*) em LTL e CTL.<br>* Aplicar Lógica de Hoare ($\{P\} C \{Q\}$) para verificar blocos de código imperativo.<br>* **Código & Ferramenta:** Implementar um calculador de pré-condição mais fraca (*Weakest Precondition*) para atribuições/condicionais e modelar um protocolo concorrente no NuSMV ou Z3 para verificar ausência de *deadlocks*. | **"Como a indústria aeroespacial e financeira usa Model Checking para provar ausência de deadlocks"** — Mostrar um modelo formal de protocolo de comunicação e o contraexemplo gerado quando uma falha é injetada. |

---

## 3. Trabalhos Práticos / Projetos Integradores

Para consolidar o conhecimento em nível de portfólio de engenharia, você desenvolverá **2 Projetos Integradores** robustos ao longo da trilha.

### Projeto Integrador 1 (Após o Módulo 4): *CryptoMath & Theorem Core*
* **Escopo:** Uma biblioteca de linha de comando (CLI) escrita em **C, Rust ou Python** (sem dependências externas para o núcleo matemático) dividida em dois submódulos:
  1. **Motor Proposicional:** Recebe fórmulas lógicas em string, gera a Árvore Sintática Abstrata (AST), converte para Forma Normal Conjuntiva (FNC) e verifica satisfatibilidade (mini SAT-solver via algoritmo DPLL básico).
  2. **Núcleo de Aritmética Modular:** Implementa inteiros de precisão arbitrária (ou operações seguras de 64/128 bits), Teste de Primalidade de Miller-Rabin, Algoritmo de Euclides Estendido, Inverso Modular e geração completa de chaves RSA com assinatura e verificação.
* **Entregáveis:** Repositório no GitHub com código limpo, suíte de testes unitários cobrindo casos de borda (números de Carmichael, fórmulas insatisfatíveis, overflow), `README.md` técnico explicando as provas matemáticas por trás dos algoritmos e um artigo/post detalhado no LinkedIn.
* **Critérios de Avaliação:**
  * **Rigor Matemático:** Corretude das provas de invariantes e ausência de falhas lógicas nos casos extremos.
  * **Eficiência Algorítmica:** Uso de exponenciação binária $O(\log e)$ e podas eficientes no SAT-solver.
  * **Qualidade de Engenharia:** Documentação clara conectando cada função do código à definição formal nos livros (Rosen / Huth & Ryan).

### Projeto Integrador 2 (Após o Módulo 8): Verificador Formal de Protocolos e Dependências

* **Escopo:** Uma ferramenta de análise estática e verificação de sistemas composta por duas partes integradas:
	1. **Analisador de Grafos de Dependência e Estados:** Lê um arquivo de configuração (JSON/YAML) descrevendo tarefas ou estados de um sistema distribuído, constrói o grafo direcionado, detecta ciclos (deadlocks estruturais) e calcula caminhos críticos.
	2. **Especificação e Verificação Temporal:** Modelagem de um protocolo real (ex: protocolo de consenso simplificado, controle de acesso concorrente ou máquina de estados de transações financeiras) utilizando um model checker profissional (NuSMV, TLA+ ou Z3 SMT Solver). Você deve formalizar pelo menos 4 propriedades críticas em LTL/CTL (ex: "Toda requisição eventualmente recebe resposta", "Dois processos nunca entram na seção crítica simultaneamente").
* **Entregáveis:** Repositório no GitHub contendo o analisador de grafos, os arquivos de especificação formal (.smv ou .py com Z3), logs de execução demonstrando o sistema passando nas verificações e um log de contraexemplo gerado intencionalmente ao introduzir um bug sutil de concorrência.
* **Critérios de Avaliação:**
	* **Expressividade Formal:** Capacidade de traduzir regras complexas de negócio/sistema em fórmulas LTL/CTL sem ambiguidades.
	* **Diagnóstico de Falhas:** Clareza na interpretação do traço de contraexemplo gerado pelo model checker para corrigir o bug de design.
	* **Impacto de Portfólio:** Apresentação visual (diagramas de transição de estados) no README.md demonstrando domínio de métodos formais aplicados à engenharia de software.
