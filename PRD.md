# 📚 Guia Completo: Simulador de Redes de Computadores

> **Desenvolvido para:** Estudantes de Engenharia da Computação  
> **Nível:** Intermediário em C++ (pré-requisito: compreender classes, ponteiros e herança)  
> **Objetivo:** Entender um simulador de redes real, desenvolvido com OOP em C++

---

## 1️⃣ Visão Geral

### O que é este projeto?

Você já pensou em como as redes de computadores funcionam? Quando você clica em um link, o pacote passa por vários nós (computadores/roteadores) até chegar ao destino. 

Este projeto é um **simulador de redes de computadores** que roda **inteiramente no terminal**. É como um "simulador de voo" para redes! Você pode:

✅ **Criar uma topologia de rede** → Adicionar nós (hosts, roteadores, switches) e conectá-los com enlaces
✅ **Injetar pacotes** → Simular a transmissão de dados entre nós
✅ **Observar roteamento automático** → Ver como os pacotes encontram o melhor caminho
✅ **Simular falhas** → Derrubar um enlace e ver como a rede se adapta
✅ **Coletar métricas** → Saber quantos pacotes foram entregues, perdidos, etc.

### Qual é o objetivo final?

**Didático:** Aplicar conceitos de **Orientação a Objetos** (herança, polimorfismo, encapsulamento) em um problema real e prático.

**Técnico:** Entender como funcionam:
- Topologias de rede (grafo com nós e enlaces)
- Algoritmos de roteamento (Dijkstra)
- Simuladores discretos por eventos
- Coleta de métricas e relatórios

**Estrutural:** Tudo sem dependências externas — apenas a **STL do C++17** (biblioteca padrão).

---

## 2️⃣ Estrutura do Projeto

### Organização de Pastas

```
📁 2026-1-pds2-ta2-g1/
├── 📄 README.md                    ← Instruções de compilação/execução
├── 📄 Makefile                     ← Automatização de build e testes
├── 📄 Doxyfile                     ← Configuração para gerar documentação automática
├── 📁 include/                     ← Headers (.hpp) — interfaces das classes
│   ├── Simulador.hpp               ← Orquestrador principal
│   ├── TopologiaDeRede.hpp         ← Armazena nós e enlaces
│   ├── No.hpp                      ← Base para Host, Roteador, Switch
│   ├── Enlace.hpp                  ← Conexão entre dois nós
│   ├── EscalonadorDeEventos.hpp    ← Gerencia tempo e fila de eventos
│   ├── ProtocoloDeRoteamento.hpp   ← Interface e implementação (Dijkstra)
│   └── ColetorDeMetricas.hpp       ← Coleta e reporta estatísticas
├── 📁 src/                         ← Implementações (.cpp)
│   ├── main.cpp                    ← Ponto de entrada (cria e executa Simulador)
│   ├── Simulador.cpp               ← REPL e controle de fluxo
│   ├── TopologiaDeRede.cpp         ← Gerenciamento de grafo
│   ├── No.cpp                      ← Implementação de Host, Roteador, Switch
│   ├── Enlace.cpp                  ← Transmissão e contadores
│   ├── EscalonadorDeEventos.cpp    ← Fila de prioridade com eventos
│   ├── ProtocoloDeRoteamento.cpp   ← Algoritmo de Dijkstra
│   ├── ColetorDeMetricas.cpp       ← Estatísticas e CSV
│   └── testes.cpp                  ← Testes adicionais (não usado no build padrão)
├── 📁 tests/                       ← Framework de testes
│   ├── doctest.h                   ← Header do framework doctest (incluído)
│   └── testes.cpp                  ← Suite de testes unitários (60 testes)
├── 📁 design/                      ← Documentação de design
│   ├── user_stories_v2.md          ← Requisitos (4 user stories principais)
│   ├── crc_01_Simulador.txt        ← Cartão de Responsabilidade (CRC) — Simulador
│   ├── crc_02_TopologiaDeRede.txt  ← CRC — TopologiaDeRede
│   ├── crc_03_No.txt               ← CRC — No
│   ├── crc_04_Enlace.txt           ← CRC — Enlace
│   ├── crc_05_EscalonadorDeEventos.txt ← CRC — EscalonadorDeEventos
│   ├── crc_06_ProtocoloDeRoteamento.txt ← CRC — ProtocoloDeRoteamento
│   ├── crc_07_ColetorDeMetricas.txt    ← CRC — ColetorDeMetricas
│   └── notas-C7.md                 ← Feedback de revisão do professor
├── 📁 notas/                       ← Anotações gerais do projeto
│   ├── notas.md                    ← Notas iniciais de planejamento
│   ├── notas-C6.md                 ← Feedback C6
│   └── notas C7-8.md               ← Feedback C7/C8
├── 📁 build/                       ← Artefatos de compilação (gerado)
│   └── ...                         ← Arquivos .o, .gcda, relatórios de cobertura
└── 2025019437.txt, 2025019461.txt, ...  ← Identificação de alunos
```

### Propósito de Cada Arquivo Principal

