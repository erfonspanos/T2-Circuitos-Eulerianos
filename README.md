## Análise de espaço e tempo do algoritmo de Hierholzer
------------------------------------------------------------
I. ANÁLISE DE COMPLEXIDADE DE TEMPO
------------------------------------------------------------
A complexidade de tempo total do algoritmo é a soma de suas três partes principais: a verificação dos graus, a verificação da conectividade e a execução do algoritmo de Hierholzer em si.

1. Verificação de Graus Pares (areAllDegreesEven)
   - O método itera por todos os V vértices do grafo uma única vez.
   - Para cada vértice, a operação G.degree(v) é executada. Em uma representação de lista de adjacência (como a da algs4), a soma de todos os graus é 2*E. Portanto, a complexidade total desta verificação é proporcional a V + E.
   - Complexidade: O(V + E)

2. Verificação de Conectividade (isGraphConnected)
   - Este método primeiro encontra um vértice inicial (findStartVertex), o que leva O(V) no pior caso.
   - Em seguida, ele executa uma Busca em Largura (BFS) para percorrer o componente conexo do grafo.
   - Uma busca BFS padrão visita cada vértice e cada aresta uma única vez.
   - A complexidade da BFS é, portanto, O(V + E).
   - Complexidade: O(V + E)

3. Algoritmo de Hierholzer (Lógica principal no construtor)
   - a) Cópia das listas de adjacência: O código primeiro cria uma cópia do grafo. Isso envolve iterar sobre todos os V vértices e, para cada um, iterar sobre suas arestas. No total, 2*E elementos são copiados. Complexidade: O(V + E).
   - b) Loop principal (while !S.isEmpty()): Este é o núcleo do algoritmo.
     - Cada aresta do grafo é empurrada para a pilha S exatamente uma vez.
     - Cada aresta é "removida" da lista de adjacência copiada. A remoção de u-v envolve uma chamada a adj[u].dequeue() (que é O(1)) e uma chamada a removeEdge(adj, w, u).
     - O método removeEdge, na implementação fornecida, itera pela lista de adjacência de um vértice para encontrar e remover a aresta oposta. No pior caso, isso leva um tempo proporcional ao grau do vértice, ou seja, O(deg(w)).
     - Essa operação custosa é executada para cada aresta. Somando o custo para todas as arestas, o tempo total pode ser maior que O(V+E) nesta implementação específica.
     - **No entanto, a complexidade teórica do algoritmo de Hierholzer, com uma estrutura de dados que permite remoção em O(1), é O(V+E)**, pois cada aresta é visitada um número constante de vezes. Para fins de análise teórica do algoritmo (e não da implementação específica do removeEdge), consideramos este valor.

   - Complexidade (Teórica do Algoritmo): O(V + E)

----------------
>> Conclusão (Tempo):
A complexidade de tempo total do programa é a soma das partes:
O(V+E) [graus] + O(V+E) [conectividade] + O(V+E) [Hierholzer]
A complexidade de tempo geral é, portanto, **O(V + E)**.


------------------------------------------------------------
II. ANÁLISE DE COMPLEXIDADE DE ESPAÇO
------------------------------------------------------------

A complexidade de espaço é determinada pela quantidade de memória auxiliar utilizada pelos algoritmos, além do armazenamento do grafo original.

1. Verificação de Conectividade (isGraphConnected)
   - Utiliza um array de booleanos `visited` de tamanho V.
   - Utiliza uma fila `q` para a BFS que, no pior caso, pode armazenar cerca de V vértices.
   - Complexidade de espaço: O(V)

2. Algoritmo de Hierholzer (Lógica principal no construtor)
   - a) Cópia das listas de adjacência `adj`: Esta é a estrutura de dados mais significativa. Ela armazena uma cópia de todas as arestas do grafo. O espaço necessário é proporcional ao número de vértices (para o array de filas) mais o número total de arestas (para todos os elementos nas filas). Complexidade de espaço: O(V + E).
   - b) Pilha de busca `S`: No pior caso (um grafo que é um longo caminho), a pilha pode armazenar até V vértices. Complexidade de espaço: O(V).
   - c) Pilha do tour final `tour`: Armazena o circuito final. Um circuito euleriano tem E+1 vértices. Complexidade de espaço: O(E).

----------------
>> Conclusão (Espaço):
A estrutura de dados que mais consome memória é a cópia das listas de adjacência.
A complexidade de espaço geral é, portanto, dominada por esta estrutura, sendo **O(V + E)**.


## Análise de espaço e tempo do algoritmo de Fleury





