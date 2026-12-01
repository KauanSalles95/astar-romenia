# Guia comentado do código

Este guia acompanha, arquivo por arquivo, o que o código do projeto faz. Os comentários também estão escritos dentro dos arquivos `.py`; aqui a ideia é seguir o raciocínio de cada fase e conferir exemplos do que aparece na tela, sem copiar os programas inteiros.

## Como acompanhar

Abra o terminal na pasta `astar-romenia` e rode as fases em ordem. Todas usam os mesmos dados, guardados em `mapa.py`.

```bash
python fase1_explorar.py
python fase2_caminhos.py
python fase3_fronteira.py
python fase4_expandir.py
python fase5_busca.py
python a_estrela.py
```

Se o comando `python` não for reconhecido no Windows, troque por `py`.

A fórmula que guia o projeto inteiro é `f(n) = g(n) + h(n)`:

- `g(n)`: quilômetros já percorridos de Arad até a cidade `n`;
- `h(n)`: estimativa em linha reta de `n` até Bucareste;
- `f(n)`: estimativa do custo total de uma viagem que passa por `n`.

## `mapa.py`: os dados do problema

Este arquivo só guarda informação. Ele não executa nenhuma busca nem imprime nada.

- `mapa_romenia` é um dicionário. Cada chave é uma cidade e cada valor é uma lista de tuplas `(vizinho, custo em km)`. Como é possível andar nos dois sentidos, cada estrada aparece duas vezes (em Arad e em Zerind, por exemplo).
- `heuristica_bucareste` é um segundo dicionário, com a distância em linha reta de cada cidade até Bucareste. Ele usa os mesmos 20 nomes de cidade do primeiro.

Um exemplo de consulta no console do Python:

```python
print(mapa_romenia['Arad'])
```

```text
[('Zerind', 75), ('Sibiu', 140), ('Timisoara', 118)]
```

Daí `mapa_romenia['Arad'][1]` é `('Sibiu', 140)`, e `mapa_romenia['Arad'][1][1]` é `140`. O nome da capital é escrito `'Bucharest'`, como no livro; qualquer outra grafia causa `KeyError`.

## `fase1_explorar.py`: ler e percorrer os dados

Esta fase não faz busca. Ela só mostra como navegar pelas estruturas.

1. **Importação e contagem.** `from mapa import ...` traz os dois dicionários. `len()` conta as chaves, e o esperado é 20 em cada um.

   ```text
   Quantidade de cidades no mapa: 20
   Quantidade de valores de h(n): 20
   ```

2. **Acesso por chave e por índice.** `mapa_romenia['Arad']` devolve uma lista. O código pega o item de índice 0 (a primeira estrada) e imprime as duas partes da tupla.

   ```text
   Primeira estrada que sai de Arad: ('Zerind', 75)
    posição [0] -> cidade vizinha: Zerind
    posição [1] -> custo em km : 75
   ```

3. **Laços `for`.** O primeiro desempacota cada tupla de Arad em `vizinho` e `custo`. O segundo percorre todas as chaves e conta as estradas de cada cidade com uma f-string alinhada em colunas.

   ```text
   Estradas que saem de Arad:
    Arad -> Zerind = 75 km
    Arad -> Sibiu = 140 km
    Arad -> Timisoara = 118 km
   ```

4. **Os dois dicionários juntos.** Para cada vizinho de Arad, o código lê o custo da estrada e o `h` dele. É a primeira pista de como o A\* decide: Zerind é perto de Arad, mas longe de Bucareste.

   ```text
   h(Arad) = 366 km em linha reta até Bucareste
    Zerind     estrada =  75 km h = 374 km
    Sibiu      estrada = 140 km h = 253 km
    Timisoara  estrada = 118 km h = 329 km
   ```

## `fase2_caminhos.py`: calcular g, h e f

1. **`custo_da_estrada(origem, destino)`.** Percorre as estradas que saem da origem. Se achar o destino, devolve o custo na hora com `return`. Se terminar o laço sem achar, devolve `None`, que significa "não há estrada direta".

2. **`custo_do_caminho(caminho)`.** Soma o custo de cada par de cidades vizinhas na lista. Como um caminho de N cidades tem N-1 estradas, o `range` vai até `len(caminho) - 1`. Se o caminho tiver duas cidades sem estrada entre elas, `custo_da_estrada` devolve `None` e a soma gera `TypeError`.

3. **`mostrar_g_h_f(caminho)`.** Para cada cidade do caminho, calcula `g` com uma fatia (`caminho[:i + 1]`), lê `h` no dicionário e imprime `f = g + h`.

   ```text
   Arad -> Sibiu custa 140 km
   Arad -> Bucharest custa None (não existe estrada direta)
   Caminho por Fagaras: Arad -> Sibiu -> Fagaras -> Bucharest
    custo = 450 km
   Caminho por Pitesti: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
    custo = 418 km
   ```

   Tabela do caminho por Pitesti:

   ```text
    cidade           g(n)  h(n)  f(n)
    Arad                0   366   366
    Sibiu             140   253   393
    Rimnicu Vilcea    220   193   413
    Pitesti           317   100   417
    Bucharest         418     0   418
   ```

   O caminho por Fagaras tem menos cidades, mas custa mais (450 km contra 418 km). Isso mostra que menos passos não significa menor custo.