| Arquivo | Tipo | Propósito |
|---------|------|----------|
| **Simulador** | Orquestrador | Controla o ciclo de vida, lê comandos, coordena componentes |
| **TopologiaDeRede** | Banco de dados | Armazena grafo (nós + enlaces) em hashmaps |
| **No** | Classe base | Abstração com 3 subclasses (Host, Roteador, Switch) |
| **Enlace** | Conector | Liga dois nós, armazena banda/latência, transmite pacotes |
| **EscalonadorDeEventos** | Motor de simulação | Fila de prioridade com relógio global |
| **ProtocoloDeRoteamento** | Algoritmo | Interface abstrata + Dijkstra concreto |
| **ColetorDeMetricas** | Reportador | Acumula contadores, exporta CSV, exibe resumo |

---

## 3️⃣ Componentes Principais

### 3.1 A Classe Simulador (Orquestrador)

**O que faz?** É o "maestro" da orquestra — controla tudo.

```cpp
class Simulador {
    // Estados: PARADO, EM_EXECUCAO, PAUSADO, ENCERRADO
    EstadoSimulacao estado_;
    
    TopologiaDeRede topologia_;        // Grafo da rede
    EscalonadorDeEventos escalonador_; // Relógio + fila de eventos
    ColetorDeMetricas coletor_;        // Estatísticas
    RoteamentoDijkstra protocolo_;     // Algoritmo de roteamento
    
    // Métodos principais
    void executar();      // Loop infinito lendo comandos (REPL)
    void iniciar();       // Começa a simulação
    void pausar();        // Para no meio
    void retomar();       // Continua
    void encerrar();      // Termina e exibe métricas
};
```

**Fluxo do Simulador:**

```
1. main() cria um Simulador
2. simulador.executar() inicia um REPL (Read-Eval-Print Loop)
3. Aguarda comandos do usuário:
   - "add_no roteador R1" → adiciona nó à topologia
   - "add_enlace R1 R2 ..." → cria ligação
   - "iniciar" → começa simulação
   - "injetar H1 R2" → injeta pacote de H1 para R2
   - "proximo" → avança 1 passo de tempo
   - "falha enlace_id" → marca enlace como falho
   - "metricas" → exibe relatório
   - "encerrar" → termina e sai
```

### 3.2 A Classe TopologiaDeRede (Banco de Dados da Rede)

**O que faz?** Armazena e gerencia o grafo inteiro (nós + enlaces).

```cpp
class TopologiaDeRede {
    // Armazenamento com O(1) de acesso
    std::unordered_map<std::string, std::unique_ptr<No>>     nos_;
    std::unordered_map<std::string, std::unique_ptr<Enlace>> enlaces_;
    
    // Operações CRUD
    bool adicionarNo(std::unique_ptr<No> no);
    bool removerNo(const std::string& id);
    bool adicionarEnlace(std::unique_ptr<Enlace> enlace);
    
    // Consultas
    No* getNo(const std::string& id);
    std::vector<No*> getNos();
    std::vector<Enlace*> getVizinhos(const std::string& idNo);
    
    // Validação
    bool validarConectividade();  // BFS/DFS para checar se está conectada
    
    // Serialização
    bool salvarJSON(const std::string& caminho);
    bool carregarJSON(const std::string& caminho);
};
```

**Por que usar `unordered_map`?** Acesso em tempo O(1) — perfeito para milhões de nós!

### 3.3 A Hierarquia de Classes: No (Polimorfismo)

**Conceito:** Uma classe base abstrata com 3 subclasses concretas.

```cpp
// ── Classe Base (Abstrata)
class No {
    std::string id_;
    TipoNo tipo_;        // HOST, ROTEADOR, SWITCH
    std::string endereco_; // IP
    std::vector<Enlace*> enlaces_; // Vizinhos
    
    // Contadores
    int pacotesRecebidos_;
    int pacotesEnviados_;
    int pacotesDescartados_;
    
    // Método virtual puro — cada subclasse implementa diferente
    virtual void receberPacote(const std::string& origem,
                              const std::string& destino,
                              int tempo) = 0;
};

// ── Subclasse 1: Host
class Host : public No {
    void receberPacote(...) override {
        if (destino == id_) {
            // É o destino final → entrega
            std::cout << "[t=" << tempo << "] Pacote entregue!\n";
        } else {
            // Host não roteia → descarta
            std::cout << "[t=" << tempo << "] Host descartou pacote.\n";
        }
    }
};

// ── Subclasse 2: Roteador
class Roteador : public No {
    void receberPacote(...) override {
        // Registra e passa adiante (o Simulador calcula a rota via Dijkstra)
        std::cout << "[t=" << tempo << "] Roteador encaminhando...\n";
    }
};

// ── Subclasse 3: Switch
class Switch : public No {
    void receberPacote(...) override {
        // Comportamento similar ao roteador (encaminha)
    }
};
```

**Por que isso é OOP?**
- **Encapsulamento:** Cada nó sabe seus dados (id, tipo, enlaces)
- **Herança:** Host, Roteador e Switch compartilham interface
- **Polimorfismo:** `receberPacote()` muda de comportamento per tipo!

### 3.4 A Classe Enlace (Conector)

**O que faz?** Simula uma conexão física entre dois nós.

