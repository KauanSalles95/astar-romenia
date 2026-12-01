# Explicação do projeto: Busca A* de Arad a Bucareste

**Disciplina:** IIA-008 Inteligência Artificial I
**Aluno(a):** Seu Nome
**Repositório:** `astar-romenia`
**Referência:** RUSSELL, S.; NORVIG, P. *Inteligência Artificial*. 3. ed. Rio de Janeiro: Elsevier, 2013. Capítulo 3.

Este documento explica o projeto do começo ao fim: o problema, a ideia do algoritmo, o que cada arquivo faz, cada trecho do código, o que aparece na tela e como o trabalho foi guardado no GitHub.

---

## Sumário

1. [O problema](#1-o-problema)
2. [A ideia do A\*](#2-a-ideia-do-a)
3. [Estrutura do repositório](#3-estrutura-do-repositório)
4. [Fase 0: ambiente, Git e GitHub](#4-fase-0-ambiente-git-e-github)
5. [Fase 1: navegar nos dados](#5-fase-1-navegar-nos-dados)
6. [Fase 2: funções, custo de caminho e f = g + h](#6-fase-2-funções-custo-de-caminho-e-f--g--h)
7. [Fase 3: o nó e a fronteira, à mão](#7-fase-3-o-nó-e-a-fronteira-à-mão)
8. [Fase 4: expandir vira função](#8-fase-4-expandir-vira-função)
9. [Fase 5: o laço da busca A\*](#9-fase-5-o-laço-da-busca-a)
10. [Fase 6: o programa completo](#10-fase-6-o-programa-completo)
11. [Rastro completo da busca](#11-rastro-completo-da-busca)
12. [Como rodar e testar](#12-como-rodar-e-testar)
13. [Passo a passo do Git e do GitHub](#13-passo-a-passo-do-git-e-do-github)
14. [Problemas que apareceram e como foram resolvidos](#14-problemas-que-apareceram-e-como-foram-resolvidos)
15. [Glossário](#15-glossário)

---

## 1. O problema

Um turista está em **Arad**, na Romênia, e quer chegar a **Bucareste** (no código, `'Bucharest'`) andando o menor número possível de quilômetros. Ele tem:

- o **mapa rodoviário**, com a distância real de cada estrada (Figura 3.2 do livro);
- a **distância em linha reta** de cada cidade até Bucareste (Figura 3.22).

A distância em linha reta não é o caminho real, porque não dá para atravessar montanhas em linha reta. Mesmo assim, ela é uma boa **estimativa** do quanto falta e **nunca é maior que o caminho real**. Uma estimativa com essa propriedade se chama **heurística admissível**, e é ela que garante que o A\* encontre o caminho ótimo.

**Resultado esperado:** Arad → Sibiu → Rimnicu Vilcea → Pitesti → Bucharest, com **418 km em 4 passos**.
O caminho por Fagaras (Arad → Sibiu → Fagaras → Bucharest) tem menos cidades, mas custa **450 km**.

---

## 2. A ideia do A\*

O A\* avalia cada cidade `n` com a fórmula:

```
f(n) = g(n) + h(n)
```

| Símbolo | Nome | Significado no mapa |
|---|---|---|
| `g(n)` | custo do caminho | km já percorridos de Arad até `n`, somando as estradas reais |
| `h(n)` | heurística | km em linha reta de `n` até Bucareste (o que falta, estimado) |
| `f(n)` | custo estimado total | `g(n) + h(n)`: quanto custaria a viagem inteira passando por `n` |

O algoritmo mantém uma lista de opções ainda não exploradas, a **fronteira**, e a cada rodada escolhe a de **menor f**.

- A busca **gulosa** olha só o `h` e se engana (devolve 450 km).
- A busca de **custo uniforme** olha só o `g` e trabalha demais.
- O **A\*** equilibra as duas coisas.

### O algoritmo em português

```
função BUSCA-A*(início, objetivo):
    fronteira ← [ nó(início) com g = 0 e f = h(início) ]
    explorados ← conjunto vazio
    enquanto a fronteira não estiver vazia:
        nó ← o nó da fronteira com menor f (e tire-o de lá)
        se nó.cidade = objetivo: devolva nó.caminho e nó.g
        se nó.cidade está em explorados: pule para a próxima volta
        coloque nó.cidade em explorados
        para cada estrada (vizinho, custo) que sai de nó.cidade:
            se vizinho não está em explorados:
                g' ← nó.g + custo ; f' ← g' + h(vizinho)
                coloque nó(vizinho, g', f') na fronteira
    devolva falha
```

> **Ponto importante:** o teste de objetivo é feito ao **retirar** o nó da fronteira, e não ao gerá-lo. Bucareste entra na fronteira primeiro com 450 km (via Fagaras). Se a busca parasse ali, daria a resposta errada. Esperando o nó sair, o de 418 km sai antes, porque 418 < 450.

---

## 3. Estrutura do repositório

| Arquivo | Fase | O que contém |
|---|---|---|
| `README.md` | 0 | apresentação do projeto, como rodar e o resultado |
| `.gitignore` | 0 | evita enviar a pasta `__pycache__` ao GitHub |
| `mapa.py` | 1 | os dados: `mapa_romenia` e `heuristica_bucareste` |
| `fase1_explorar.py` | 1 | navegar nos dados (dict, list, tuple, for) |
| `fase2_caminhos.py` | 2 | funções, custo de caminho, valores g, h, f |
| `fase3_fronteira.py` | 3 | o nó de busca e a fronteira, à mão |
| `fase4_expandir.py` | 4 | função `expandir` e conjunto de explorados |
| `fase5_busca.py` | 5 | laço `while`: o A\* completo |
| `a_estrela.py` | 6 | programa final com rastro, conferência e `main()` |
| `desafio1.py` a `desafio6.py` | 1 a 6 | desafios propostos ao fim de cada fase |

Todos os arquivos ficam na mesma pasta, que é o repositório Git. Os dados ficam só em `mapa.py`, e cada fase é um arquivo novo que usa `from mapa import ...`. Assim, se uma fase falhar, a anterior continua funcionando para comparação.

---

## 4. Fase 0: ambiente, Git e GitHub

**Objetivo:** preparar as ferramentas e criar o repositório.

**O que foi feito:**

1. Instalação do **Python 3**, do **Git** e do **Visual Studio Code**.
2. Criação do repositório público `astar-romenia` no GitHub, com README e `.gitignore` do modelo Python.
3. Configuração do Git com o nome e o e-mail:
   ```
   git config --global user.name "Seu Nome Completo"
   git config --global user.email "seu-email@exemplo.com"
   ```
4. Clonagem do repositório e abertura no VS Code:
   ```
   git clone https://github.com/SEU-USUARIO/astar-romenia.git
   cd astar-romenia
   code .
   ```
5. Edição do `README.md` e primeiro commit:
   ```
   git add README.md
   git commit -m "Fase 0: README do projeto"
   git push
   ```

**Conceitos:**

- **Git** guarda o histórico das versões dos arquivos no computador.
- **GitHub** guarda uma cópia desse histórico na nuvem.
- **Commit** é uma "fotografia" dos arquivos com uma mensagem.
- **Push** envia os commits para o GitHub.

---

## 5. Fase 1: navegar nos dados

**Objetivo:** entender como o mapa e a heurística estão guardados em Python, só lendo e imprimindo os dados. Ainda não há busca.

**Commit:** `Fase 1: dados do mapa e exploração`

### 5.1 `mapa.py`: os dados

O mapa é um **grafo**: as cidades são os vértices e as estradas são as arestas, cada uma com um custo em km. Em Python, ele é um **dicionário** (`dict`):

- **chave:** o nome da cidade (texto);
- **valor:** uma **lista** de estradas que saem dela;
- cada estrada é uma **tupla** `(vizinho, custo)`.

```python
mapa_romenia = {
    'Arad': [('Zerind', 75), ('Sibiu', 140), ('Timisoara', 118)],
    'Zerind': [('Arad', 75), ('Oradea', 71)],
    ...
}
```

A estrada Arad–Zerind aparece **duas vezes** (em `'Arad'` e em `'Zerind'`), porque dá para andar nos dois sentidos. O grafo é **não dirigido**.

A heurística é outro dicionário, com chave = cidade e valor = número inteiro:

```python
heuristica_bucareste = {
    'Arad': 366, 'Bucharest': 0, 'Craiova': 160, ...
}
```

Os dois dicionários têm exatamente as mesmas 20 cidades. É isso que permite combiná-los depois. Atenção ao nome `'Bucharest'` (grafia em inglês, como no livro): maiúsculas e grafia importam, senão ocorre `KeyError`.

| Sintaxe | Significado |
|---|---|
| `# texto` | comentário, ignorado pelo Python |
| `{ chave: valor }` | dicionário |
| `[ a, b ]` | lista (ordenada, pode mudar) |
| `('Zerind', 75)` | tupla (ordenada, fixa) |
| `'Arad'` | string (texto) |
| `75` | inteiro, sem aspas |

### 5.2 `fase1_explorar.py`: os 7 passos

| Passo | Código | O que faz |
|---|---|---|
| 1 | `from mapa import mapa_romenia, heuristica_bucareste` | traz os dados de `mapa.py` |
| 2 | `len(mapa_romenia)` | conta as chaves; deve dar 20 nos dois dicionários |
| 3 | `mapa_romenia['Arad']` | lê o valor da chave `'Arad'` (lista de 3 estradas) |
| 4 | `primeira[0]`, `primeira[1]` | acessa a tupla por índice (começa em zero): vizinho e custo |
| 5 | `for vizinho, custo in mapa_romenia['Arad']:` | percorre a lista e **desempacota** cada tupla |
| 6 | `for cidade in mapa_romenia:` | percorre as chaves do dicionário; usa f-string para alinhar em colunas |
| 7 | `heuristica_bucareste[vizinho]` | combina os dois dicionários: custo real e h de cada vizinho de Arad |

**Ideia central do passo 7:** Zerind está mais perto de Arad (75 km) mas mais longe de Bucareste (374 km). Sibiu custa mais para chegar (140 km) mas fica bem mais perto do destino (253 km). A soma decide, e essa soma é o `f(n)` da Fase 2.

**Saída esperada (trecho):**

```
Quantidade de cidades no mapa: 20
Quantidade de valores de h(n): 20

Vizinhos de Arad: [('Zerind', 75), ('Sibiu', 140), ('Timisoara', 118)]
Tipo do valor: <class 'list'>
...
h(Arad) = 366 km em linha reta até Bucareste
 Zerind     estrada =  75 km h = 374 km
 Sibiu      estrada = 140 km h = 253 km
 Timisoara  estrada = 118 km h = 329 km
```

---

## 6. Fase 2: funções, custo de caminho e f = g + h

**Objetivo:** escrever as primeiras funções, calcular o custo de um caminho e ver, com números, por que o caminho de menos cidades (450 km) não é o mais barato (418 km).

**Commit:** `Fase 2: custo de caminho e valores g, h, f`

### 6.1 `custo_da_estrada(origem, destino)`

Procura, na lista de estradas da origem, a tupla cujo vizinho é o destino, e devolve o custo.

```python
def custo_da_estrada(origem, destino):
    for vizinho, custo in mapa_romenia[origem]:
        if vizinho == destino:
            return custo
    return None
```

- `def` define a função; ela só executa quando é **chamada**.
- `return` devolve um valor e sai da função na hora.
- `==` **compara**; `=` **atribui**.
- `None` é o valor do Python para "nada" (usado quando não existe estrada direta).

### 6.2 `custo_do_caminho(caminho)`

Recebe uma lista de cidades e soma o custo das estradas entre cada par consecutivo.

```python
def custo_do_caminho(caminho):
    total = 0
    for i in range(len(caminho) - 1):
        total = total + custo_da_estrada(caminho[i], caminho[i + 1])
    return total
```

- Um caminho com 4 cidades tem 3 estradas, por isso o `range` vai até `len(caminho) - 1`. Sem o `- 1`, ocorre `IndexError` na última volta.
- `total = total + x` é um **acumulador**.

### 6.3 `mostrar_g_h_f(caminho)`

Para cada cidade do caminho, imprime `g`, `h` e `f = g + h`.

- `caminho[:i + 1]` é uma **fatia**: os itens do início até a posição `i`, incluída. Com ela se calcula o `g` de cada prefixo do caminho.

**Saída esperada:**

```
Caminho por Fagaras: Arad -> Sibiu -> Fagaras -> Bucharest
 custo = 450 km
Caminho por Pitesti: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
 custo = 418 km

Valores ao longo do caminho por Fagaras:
 cidade g(n) h(n) f(n)
 Arad 0 366 366
 Sibiu 140 253 393
 Fagaras 239 176 415
 Bucharest 450 0 450

Valores ao longo do caminho por Pitesti:
 Arad 0 366 366
 Sibiu 140 253 393
 Rimnicu Vilcea 220 193 413
 Pitesti 317 100 417
 Bucharest 418 0 418
```

**Conclusão:** no caminho por Pitesti o `f` nunca passa de 418. No caminho por Fagaras, chega a 450. Como o A\* sempre expande o nó de menor `f`, ele prefere Pitesti antes de aceitar o 450.

---

## 7. Fase 3: o nó e a fronteira, à mão

**Objetivo:** montar o nó de busca e a fronteira e fazer à mão a primeira expansão do A\*: tirar Arad, gerar os três filhos, ordenar por `f` e descobrir que o próximo é Sibiu.

**Commit:** `Fase 3: nó de busca e fronteira`

### 7.1 O nó

A busca não guarda só a cidade. Ela guarda um **nó**, uma tupla de 4 posições:

```
(f, g, cidade, caminho)
```

Exemplo: `(393, 140, 'Sibiu', ['Arad', 'Sibiu'])`.

O `f` fica na **posição 0 de propósito**, porque é por ele que a fronteira será ordenada. O `caminho` é a lista de cidades desde a origem; ao chegar em Bucareste, ele já é a resposta.

### 7.2 A fronteira

É a lista de nós **já gerados mas ainda não expandidos**. No começo tem só o nó de Arad: `f = 0 + 366 = 366`.

### 7.3 Os passos

| Passo | Código | O que faz |
|---|---|---|
| 2 | `no_inicial = (g + h, g, inicio, [inicio])` | cria o nó inicial |
| 3 | `no = fronteira.pop(0)` | **remove e devolve** o primeiro item da lista |
| 3 | `f_atual, g_atual, cidade_atual, caminho = no` | desempacota o nó em 4 variáveis (a ordem deve ser a da tupla) |
| 4 | `for vizinho, custo_estrada in mapa_romenia[cidade_atual]:` | percorre as estradas de Arad |
| 4 | `novo_g = g_atual + custo_estrada` | km andados até o vizinho |
| 4 | `novo_f = novo_g + heuristica_bucareste[vizinho]` | `f = g + h` |
| 4 | `novo_caminho = caminho + [vizinho]` | cria uma lista **nova** com o vizinho no fim |
| 4 | `fronteira.append((novo_f, novo_g, vizinho, novo_caminho))` | coloca o filho no fim da fronteira |
| 5 | `fronteira.sort(key=lambda no: no[0])` | ordena pelo `f` |
| 6 | `fronteira.pop(0)` | tira o de menor `f` |

> **Cuidado:** não troque `caminho + [vizinho]` por `caminho.append(vizinho)`. O `append` altera a própria lista do pai, e todos os filhos passariam a dividir a **mesma** lista, deixando os caminhos errados.

**`lambda no: no[0]`** é uma função anônima de uma linha: recebe um nó e devolve a posição 0 dele, o `f`. É o mesmo que `def pega_f(no): return no[0]`.

**Saída esperada (final):**

```
Fronteira depois de expandir Arad (ordem de inserção):
  (449, 75, 'Zerind', ['Arad', 'Zerind'])
  (393, 140, 'Sibiu', ['Arad', 'Sibiu'])
  (447, 118, 'Timisoara', ['Arad', 'Timisoara'])

Fronteira ordenada pelo f (posição 0 da tupla):
  (393, 140, 'Sibiu', ['Arad', 'Sibiu'])
  (447, 118, 'Timisoara', ['Arad', 'Timisoara'])
  (449, 75, 'Zerind', ['Arad', 'Zerind'])

Próximo nó a expandir: Sibiu com f = 393
```

---

## 8. Fase 4: expandir vira função

**Objetivo:** transformar a expansão em função, introduzir o conjunto de **explorados** (para não voltar a cidades já expandidas) e repetir três rodadas da busca com um `for`.

**Commit:** `Fase 4: função expandir e conjunto de explorados`

### 8.1 `mostrar_fronteira(fronteira)`

Imprime a fronteira numa linha no formato `Cidade(f=...)`. Separar o "mostrar" do "calcular" deixa o código mais limpo.

### 8.2 `expandir(no, explorados)`

É o passo 4 da Fase 3 transformado em função. Devolve a lista de filhos, **pulando cidades já exploradas**.

```python
def expandir(no, explorados):
    f_atual, g_atual, cidade_atual, caminho = no
    filhos = []
    for vizinho, custo_estrada in mapa_romenia[cidade_atual]:
        if vizinho in explorados:
            continue
        novo_g = g_atual + custo_estrada
        novo_f = novo_g + heuristica_bucareste[vizinho]
        filhos.append((novo_f, novo_g, vizinho, caminho + [vizinho]))
    return filhos
```

- `in` testa se um item está na coleção.
- `continue` pula o resto do bloco e vai para o próximo vizinho. Sem ele, ao expandir Sibiu geraríamos Arad de novo, e a busca andaria em círculos.

### 8.3 O conjunto `explorados`

`explorados = set()` é um **conjunto**: uma coleção sem repetição e sem ordem, feita para responder rápido "este item está aqui?". Atenção: `{}` cria um **dicionário** vazio, não um conjunto. Por isso se usa `set()`.

### 8.4 As três rodadas

```python
for rodada in [1, 2, 3]:
    fronteira.sort(key=lambda no: no[0])
    no = fronteira.pop(0)
    cidade = no[2]
    explorados.add(cidade)
    fronteira = fronteira + expandir(no, explorados)
```

Em cada rodada: ordena, retira o melhor, marca como explorado, expande e mostra. Paramos em 3 porque ainda não sabemos **quando parar**, e a Fase 5 resolve isso.

**Saída esperada:** a rodada 1 expande Arad (f=366), a 2 expande Sibiu (f=393) e a 3 expande Rimnicu Vilcea (f=413). São as letras (a) a (d) da Figura 3.24 do livro.

---

## 9. Fase 5: o laço da busca A\*

**Objetivo:** juntar tudo numa função `busca_a_estrela(inicio, objetivo)` com um `while` que repete até achar o objetivo. É o algoritmo A\* completo.

**Commit:** `Fase 5: busca A* com laço while`

```python
def busca_a_estrela(inicio, objetivo):
    fronteira = [(heuristica_bucareste[inicio], 0, inicio, [inicio])]
    explorados = set()

    while fronteira:
        fronteira.sort(key=lambda no: no[0])
        f_atual, g_atual, cidade_atual, caminho = fronteira.pop(0)

        if cidade_atual == objetivo:
            return caminho, g_atual

        if cidade_atual in explorados:
            continue
        explorados.add(cidade_atual)

        for vizinho, custo_estrada in mapa_romenia[cidade_atual]:
            if vizinho not in explorados:
                novo_g = g_atual + custo_estrada
                novo_f = novo_g + heuristica_bucareste[vizinho]
                fronteira.append((novo_f, novo_g, vizinho, caminho + [vizinho]))

    return None, float('inf')
```

**Passo a passo do código:**

1. Cria a fronteira com o nó inicial e o conjunto de explorados vazio.
2. `while fronteira:` repete enquanto a fronteira não estiver vazia (lista vazia vale como falso).
3. Ordena por `f` e retira o primeiro.
4. **Teste de objetivo:** se a cidade retirada é o objetivo, devolve o caminho e o custo `g`.
5. Se a cidade já foi explorada, descarta o nó (`continue`).
6. Marca como explorada e gera os filhos.
7. Se a fronteira esvaziar, não há caminho: devolve `None` e infinito.

| Sintaxe | Significado |
|---|---|
| `while condicao:` | repete o bloco enquanto a condição for verdadeira |
| `return caminho, g_atual` | devolve dois valores (na verdade, uma tupla) |
| `float('inf')` | infinito: maior que qualquer número |

**Saída esperada:**

```
Caminho: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo : 418 km
Passos : 4 estradas
```

**Erros comuns:** resultado 450 km (teste de objetivo feito ao gerar o filho, ou fronteira ordenada só por `h`) e programa que não termina (faltou o `return` dentro do `while` ou o `explorados.add`).

---

## 10. Fase 6: o programa completo

**Objetivo:** deixar o programa no formato final: busca que recebe o grafo e a heurística como parâmetros, rastro de cada iteração igual à Figura 3.24 do livro, conferência automática do resultado e a estrutura `main()`.

**Commit:** `Fase 6: programa A* completo`

### 10.1 O que mudou em relação à Fase 5

| Melhoria | Como |
|---|---|
| Serve para qualquer mapa | `busca_a_estrela(inicio, objetivo, grafo, heuristica, mostrar=True)` recebe os dados como parâmetros |
| Rastro opcional | o parâmetro `mostrar=True` tem **valor padrão**; com `mostrar=False` nada é impresso |
| Rastro de cada iteração | imprime o nó expandido (g, h, f) e a fronteira depois de cada expansão |
| Vizinho de cidade inexistente | `grafo.get(cidade, [])` devolve lista vazia em vez de dar erro |

### 10.2 `resumo_fronteira(fronteira)`

```python
def resumo_fronteira(fronteira):
    return ', '.join(f'{cidade}({f})' for f, g, cidade, caminho in fronteira)
```

O argumento do `join` é uma **expressão geradora**: um `for` escrito dentro dos parênteses, que produz um texto para cada nó. É a forma compacta do laço da Fase 4, mas **devolvendo** o texto em vez de imprimir.

### 10.3 `main()`

1. Chama a busca de Arad para Bucharest, com rastro.
2. Imprime o caminho, o custo e o número de passos.
3. Faz a **conferência automática** (teste de regressão): o livro diz 418 km em 4 passos. Se o resultado for outro, o programa avisa.
4. Roda a busca a partir de outras origens (Timisoara, Oradea, Craiova, Iasi), sem rastro.

### 10.4 `if __name__ == '__main__':`

Ao rodar `python a_estrela.py`, o Python dá à variável especial `__name__` o valor `'__main__'`, e `main()` é chamado. Se outro arquivo fizer `from a_estrela import busca_a_estrela`, o `main()` **não** roda, e a função pode ser reutilizada sem imprimir nada.

**Saída esperada:**

```
--- Busca A* de Arad para Bucharest ---
1. Expandindo: Arad | g(n)=0, h(n)=366 -> f(n)=366
  fronteira: Sibiu(393), Timisoara(447), Zerind(449)
2. Expandindo: Sibiu | g(n)=140, h(n)=253 -> f(n)=393
  fronteira: Rimnicu Vilcea(413), Fagaras(415), Timisoara(447), Zerind(449), Oradea(671)
...
6. Expandindo: Bucharest | g(n)=418, h(n)=0 -> f(n)=418

--- Resultado ---
Caminho encontrado: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo real total: 418 km em 4 passos
Conferido: igual ao livro (418 km, 4 passos).

--- Outras origens (sem rastro) ---
Timisoara   536 km  Timisoara -> Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Oradea      429 km  Oradea -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Craiova     239 km  Craiova -> Pitesti -> Bucharest
Iasi        319 km  Iasi -> Vaslui -> Urziceni -> Bucharest
```

---

## 11. Rastro completo da busca

A fronteira mostrada é a que fica **depois** de expandir o nó da linha, já ordenada por `f`.

| # | Expande | g | h | f | Fronteira depois (ordenada por f) |
|---|---|---|---|---|---|
| 1 | Arad | 0 | 366 | 366 | Sibiu(393), Timisoara(447), Zerind(449) |
| 2 | Sibiu | 140 | 253 | 393 | Rimnicu Vilcea(413), Fagaras(415), Timisoara(447), Zerind(449), Oradea(671) |
| 3 | Rimnicu Vilcea | 220 | 193 | 413 | Fagaras(415), Pitesti(417), Timisoara(447), Zerind(449), Craiova(526), Oradea(671) |
| 4 | Fagaras | 239 | 176 | 415 | Pitesti(417), Timisoara(447), Zerind(449), Bucharest(450), Craiova(526), Oradea(671) |
| 5 | Pitesti | 317 | 100 | 417 | Bucharest(418), Timisoara(447), Zerind(449), Bucharest(450), Craiova(526), Craiova(615), Oradea(671) |
| 6 | Bucharest | 418 | 0 | 418 | (objetivo: fim da busca) |

**Como ler:** na iteração 4, Bucareste entra na fronteira com `f = 450` (via Fagaras), mas **não é retirada**. Na iteração 5 sai Pitesti (417) e coloca Bucareste de novo, agora com `f = 418`. Na iteração 6 o menor `f` da fronteira é o Bucareste de 418, que sai e encerra a busca.

### Árvore de busca

A ordem em que cada nó saiu da fronteira está entre colchetes.

```mermaid
flowchart TD
    A["[1] Arad f=366"] --> S["[2] Sibiu f=393"]
    A --> Ti["Timisoara f=447"]
    A --> Z["Zerind f=449"]
    S --> Ar["Arad f=646"]
    S --> O["Oradea f=671"]
    S --> Fa["[4] Fagaras f=415"]
    S --> RV["[3] Rimnicu Vilcea f=413"]
    Fa --> B1["Bucharest f=450"]
    RV --> Cr["Craiova f=526"]
    RV --> Pi["[5] Pitesti f=417"]
    Pi --> B2["[6] Bucharest f=418"]
    Pi --> Cr2["Craiova f=615"]
    style B2 fill:#c8e6c9,stroke:#2e7d32
    style Pi fill:#c8e6c9,stroke:#2e7d32
    style RV fill:#c8e6c9,stroke:#2e7d32
    style S fill:#c8e6c9,stroke:#2e7d32
    style A fill:#c8e6c9,stroke:#2e7d32
```

### Diagrama de atividade do A\*

```mermaid
flowchart TD
    A((Início)) --> B["fronteira = [nó inicial]<br/>explorados = set()"]
    B --> C{"fronteira vazia?"}
    C -- sim --> X["return None, inf"]
    C -- não --> D["ordenar fronteira por f"]
    D --> E["retirar nó de menor f"]
    E --> G{"cidade == objetivo?"}
    G -- sim --> R["return caminho, g"]
    G -- não --> H{"cidade em explorados?"}
    H -- sim --> C
    H -- não --> I["explorados.add(cidade)"]
    I --> J["gerar filhos dos vizinhos não explorados"]
    J --> C
```

---

## 12. Como rodar e testar

Requer apenas **Python 3** (sem bibliotecas externas). No terminal, dentro da pasta do projeto:

```
python a_estrela.py
```

Se aparecer `'python' não é reconhecido`, use `py a_estrela.py`.

Para rodar cada fase separadamente:

```
python fase1_explorar.py
python fase2_caminhos.py
python fase3_fronteira.py
python fase4_expandir.py
python fase5_busca.py
```

O programa está correto quando imprime:

```
Conferido: igual ao livro (418 km, 4 passos).
```

---

## 13. Passo a passo do Git e do GitHub

**Ciclo de cada fase:** editar o arquivo → salvar (`Ctrl + S`) → rodar e conferir → commit → push.

```
git status
git add nome_do_arquivo.py
git commit -m "Fase N: o que foi feito"
git push
git log --oneline
```

| Comando | Para que serve |
|---|---|
| `git status` | mostra o que mudou desde o último commit |
| `git add arquivo` | coloca o arquivo na área de preparação |
| `git commit -m "mensagem"` | grava a "fotografia" no histórico local |
| `git push` | envia os commits para o GitHub |
| `git pull` | traz do GitHub o que o computador ainda não tem |
| `git log --oneline` | lista os commits, um por linha |
| `git tag v1.0` | marca a versão entregue |

**Estados de um arquivo no Git:**

```mermaid
stateDiagram-v2
    [*] --> Modificado : criar / editar arquivo
    Modificado --> Preparado : git add
    Preparado --> Commitado : git commit
    Commitado --> Publicado : git push
    Publicado --> Modificado : editar de novo
```

**Histórico de commits do projeto (um por fase):**

```
Fase 6: programa A* completo
Fase 5: busca A* com laço while
Fase 4: função expandir e conjunto de explorados
Fase 3: nó de busca e fronteira
Fase 2: custo de caminho e valores g, h, f
Fase 1: dados do mapa e exploração
Fase 0: README do projeto
```

**Marcar a versão final:**

```
git tag v1.0
git push origin v1.0
```

---

## 14. Problemas que apareceram e como foram resolvidos

| Mensagem ou sintoma | Causa | Solução |
|---|---|---|
| `fatal: not a git repository` | o terminal estava em outra pasta (a de instalação do VS Code) | `cd C:\Users\ksall\astar-romenia` ou abrir a pasta pelo VS Code |
| `Nothing specified, nothing added` | `git add` sem o nome do arquivo | `git add arquivo.py` ou `git add .` |
| `! [rejected] main -> main (fetch first)` | o GitHub tinha commits que o computador não tinha | `git pull` e depois `git push` |
| `have diverged` | históricos locais e remotos diferentes | alinhar com `git reset --hard origin/main` (depois de guardar cópias) ou integrar com `git pull --no-rebase` |
| `CONFLICT (modify/delete): README.md` | o arquivo foi apagado de um lado e modificado do outro | `git add README.md` para manter o arquivo e concluir o merge com `git commit` |
| arquivos `deleted` no `git status` durante o merge | arquivos que vieram do GitHub e sumiram da pasta | `git restore nome_do_arquivo` antes do commit |
| erro de parêntese ao rodar `git reset` | um `)` a mais digitado no fim do comando | digitar o comando sem o parêntese |

**Lição aprendida:** antes de qualquer comando que descarta mudanças (`reset --hard`), guardar uma cópia (`git branch backup`) e olhar `git status` e `git log --oneline`. E nunca usar `git push --force` sem entender o que será apagado.

---

## 15. Glossário

| Termo | Significado |
|---|---|
| **Grafo** | conjunto de vértices (cidades) ligados por arestas (estradas) |
| **Heurística** | estimativa do custo que falta até o objetivo |
| **Heurística admissível** | nunca superestima o custo real; garante a otimalidade do A\* |
| **g(n)** | custo real do caminho da origem até `n` |
| **h(n)** | custo estimado de `n` até o objetivo |
| **f(n)** | `g(n) + h(n)` |
| **Nó** | tupla `(f, g, cidade, caminho)` que a busca guarda |
| **Fronteira** | lista de nós gerados e ainda não expandidos |
| **Explorados** | conjunto de cidades já expandidas |
| **Expandir** | gerar um nó filho para cada estrada que sai da cidade |
| **Teste de objetivo** | verificar se a cidade retirada da fronteira é o destino |
| **Dicionário (`dict`)** | coleção de pares chave: valor |
| **Lista (`list`)** | coleção ordenada e modificável |
| **Tupla (`tuple`)** | coleção ordenada e fixa |
| **Conjunto (`set`)** | coleção sem repetição e sem ordem |
| **Commit** | fotografia dos arquivos com uma mensagem |
| **Push / Pull** | enviar para / trazer do GitHub |
| **Tag** | nome fixo para um commit importante (`v1.0`) |