## `fase3_fronteira.py`: o nó e a fronteira

Um **nó** é a tupla `(f, g, cidade, caminho)`, com o `f` na posição 0 porque é por ele que a lista será ordenada. A **fronteira** é a lista de nós já gerados e ainda não expandidos.

O código faz à mão a primeira rodada do A\*:

1. cria o nó de Arad (`f = 0 + 366`) e o coloca na fronteira;
2. tira esse nó com `pop(0)` e o desempacota em quatro variáveis;
3. gera um filho para cada estrada, calculando `novo_g`, `novo_f` e `novo_caminho = caminho + [vizinho]`;
4. ordena a fronteira com `sort(key=lambda no: no[0])`;
5. tira o primeiro nó, que é o de menor `f`.

```text
Fronteira ordenada pelo f (posição 0 da tupla):
  (393, 140, 'Sibiu', ['Arad', 'Sibiu'])
  (447, 118, 'Timisoara', ['Arad', 'Timisoara'])
  (449, 75, 'Zerind', ['Arad', 'Zerind'])
Próximo nó a expandir: Sibiu com f = 393
```

Usar `caminho + [vizinho]` cria uma lista nova para cada filho. Se fosse `caminho.append(vizinho)`, todos os filhos dividiriam a mesma lista e os caminhos ficariam errados.

## `fase4_expandir.py`: não voltar para onde já esteve

1. **`mostrar_fronteira`.** Só formata a fronteira como `Cidade(f=...)`, para a saída ficar curta.
2. **`expandir(no, explorados)`.** É a geração de filhos da fase anterior, agora numa função. Antes de criar cada filho, testa `vizinho in explorados`; se já foi expandido, `continue` pula para o próximo vizinho. Sem isso, a busca voltaria para Arad ao expandir Sibiu.
3. **`explorados = set()`.** Um conjunto guarda as cidades já expandidas e responde rápido à pergunta "esta cidade já foi expandida?". O `{}` vazio não serve, porque cria um dicionário.
4. **Três rodadas com `for`.** Em cada uma: ordena, retira o de menor `f`, marca como explorado, expande e imprime. O laço para em 3 porque ainda não existe a regra de parada, que vem na Fase 5.

```text
Rodada 1: expandindo Arad (f=366, g=0)
 explorados: ['Arad']
Rodada 2: expandindo Sibiu (f=393, g=140)
 explorados: ['Arad', 'Sibiu']
Rodada 3: expandindo Rimnicu Vilcea (f=413, g=220)
 explorados: ['Arad', 'Rimnicu Vilcea', 'Sibiu']
```

## `fase5_busca.py`: repetir até chegar

`busca_a_estrela(inicio, objetivo)` junta tudo e troca o `for` de três rodadas por um `while fronteira:`. A cada volta:

1. ordena a fronteira por `f` e retira o primeiro nó;
2. se a cidade é o objetivo, devolve o caminho e o custo `g` (o **teste de objetivo é feito ao retirar o nó**, não ao gerá-lo);
3. se a cidade já está em `explorados`, descarta o nó;
4. senão, marca a cidade como explorada e coloca os filhos na fronteira.

Bucareste entra na fronteira primeiro com 450 km (via Fagaras). Como o teste só acontece na retirada, o nó de 418 km, que tem `f` menor, sai antes e a resposta fica correta. Se a fronteira esvaziar sem achar o objetivo, a função devolve `(None, infinito)`.

```text
Caminho: Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest
Custo : 418 km
Passos : 4 estradas
```

## `a_estrela.py`: o programa final

1. **`resumo_fronteira`.** Usa uma expressão geradora dentro do `join` para devolver a fronteira como texto, no formato `Cidade(f)`.
2. **`busca_a_estrela`.** Agora recebe o grafo e a heurística como parâmetros, então serve para qualquer mapa. O parâmetro `mostrar=True` liga o rastro; com `mostrar=False` a busca roda sem imprimir. O `grafo.get(cidade, [])` devolve lista vazia, em vez de erro, se a cidade não existir.
3. **`main`.** Roda Arad até Bucareste, mostra o resultado e compara com o valor do livro (418 km em 4 passos). Depois repete a busca para outras quatro origens.
4. **`if __name__ == '__main__'`.** Faz o `main()` rodar só quando o arquivo é executado diretamente, e não quando é importado por outro arquivo.

Rastro das iterações:

```text
1. Expandindo: Arad | g(n)=0, h(n)=366 -> f(n)=366
2. Expandindo: Sibiu | g(n)=140, h(n)=253 -> f(n)=393
3. Expandindo: Rimnicu Vilcea | g(n)=220, h(n)=193 -> f(n)=413
4. Expandindo: Fagaras | g(n)=239, h(n)=176 -> f(n)=415
5. Expandindo: Pitesti | g(n)=317, h(n)=100 -> f(n)=417
6. Expandindo: Bucharest | g(n)=418, h(n)=0 -> f(n)=418
```

Resultado final:

```text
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

## Para ir além

- A explicação completa do projeto, com o problema, o rastro da busca e o passo a passo do Git, está em [EXPLICACAO.md](EXPLICACAO.md).
- Os requisitos, os casos de uso e os diagramas UML estão na pasta `docs/`, quando incluídos no repositório.