```cpp
class Enlace {
    std::string id_;
    No* noA_;         // Nó A
    No* noB_;         // Nó B
    double banda_;    // Bandwidth em Mbps
    double latencia_; // Propagation delay em ms
    bool ativo_;      // true = funciona, false = falha
    
    // Contadores
    int pacotesTransmitidos_;
    int pacotesDescartados_;
    double utilizacaoAcumulada_;
    
    // Transmissão
    bool transmitir(const std::string& origem,
                   const std::string& destino,
                   int tempo) {
        if (!ativo_) {
            // Enlace falho → descarta
            std::cout << "[t=" << tempo << "] Enlace " << id_ 
                      << " está FALHO! Pacote descartado.\n";
            pacotesDescartados_++;
            return false;
        }
        // Enlace OK → encaminha para o próximo nó
        No* proximoNo = (noA_->getId() == origem) ? noB_ : noA_;
        proximoNo->receberPacote(origem, destino, tempo);
        pacotesTransmitidos_++;
        return true;
    }
};
```

**Fluxo de transmissão:**
```
Nó A ──[receberPacote]──> Enlace ──[transmitir]──> Nó B
```

### 3.5 A Classe EscalonadorDeEventos (Motor Discreto)

**O que faz?** Gerencia o tempo simulado e a fila de eventos.

```cpp
class EscalonadorDeEventos {
    int tempoAtual_;
    
    // Fila de prioridade (menor tempo primeiro)
    std::priority_queue<Evento,
                       std::vector<Evento>,
                       std::greater<Evento>> fila_;
    
    struct Evento {
        int tempo;
        std::string descricao;
        std::function<void()> acao;  // Lambda com o que fazer
    };
    
    void agendarEvento(int tempo, const std::string& desc, 
                      std::function<void()> acao) {
        fila_.push({tempo, desc, acao});
    }
    
    bool processarProximo() {
        if (fila_.vazia()) return false;
        
        Evento evt = fila_.top();
        fila_.pop();
        tempoAtual_ = evt.tempo;
        evt.acao();  // Executa a ação agendada
        return true;
    }
};
```

**Por que usar `priority_queue`?** Garante que eventos sejam processados em ordem cronológica!

### 3.6 A Classe ProtocoloDeRoteamento (Padrão de Design)

**Conceito:** Uma interface abstrata com uma implementação (Dijkstra).

```cpp
// ── Interface Base
class ProtocoloDeRoteamento {
    virtual std::vector<std::string> calcularCaminho(
        const TopologiaDeRede& topologia,
        const std::string& origem,
        const std::string& destino) = 0;
};

// ── Implementação Concreta
class RoteamentoDijkstra : public ProtocoloDeRoteamento {
    std::vector<std::string> calcularCaminho(...) override {
        // Implementa o algoritmo de Dijkstra
        // Encontra o caminho de menor custo (latência)
        // Ignora enlaces falhos
        
        // Retorna: [origem, roteador1, roteador2, ..., destino]
    }
};
```

**Algoritmo de Dijkstra em alto nível:**
1. Marca origem como distância 0
2. Expande vizinhos, atualizando distâncias
3. Escolhe sempre o não visitado com menor distância
4. Repete até chegar ao destino
5. Reconstrói o caminho

**Por que Dijkstra?** Encontra a rota de **menor latência** em tempo polinomial. Perfeito para redes!

### 3.7 A Classe ColetorDeMetricas (Reportador) - ONDE PAREI DE LER

**O que faz?** Coleta estatísticas e gera relatórios.

```cpp
class ColetorDeMetricas {
    // Estrutura para armazenar dados de cada enlace
    struct DadosEnlace {
        int transmitidos;      // Quantos pacotes passaram
        int descartados;       // Quantos falharam
        double utilizacaoMax;  // Pico de uso
        double utilizacaoSoma; // Soma para calcular média
    };
    
    std::unordered_map<std::string, DadosEnlace> enlaces_;
    std::unordered_map<std::string, DadosNo> nos_;
    
    // Métodos
    void registrarEnlace(const std::string& id, int tx, int drops, double util);
    void exibirResumo();        // Terminal output
    bool exportarCSV(const std::string& caminho);  // Arquivo CSV
};
```

**Saída esperada no terminal:**
```
========== RESUMO DE METRICAS ==========
Enlace: E1 (R1-R2)
  Transmitidos:  150 pacotes
  Descartados:   5 pacotes
  Utilizacao:    85.5% (máx 95.2%)

TOTAIS:
  Pacotes injetados: 200
  Pacotes entregues: 195
  Pacotes perdidos: 5
  Taxa de sucesso: 97.5%
```

---

### 3.8 Fluxo de Execução Completo (De main() ao Fim)

