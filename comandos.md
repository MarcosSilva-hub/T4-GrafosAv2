# 🔧 Comandos para Executar o Projeto TSP

Referência completa de comandos necessários para compilar e executar o projeto de Heurísticas de Inserção para TSP.

## 📋 Pré-requisitos

- **Java JDK 8 ou superior** instalado
- **Terminal/Prompt de Comando** com acesso ao `javac` e `java`
- Arquivos de dados na pasta `dados/`
- **Windows, Linux ou macOS**

## 🏗️ Estrutura do Projeto

```
T4-GrafosAv2/
├── src/              # Código fonte Java
│   ├── *.java       # Arquivos de classe
│   └── *.class      # Arquivos compilados (gerados)
├── dados/           # Arquivos de instâncias TSP
├── bin/             # Saída de compilação (opcional)
├── comandos.md      # Este arquivo
├── README.md        # Descrição do projeto
├── T4.md            # Descrição da atividade
└── requirements.txt # Dependências
```

## 🔨 Compilação

### Compilar todos os arquivos Java

```bash
cd src
javac *.java
```

**O que acontece:**
- Compila todos os `.java` na pasta `src/`
- Gera arquivos `.class` correspondentes
- Se houver erros, serão exibidos

### Compilar com mensagens detalhadas

```bash
cd src
javac -verbose *.java
```

### Compilar com avisos

```bash
cd src
javac -Xlint *.java
```

## ▶️ Execução dos Programas

### 1. Programa Principal (Main.java)

Executa ambas as heurísticas e exibe resultados numéricos. Também abre o visualizador gráfico.

**Comando básico:**
```bash
cd src
java Main ../dados/tsp10.txt
```

**Exemplos com diferentes instâncias:**

```bash
# Pequena (10 pontos)
java Main ../dados/tsp10.txt

# Pequena otimizada para nearest
java Main ../dados/tsp10-nearest.txt

# Pequena otimizada para smallest
java Main ../dados/tsp10-smallest.txt

# Solução ótima para referência
java Main ../dados/tsp10-optimal.txt

# Grande (13.509 cidades dos EUA)
java Main ../dados/usa13509.txt
```

**Saída esperada (exemplo):**
```
Instancia TSP carregada:
- dimensoes: 1000 x 600
- numero de pontos: 10

Nearest insertion: tamanho = 10, comprimento = 1510.0837
Smallest insertion: tamanho = 10, comprimento = 1503.3962
```

### 2. Visualizador TSP (TSPVisualizer.java)

Abre uma janela gráfica mostrando os pontos e os tours calculados.

```bash
cd src
java TSPVisualizer ../dados/tsp10.txt
```

**Controles da janela:**
- **N**: Ativa/desativa visualização da rota Nearest (vermelho)
- **S**: Ativa/desativa visualização da rota Smallest (azul)
- **M**: Alterna modo de correção de mouse
- **Q**: Fecha o programa

**Cores no visualizador:**
- 🔴 **Vermelho**: Rota Nearest Insertion
- 🔵 **Azul**: Rota Smallest Insertion
- ⚫ **Preto**: Pontos da instância

## ⚡ Comandos Combinados

### Compilar e executar em um comando

```bash
cd src && javac *.java && java Main ../dados/tsp10.txt
```

### Compilar e executar visualizador

```bash
cd src && javac *.java && java TSPVisualizer ../dados/tsp10.txt
```

### Compilar, executar Main e depois Visualizador

```bash
cd src && javac *.java && java Main ../dados/tsp10.txt
```

## 🧹 Limpeza

### Remover arquivos compilados (.class)

**Windows:**
```bash
cd src
del *.class
```

**Linux/macOS:**
```bash
cd src
rm *.class
```

### Remover arquivos compilados e recompilar

**Windows:**
```bash
cd src && del *.class && javac *.java
```

**Linux/macOS:**
```bash
cd src && rm *.class && javac *.java
```

## 📊 Testes Recomendados

Execute nesta ordem para testar o projeto:

### 1. Teste Básico
```bash
cd src && javac *.java && java Main ../dados/tsp10.txt
```

### 2. Teste com Otimizados
```bash
java Main ../dados/tsp10-nearest.txt
java Main ../dados/tsp10-smallest.txt
```

### 3. Teste com Solução Ótima
```bash
java Main ../dados/tsp10-optimal.txt
```

### 4. Teste com Arquivo Grande
```bash
java Main ../dados/usa13509.txt
```

**Tempo esperado para usa13509.txt:**
- Compilação: ~1-2 segundos
- Execução: ~10-30 segundos (depende do computador)

## 🐛 Troubleshooting

### Erro: "javac: command not found"
**Solução:** Java não está no PATH. Instale o JDK e adicione ao PATH do sistema.

### Erro: "File not found: ../dados/tsp10.txt"
**Solução:** Execute os comandos do diretório `src/` conforme demonstrado.

### Programa não abre a janela gráfica
**Solução:** A janela pode estar aberta. Procure na barra de tarefas por "T4 TSP Visualizer" ou pressione Alt+Tab.

### Programa muito lento em usa13509.txt
**Solução:** Isso é esperado. A heurística Smallest tem complexidade O(n³). Use tsp10.txt para testes rápidos.

## 📝 Variáveis de Ambiente (Opcional)

Se quiser executar de qualquer pasta:

**Windows:**
```bash
set CLASSPATH=%CLASSPATH%;C:\Users\seu_usuario\....\T4-GrafosAv2\src
```

**Linux/macOS:**
```bash
export CLASSPATH=$CLASSPATH:/caminho/para/T4-GrafosAv2/src
```

## 🎯 Resumo Rápido

| Tarefa | Comando |
|--------|---------|
| Compilar | `cd src && javac *.java` |
| Executar Main | `cd src && java Main ../dados/tsp10.txt` |
| Visualizar | `cd src && java TSPVisualizer ../dados/tsp10.txt` |
| Limpar (.class) | `cd src && rm *.class` (Linux/Mac) ou `del *.class` (Windows) |
| Teste rápido | `cd src && javac *.java && java Main ../dados/tsp10.txt` |
| Teste completo | `cd src && javac *.java && java Main ../dados/usa13509.txt` |

## 📌 Notas Importantes

- ✅ Sempre execute comandos do diretório `src/`
- ✅ Os arquivos `.class` são gerados automaticamente na compilação
- ✅ Arquivos grandes podem levar tempo para processar
- ✅ A janela gráfica pode estar minimizada - procure na barra de tarefas
- ✅ Use Ctrl+C para interromper um programa em execução

---

Para mais informações, consulte [README.md](README.md)</content>
<parameter name="filePath">C:\Users\natha\OneDrive\Documentos\Unifor Note\8º Semestre\Grafos\AV2\Atividade 4\T4-GrafosAv2\comandos.md