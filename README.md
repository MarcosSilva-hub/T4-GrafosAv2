# T4 - TSP Heurísticas de Inserção

Implementação das heurísticas **Nearest Insertion** e **Smallest Insertion** para o Problema do Caixeiro Viajante (TSP) em Java usando estrutura de dados de **Lista Ligada Circular**.

## 📋 Descrição do Projeto

O Problema do Caixeiro Viajante (TSP - Traveling Salesman Problem) é um problema clássico da Computação que busca encontrar a rota mais curta que visite todos os pontos exatamente uma vez e retorne ao ponto de partida.

Este projeto implementa duas heurísticas de construção de tour:
- **Nearest Insertion**: Insere cada novo ponto junto ao seu vizinho mais próximo no tour atual
- **Smallest Insertion**: Insere cada novo ponto na posição que causa o menor aumento no comprimento total do tour

## 🏗️ Estrutura do Projeto

```
T4-GrafosAv2/
├── src/                    # Código fonte Java
│   ├── Main.java          # Programa principal
│   ├── TSPVisualizer.java # Visualizador gráfico
│   ├── Tour.java          # Implementação da lista ligada circular
│   ├── Point.java         # Classe de ponto 2D
│   ├── In.java            # Leitura de arquivos
│   ├── StdOut.java        # Saída padrão
│   ├── StdDraw.java       # Biblioteca gráfica
│   └── StdIn.java         # Entrada padrão
├── dados/                 # Arquivos de dados
│   ├── tsp10.txt
│   ├── tsp10-nearest.txt
│   ├── tsp10-optimal.txt
│   ├── tsp10-smallest.txt
│   └── usa13509.txt
├── README.md              # Este arquivo
├── comandos.md            # Comandos de execução
├── T4.md                  # Descrição da atividade
└── requirements.txt       # Dependências do projeto
```

## 🔧 Pré-requisitos

- **Java JDK 8+** instalado e configurado no PATH
- **Windows, Linux ou macOS**

## 🚀 Como Usar

### 1. Compilação

```bash
cd src
javac *.java
```

### 2. Execução do Programa Principal

```bash
cd src
java Main ../dados/tsp10.txt
```

**Saída esperada:**
```
Instancia TSP carregada:
- dimensoes: 1000 x 600
- numero de pontos: 10

Nearest insertion: tamanho = 10, comprimento = 1510.0837
Smallest insertion: tamanho = 10, comprimento = 1503.3962
```

### 3. Execução com Visualizador Gráfico

```bash
cd src
java Main ../dados/tsp10.txt
```

Uma janela gráfica abrirá mostrando:
- **Pontos pretos**: Os pontos da instância
- **Linhas vermelhas**: Tour da heurística Nearest Insertion
- **Linhas azuis**: Tour da heurística Smallest Insertion

**Controles na janela:**
- **N**: Alternar visualização do tour Nearest
- **S**: Alternar visualização do tour Smallest
- **Q**: Sair

## 📊 Arquivos de Dados

| Arquivo | Pontos | Dimensão | Descrição |
|---------|--------|----------|-----------|
| `tsp10.txt` | 10 | 1000×600 | Instância pequena para teste |
| `tsp10-nearest.txt` | 10 | 1000×600 | Otimizado para nearest insertion |
| `tsp10-optimal.txt` | 10 | 1000×600 | Tour ótimo conhecido |
| `tsp10-smallest.txt` | 10 | 1000×600 | Otimizado para smallest insertion |
| `usa13509.txt` | 13.509 | Grande | Cidades dos EUA (teste de performance) |

## 📚 Descrição das Heurísticas

### Nearest Insertion
Insere cada novo ponto próximo ao ponto já no tour que está mais perto dele. Algoritmo guloso que prioriza proximidade.

**Complexidade**: O(n²)

### Smallest Insertion
Insere cada novo ponto na posição que causa o menor aumento no comprimento total do tour. Tenta minimizar o impacto de cada inserção.

**Complexidade**: O(n³)

## 🔍 Exemplo de Resultados

Para arquivo `usa13509.txt`:
- **Nearest Insertion**: comprimento ≈ 77.450
- **Smallest Insertion**: comprimento ≈ 45.075

(A heurística Smallest geralmente encontra melhores soluções que Nearest)

## 📄 Estrutura de Classes

- **`Tour`**: Lista ligada circular que armazena pontos e implementa as heurísticas
- **`Point`**: Representa um ponto 2D com métodos de distância
- **`Main`**: Programa principal que carrega dados e executa as heurísticas
- **`TSPVisualizer`**: Classe que renderiza os tours na interface gráfica
- **`In`/`StdOut`**: Utilitários de entrada/saída
- **`StdDraw`**: Biblioteca gráfica baseada em Swing

## 💡 Dicas de Uso

- Para arquivos pequenos (< 1000 pontos), a visualização é instantânea
- Para arquivos grandes, a compilação e execução podem levar alguns segundos
- Os arquivos `.class` gerados na compilação podem ser removidos com `rm *.class`
- Use `Main` para resultados numéricos ou `TSPVisualizer` para visualização gráfica

## ✅ Testes

Execute os seguintes testes para verificar se tudo está funcionando:

```bash
# Teste com arquivo pequeno
cd src && javac *.java && java Main ../dados/tsp10.txt

# Teste com visualizador
cd src && java Main ../dados/tsp10-optimal.txt

# Teste com arquivo grande (pode levar tempo)
cd src && java Main ../dados/usa13509.txt
```

## 📝 Comandos Rápidos

Ver [comandos.md](comandos.md) para uma lista completa de comandos úteis.

## 👨‍💻 Autores

Nathan Linhares Dias Malheiros | Ana Julia | Marcos Vinícius dos Santos e Silva - Unifor

## Link do Vídeo de Apresentação

https://youtu.be/Y1BmKlsNuOw