```
┌─ main()
│  └─ Simulador sim;
│     └─ sim.executar();  ← Inicia o REPL
│        │
│        ├─ [Usuário digita: "add_no roteador R1"]
│        │  └─ topologia_.adicionarNo(std::make_unique<Roteador>("R1", "10.0.0.1"))
│        │
│        ├─ [Usuário digita: "add_no host H1"]
│        │  └─ topologia_.adicionarNo(std::make_unique<Host>("H1", "10.0.0.2"))
│        │
│        ├─ [Usuário digita: "add_enlace R1 H1 banda=100 latencia=5"]
│        │  └─ topologia_.adicionarEnlace(std::make_unique<Enlace>(...))
│        │
│        ├─ [Usuário digita: "iniciar"]
│        │  └─ if (topologia_.validarConectividade()) {
│        │       estado_ = EM_EXECUCAO;
│        │     }
│        │
│        ├─ [Usuário digita: "injetar H1 R1"]
│        │  └─ std::vector<std::string> rota = 
│        │       protocolo_.calcularCaminho(topologia_, "H1", "R1");
│        │     // rota = ["H1", "R1"]
│        │     // Agendar transmissão: H1 → Enlace → R1
│        │     escalonador_.agendarEvento(tempoAtual_, "Transmissão H1→R1", [...]));
│        │
│        ├─ [Usuário digita: "proximo"]
│        │  └─ escalonador_.avancarPasso();
│        │     // Processa todos eventos com tempo = tempoAtual_
│        │     // No exemplo: H1 envia, Enlace transmite, R1 recebe
│        │     // Saída no terminal: "[t=0] Pacote entregue em R1"
│        │
│        ├─ [Usuário digita: "falha E1"]
│        │  └─ topologia_.getEnlace("E1")->setAtivo(false);
│        │
│        └─ [Usuário digita: "encerrar"]
│           └─ coletor_.exibirResumo();  ← Exibe estatísticas
│              coletor_.exportarCSV("relatorio.csv");  ← Salva arquivo
│              estado_ = ENCERRADO;
└─ return 0;
```

---

## 4️⃣ Tecnologias Usadas

### 4.1 Linguagem e Compilador

- **C++17** com `g++` (GNU Compiler Collection)
- Compile flag: `-std=c++17 -Wall -Wextra`
  - `-Wall`: ativa avisos importantes
  - `-Wextra`: avisos adicionais para código de qualidade
  - `-Iinclude`: inclui headers do projeto

### 4.2 Bibliotecas da STL (Standard Library)

| Biblioteca | Uso |
|-----------|-----|
| `<string>` | IDs, descrições, endereços IP |
| `<vector>` | Listas dinâmicas de nós, enlace, caminhos |
| `<unordered_map>` | Acesso O(1) a nós/enlaces por ID |
| `<memory>` | `std::unique_ptr` para gerenciamento automático |
| `<queue>` | `std::priority_queue` para eventos ordenados |
| `<functional>` | `std::function<void()>` para ações de eventos |
| `<iostream>` | Entrada/saída no terminal |
| `<sstream>` | Parse de comandos (tokenização) |
| `<fstream>` | Leitura/escrita em arquivos (JSON, CSV) |

### 4.3 Padrões de Código

#### Padrão 1: Classe Base Abstrata + Polimorfismo

```cpp
// Uma interface que múltiplas classes implementam
class No {
    virtual void receberPacote(...) = 0;  // Puro (=0)
};

class Host : public No {
    void receberPacote(...) override { ... }
};
```

**Benefício:** Não sabemos em tempo de compilação qual tipo de nó, mas chamamos `receberPacote()` e o C++ escolhe a versão certa!

#### Padrão 2: RAII (Resource Acquisition Is Initialization)

```cpp
// Ao construir, o recurso é adquirido
// Ao destruir, é liberado automaticamente
std::unique_ptr<No> no = std::make_unique<Roteador>("R1", "10.0.0.1");
topologia_.adicionarNo(std::move(no));  // Transfere propriedade

// Quando a TopologiaDeRede destruir, o nó é deletado automaticamente
```

**Benefício:** Sem memory leaks! A STL cuida da limpeza.

#### Padrão 3: Funções Lambda em Callbacks

```cpp
escalonador_.agendarEvento(tempo_simulado, "Enviar pacote", 
    [this, origem, destino]() {  // Captura 'this' e variáveis
        // Código executado quando o evento dispara
        topologia_.getNo(origem)->receberPacote(origem, destino, tempoAtual_);
    }
);
```

**Benefício:** Encapsula lógica de forma elegante, sem criar classes helpers.

#### Padrão 4: Validação em Tempo de Simulação

```cpp
// Simulador valida conectividade ANTES de iniciar
if (!topologia_.validarConectividade()) {
    std::cout << "[ERRO] Topologia invalida.\n";
    return;
}
// Algoritmo de Dijkstra ignora enlaces falhos automaticamente
```

**Benefício:** Detecção cedo de problemas.

---

## 5️⃣ Pontos Importantes

### 5.1 O que é Essencial Entender para Contribuir?

#### 1️⃣ **Conceito de Grafo e Topologia**

Uma rede é um **grafo**:
- **Nós** (vértices): Hosts, Roteadores, Switches
- **Enlaces** (arestas): Conexões entre nós com banda e latência

```
       Banda=100, Latência=5ms
H1 ──────────────────────────────── R1 ─────── R2
                                      └─────────┬─
                                               H2
```

**Para contribuir:** Você precisa entender como usar `TopologiaDeRede`:
- Adicionar nós/enlaces ✓
- Obter vizinhos de um nó ✓
- Validar conectividade ✓

#### 2️⃣ **Simulação Discreta por Eventos**

Não simula tempo contínuo (como física clássica), mas por "saltos":

```
Tempo real:  0ms ─────────── 5ms ─────────── 10ms ─────────── 15ms

Simulação:   t=0 ─ EVENTO A ─ t=5 ─ EVENTO B ─ t=10 ─ EVENTO C ─ t=15
```

Cada evento tem um **tempo de ocorrência** agendado. O `EscalonadorDeEventos` despacha em ordem!

**Para contribuir:** Você precisa agendar eventos via `escalonador_.agendarEvento(...)`.

#### 3️⃣ **Algoritmo de Roteamento (Dijkstra)**

Encontra o **caminho mais curto** (menor latência) entre dois nós:

```
H1 ──5──> R1 ──2──> R2 ──8──> H3
 └─────────20────────┘

Dijkstra(H1, H3):
- Caminho: H1 → R1 → R2 → H3
- Custo total: 5 + 2 + 8 = 15ms

(Não é H1 → R2 → H3, que seria 20 + 8 = 28ms)
```

**Para contribuir:** Você NÃO precisa implementar Dijkstra (já está pronto). Mas precisa entender que ele usa **latência como métrica** e **ignora enlaces falhos**.

#### 4️⃣ **Contadores e Métricas**

Cada componente conta o que passa nele:

```
No (Host):
  - pacotesRecebidos: 150
  - pacotesEnviados: 145
  - pacotesDescartados: 5

Enlace (E1):
  - pacotesTransmitidos: 1000
  - pacotesDescartados: 50
  - utilizacao: média 75%, máx 92%
```

Ao final, `ColetorDeMetricas` consolida tudo em um relatório CSV e exibição no terminal.

**Para contribuir:** Você precisa chamar `reportarMetricas()` nos lugares certos e entender o que cada contador significa.

#### 5️⃣ **Estados da Simulação**

```
       ┌─────────────┐
       │   PARADO    │  ← Estado inicial
       └──────┬──────┘
              │ [iniciar]
              ▼
       ┌─────────────┐
  ┌───>│EM_EXECUCAO │
  │    └──────┬──────┘
  │           │ [pausar]
  │           ▼
  │    ┌─────────────┐
  └────│   PAUSADO   │
       └──────┬──────┘
              │ [retomar]
              │
              │ [encerrar]
              ▼
       ┌─────────────┐
       │ ENCERRADO   │
       └─────────────┘
```

Transições ilegais são bloqueadas com mensagens de erro.

**Para contribuir:** Entenda que nem todo comando é válido em todo estado.

---

### 5.2 Possíveis Desafios e Partes Complexas

#### ⚠️ Desafio 1: Gerenciamento de Ponteiros e Propriedade

```cpp
// ❌ ERRADO (memory leak)
Enlace* enlace = new Enlace(...);
topologia_.adicionarEnlace(enlace);  // Topologia toma posse?

// ✅ CORRETO (moderna C++17)
auto enlace = std::make_unique<Enlace>(...);
topologia_.adicionarEnlace(std::move(enlace));  // Transferência explícita
```

**Por que é complexo?** Quem é responsável por deletar? C++ moderno usa smart pointers, mas exige disciplina.

**Solução:** Sempre use `std::unique_ptr` e `std::move`.

---

#### ⚠️ Desafio 2: Algoritmo de Dijkstra

O código que implementa Dijkstra é técnico:
- Mantém distâncias mínimas
- Controla quais nós já foram visitados
- Reconstrói o caminho

```cpp
// Pseudocódigo simplificado
std::map<string, double> distancia;
std::map<string, string> anterior;

distancia[origem] = 0;
while (existem_não_visitados) {
    string atual = nó_não_visitado_com_menor_distancia;
    para cada vizinho de atual:
        if (distancia[atual] + peso_aresta < distancia[vizinho]) {
            distancia[vizinho] = distancia[atual] + peso_aresta;
            anterior[vizinho] = atual;
        }
}

// Reconstruir caminho
caminho = [];
string atual = destino;
while (atual != origem) {
    caminho.push_back(atual);
    atual = anterior[atual];
}
```

**Por que é complexo?** Envolve estruturas de dados avançadas (`map`, algoritmo guloso).

**Dica:** Leia o código com um debugger, colocando breakpoints.

---

#### ⚠️ Desafio 3: Fila de Prioridade com Eventos

```cpp
std::priority_queue<Evento,
                   std::vector<Evento>,
                   std::greater<Evento>> fila_;
```

Isso é uma **fila de prioridade** que ordena por `tempo` (menor primeiro).

**Por que é complexo?** Sintaxe de templates aninhados + conceito de "comparador".

**Dica:** Pense assim: "Fila que auto-ordena por tempo crescente".

---

#### ⚠️ Desafio 4: Parse de Comandos (Tokenização)

```cpp
static std::vector<std::string> tokenizar(const std::string& linha) {
    std::istringstream ss(linha);
    std::vector<std::string> tokens;
    std::string tok;
    while (ss >> tok) tokens.push_back(tok);
    return tokens;
}

// Entrada: "add_no roteador R1"
// Saída: ["add_no", "roteador", "R1"]
```

**Por que é complexo?** Requer manipulação de strings e fluxos de entrada.

**Dica:** Use `sstream` (string stream) — ele faz o trabalho pesado.

---

#### ⚠️ Desafio 5: Serialização JSON

Salvar e carregar a topologia em JSON sem biblioteca externa é **trabalhoso**:

```cpp
bool TopologiaDeRede::salvarJSON(const std::string& caminho) {
    std::ofstream arquivo(caminho);
    arquivo << "{\n  \"nos\": [\n";
    for (auto& [id, no] : nos_) {
        arquivo << "    {\"id\": \"" << id << "\", ...},\n";
    }
    // ... mais construção manual de JSON
    return true;
}
```

**Por que é complexo?** JSON é um formato textual com sintaxe rígida. Sem biblioteca JSON (tipo `nlohmann/json`), é fácil gerar JSON inválido.

**Dica:** Teste com um validador JSON online ao desenvolver.

---

### 5.3 Checklist de Conceitos C++ Essenciais

Para entender e contribuir neste projeto, você **precisa dominar:**

- [ ] **Classes e objetos** — Definição, construtor, destrutor
- [ ] **Herança** — Classes base, `virtual`, `override`, `public`/`protected`/`private`
- [ ] **Polimorfismo** — Métodos virtuais, upcasting, downcasting
- [ ] **Ponteiros** — Alocação, deleção, operador `->`
- [ ] **Smart pointers** — `std::unique_ptr`, `std::shared_ptr`, `std::move`
- [ ] **Containers STL** — `std::vector`, `std::unordered_map`, `std::queue`
- [ ] **Funções lambda** — Sintaxe `[capture]() { corpo }`
- [ ] **Templates** — `std::vector<T>`, `std::priority_queue<...>`
- [ ] **I/O em arquivo** — `std::ifstream`, `std::ofstream`
- [ ] **Strings** — `std::string`, `std::istringstream`

---

### 5.4 Ciclos e Loops Principais

#### Ciclo 1: REPL (Read-Eval-Print Loop)

```cpp
void Simulador::executar() {
    std::string linha;
    while (std::getline(std::cin, linha)) {  // ← Lê comando
        if (linha.empty()) continue;
        processarComando(linha);              // ← Processa
        if (estado_ == ENCERRADO) break;
    }
}
```

O programa **nunca termina sozinho** — você digita "encerrar" para sair.

#### Ciclo 2: Avanço de Tempo

```cpp
void Simulador::avancarPasso() {
    if (estado_ != EM_EXECUCAO) return;
    
    while (!escalonador_.filaVazia()) {
        // Processa todos eventos com tempo == tempoAtual_
        escalonador_.avancarPasso();
        
        // Coleta métricas deste passo
        for (auto no : topologia_.getNos()) {
            coletor_.registrarNo(...);
        }
    }
}
```

A cada chamada de "proximo", o simulador avança de um evento para o próximo e coleta dados.

---

### 5.5 Exemplo Prático: Uma Injeção de Pacote Completa

**Comandos do usuário:**

```bash
> add_no host H1 10.0.0.1
> add_no roteador R1 10.0.0.2
> add_no host H2 10.0.0.3
> add_enlace H1-R1 H1 R1 banda=100 latencia=5
> add_enlace R1-H2 R1 H2 banda=100 latencia=5
> iniciar
> injetar H1 H2
> proximo
> proximo
> metricas
> encerrar
```

**Fluxo interno:**

```
[COMANDO: add_no host H1 10.0.0.1]
  → Simulador::processarComando("add_no ...")
  → topologia_.adicionarNo(std::make_unique<Host>("H1", "10.0.0.1"))
  → Imprime: "[OK] No H1 adicionado."

[COMANDO: add_enlace H1-R1 H1 R1 ...]
  → Simulador::processarComando("add_enlace ...")
  → topologia_.adicionarEnlace(std::make_unique<Enlace>("H1-R1", noH1, noR1, ...))
  → noH1->adicionarEnlace(enlace)
  → noR1->adicionarEnlace(enlace)
  → Imprime: "[OK] Enlace H1-R1 adicionado."

[COMANDO: iniciar]
  → Simulador::processarComando("iniciar")
  → topologia_.validarConectividade()  ← BFS: todos conectados? SIM
  → estado_ = EM_EXECUCAO
  → Imprime: "[t=0] Topologia validada: 3 nos, 2 enlaces."
             "[t=0] Simulacao iniciada."

[COMANDO: injetar H1 H2]
  → Simulador::processarComando("injetar H1 H2")
  → protocolo_.calcularCaminho(topologia_, "H1", "H2")
    ← Dijkstra: distância H1→H2 = 5+5 = 10ms
    ← Caminho: ["H1", "R1", "H2"]
  → escalonador_.agendarEvento(0, "H1→H2", [lambda]) ← Agendar ação
  → Imprime: "[OK] Pacote H1→H2 injetado no tempo 0."

[COMANDO: proximo]
  → Simulador::processarComando("proximo")
  → escalonador_.avancarPasso()
    → Processa evento agendado em t=0 (transmissão H1→R1)
      → H1->receberPacote("H1", "H2", 0) [virtual dispatch]
        → Host::receberPacote(...) ← destino é H2, não H1
          → Descarta? NÃO, porque Hosts SIM roteim no simulador atual
             (Nota: aqui há uma sutileza no código — revisar!)
      → enlace->transmitir("H1", "H2", 0) [do H1 para R1]
        → R1->receberPacote("H1", "H2", 0)
          → Roteador::receberPacote(...)
            → Imprime: "[t=0] Roteador R1 recebeu pacote de H1 para H2."
  → Coleta métricas do passo 0
  → Imprime: "[t=0] Passo concluído."

[COMANDO: proximo]
  → escalonador_.avancarPasso() (novamente)
    → Processa próximo evento (transmissão R1→H2)
      → H2->receberPacote("H1", "H2", 0) [chegou ao destino!]
        → Host::receberPacote(...) ← destino == H2
          → Imprime: "[t=0] Pacote entregue em H2 (origem: H1)."
  → Coleta métricas
  → Imprime: "[t=0] Passo concluído."

[COMANDO: metricas]
  → Simulador::processarComando("metricas")
  → coletor_.exibirResumo()
  → Imprime:
      ========== RESUMO DE METRICAS ==========
      Enlace: H1-R1
        Transmitidos: 1 pacote
        Descartados: 0 pacotes
        Utilizacao: 0.5% (máx 0.5%)
      
      Enlace: R1-H2
        Transmitidos: 1 pacote
        Descartados: 0 pacotes
        Utilizacao: 0.5% (máx 0.5%)
      
      TOTAIS:
        Pacotes injetados: 1
        Pacotes entregues: 1
        Pacotes perdidos: 0
        Taxa de sucesso: 100%
      =========================================

[COMANDO: encerrar]
  → Simulador::processarComando("encerrar")
  → coletor_.exibirResumo() ← (já foi exibido acima)
  → estado_ = ENCERRADO
  → Loop REPL sai (break)
  → main() retorna 0
```

---

## 6️⃣ Guia de Leitura Recomendado

Se você quer entender este projeto **desde o início**, leia na seguinte ordem:

### Semana 1: Fundamentos

1. **[README.md](README.md)** — Entenda o propósito, pré-requisitos, compilação
2. **[design/user_stories_v2.md](design/user_stories_v2.md)** — O que o projeto deve fazer (requisitos)
3. **[include/Simulador.hpp](include/Simulador.hpp)** — A classe "maestro"
4. **[include/TopologiaDeRede.hpp](include/TopologiaDeRede.hpp)** — Armazenamento de grafo

### Semana 2: Estruturas de Dados

5. **[include/No.hpp](include/No.hpp)** — Classe base e subclasses (polimorfismo!)
6. **[include/Enlace.hpp](include/Enlace.hpp)** — Conexões entre nós
7. **[src/No.cpp](src/No.cpp)** — Implementação (comece a ver código)
8. **[src/Enlace.cpp](src/Enlace.cpp)** — Implementação

### Semana 3: Motor de Simulação

9. **[include/EscalonadorDeEventos.hpp](include/EscalonadorDeEventos.hpp)** — Gerenciador de tempo
10. **[src/EscalonadorDeEventos.cpp](src/EscalonadorDeEventos.cpp)** — Implementação (fila de prioridade)
11. **[include/ProtocoloDeRoteamento.hpp](include/ProtocoloDeRoteamento.hpp)** — Interface de roteamento

### Semana 4: Algoritmos e Coleta de Dados

12. **[src/ProtocoloDeRoteamento.cpp](src/ProtocoloDeRoteamento.cpp)** — Dijkstra (complexo!)
13. **[include/ColetorDeMetricas.hpp](include/ColetorDeMetricas.hpp)** — Coleta de estatísticas
14. **[src/ColetorDeMetricas.cpp](src/ColetorDeMetricas.cpp)** — Exportação CSV

### Semana 5: Integração

15. **[src/Simulador.cpp](src/Simulador.cpp)** — Tudo junto (REPL, parse de comandos)
16. **[src/main.cpp](src/main.cpp)** — O ponto de entrada (1 linha!)
17. **[Makefile](Makefile)** — Como o projeto é compilado
18. **[tests/testes.cpp](tests/testes.cpp)** — Suite de 60 testes unitários

---

## 7️⃣ Compilação e Execução Prática

### Compilar

```bash
cd c:\Users\55339\Downloads\2026-1-pds2-ta2-g1
make
```

**Saída esperada:**
```
g++ -std=c++17 -Wall -Wextra -Iinclude -o simulador \
    src/No.cpp src/Enlace.cpp ... src/main.cpp
```

Um executável chamado `simulador` é criado.

### Executar

```bash
./simulador
```

**Prompt:**
```
Simulador de Rede | digite 'ajuda' para ver os comandos.
>
```

### Exemplo de Sessão

```
> add_no host H1
> add_no roteador R1
> add_enlace E1 H1 R1 banda=100 latencia=5
> iniciar
[t=0] Topologia validada: 2 nos, 1 enlace.
[t=0] Simulacao iniciada.
> injetar H1 R1
> proximo
[t=0] Pacote entregue em R1 (origem: H1).
> metricas
========== RESUMO DE METRICAS ==========
[...]
> encerrar
[t=0] Simulacao encerrada.
```

### Rodar Testes

```bash
make test
```

**Saída esperada:**
```
========================================
  Executando testes de unidade...
========================================
[doctest] test cases:  60 |  60 passed | 0 failed
[doctest] assertions: 112 | 112 passed | 0 failed

========================================
  Gerando relatorio de cobertura...
========================================
lines:     68.4% (398 out of 582)
functions: 90.8%  (69 out of  76)
```

---

## 8️⃣ Resumo de Aprendizado

### Conceitos OOP Praticados

| Conceito | Onde aparece |
|----------|-------------|
| **Encapsulamento** | Cada classe sabe seus dados privados |
| **Herança** | Host, Roteador, Switch herdam de No |
| **Polimorfismo** | `receberPacote()` virtual muda por tipo |
| **Abstração** | Interfaces `ProtocoloDeRoteamento`, `No` |
| **Composição** | Simulador "tem" TopologiaDeRede, EscalonadorDeEventos, etc. |

### Padrões de Engenharia de Software

| Padrão | Onde aparece |
|--------|-------------|
| **Strategy** | Diferentes algoritmos de roteamento |
| **Observer** (simulado) | ColetorDeMetricas observa eventos |
| **Factory** | REPL cria nós/enlaces sob demanda |
| **RAII** | Smart pointers gerenciam memória |
| **Callback** | Lambdas em EscalonadorDeEventos |

### Estruturas de Dados

| Estrutura | Onde aparece | Complexidade |
|-----------|------------|---|
| **Grafo (Adjacência)** | TopologiaDeRede | O(1) lookup |
| **Hash Table** | `unordered_map` | O(1) médio |
| **Fila de Prioridade** | `priority_queue` | O(log n) insert/remove |
| **Vector/List** | Caminhos, enlaces de nó | O(n) |

---

## 9️⃣ Dicas para Desenvolvedores

### ✅ Boas Práticas Seguidas Neste Projeto

1. **Separação de Header/Implementação** — Interfaces em `.hpp`, código em `.cpp`
2. **Documentação Doxygen** — Comentários `///` nos headers
3. **Testes Unitários** — 60 testes com cobertura ~90%
4. **Gerenciamento de Memória Seguro** — Smart pointers, RAII
5. **Versionamento semântico** — `v1.0` no Doxyfile
6. **Makefile limpo** — Targets: `all`, `test`, `clean`

### ❌ Armadilhas Comuns

1. **Memory leaks** — Não use `new`/`delete` direto, use `unique_ptr`
2. **Dangling pointers** — Não armazene ponteiros de objetos deletados
3. **Lógica de estado** — Validações antes de operações (estado da simulação)
4. **JSON manual** — Fácil gerar JSON inválido sem biblioteca

### 📈 Possíveis Extensões

Se você quisesse **expandir** este projeto:

- [ ] Suporte a múltiplos algoritmos de roteamento (Bellman-Ford, OSPF)
- [ ] Simulação de pacotes com payload (tamanho variável)
- [ ] Roteamento adaptativo (baseado em carga de enlace)
- [ ] Visualização em ASCII art ou gráficos (matplotlib via Python)
- [ ] Salvar/carregar em XML além de JSON
- [ ] Suporte a enlaces bidirecionais assimétricos (banda diferente cada lado)
- [ ] Simulação de congestionamento (filas nos nós)

---

## 🔟 Referências e Recursos

- **[C++ Reference (cppreference.com)](https://en.cppreference.com/)** — Documentação da STL
- **[Algoritmo de Dijkstra (Wikipedia)](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)** — Explicação detalhada
- **[Doctest Framework](https://github.com/doctest/doctest)** — Framework de testes usado
- **[RAII em C++ (ISO C++ Guidelines)](https://isocpp.github.io/CppCoreGuidelines/)** — Boas práticas

---

## 📝 Notas Finais

Este projeto é um **excelente exemplo de como aplicar OOP em um domínio real** (redes de computadores). Ele equilibra:

- ✅ Simplicidade (sem GUIs, sem dependências externas)
- ✅ Completude (modela grafo, roteamento, simulação, métricas)
- ✅ Qualidade de código (testes, documentação, estrutura clara)
- ✅ Oportunidade pedagógica (aprenda C++ moderno e engenharia de software)

**Ao estudar este código, você aprenderá não apenas C++, mas como estruturar projetos profissionais.**

---

**Última atualização:** 2 de junho de 2026  
**Versão do Projeto:** 1.0 (C7/C8 - Testes Unitários e Cobertura)  
**Autores do Projeto:** Mateus Poelman, Gabriel Figueiredo, Lucas Alves, Saul Gonzalez, Fernanda Costa Berger

---

### 🎓 Para o Aluno Iniciante em C++:

Se você leu este documento e ainda tem dúvidas:

1. **Compile e rode o projeto** — Experiência prática ajuda
2. **Leia os testes** (`tests/testes.cpp`) — Exemplos de uso real
3. **Use um debugger** — Coloque breakpoints e veja execução passo a passo
4. **Pesquise conceitos** — Cada classe tem comentários claros (Doxygen)
5. **Pergunte** — Colegas e professores estão aí para ajudar!

Boa sorte! 🚀
