# Simulador de Redes de Computadores

> Simulador discreto de redes de computadores, executado no terminal, desenvolvido em C++.

---

## Sobre o projeto

Como um pacote sai de um computador e chega a outro? Quem decide o caminho? E o que acontece quando um cabo no meio do caminho para de funcionar?

Este simulador responde a essas perguntas de forma visual e passo a passo. Você monta uma rede digitando comandos, envia pacotes entre os nós e acompanha cada salto em tempo simulado. Também pode derrubar um enlace no meio da simulação e ver o roteamento escolher outro caminho.

**Objetivo:** demonstrar mais a fundo como as redes de computadores funcionam, aplicando os conceitos de C++ e orientação a objetos vistos em sala de aula num problema concreto. O projeto foi desenvolvido em grupo na disciplina Programação e Desenvolvimento de Software II (UFMG) e usa apenas a biblioteca padrão do C++, sem dependências externas.

**Destaques:**

- Roteamento pelo menor caminho com o algoritmo de **Dijkstra**, usando a latência dos enlaces como custo
- Simulação de **falha e recuperação de enlaces**, com a rota recalculada no envio seguinte
- **Simulação por eventos discretos**, com uma fila de prioridade ordenada pelo tempo
- **Métricas** por nó e por enlace, com exportação em CSV
- **54 testes de unidade** com doctest e relatório de cobertura com gcovr

---

## Arquitetura

O `Simulador` é o ponto central: ele recebe os comandos do terminal e coordena as demais classes.

```mermaid
classDiagram
    direction LR
    class Simulador {
      estado
      processarComando()
    }
    class TopologiaDeRede {
      nos
      enlaces
      validarConectividade()
    }
    class No {
      <<abstrata>>
      receberPacote()
    }
    class Enlace {
      latencia
      banda
      ativo
    }
    class ProtocoloDeRoteamento {
      <<interface>>
      calcularCaminho()
    }
    class EscalonadorDeEventos {
      fila de prioridade
      agendarEvento()
    }
    class ColetorDeMetricas {
      registrar()
      exportarCSV()
    }
    Simulador --> TopologiaDeRede
    Simulador --> ProtocoloDeRoteamento
    Simulador --> EscalonadorDeEventos
    Simulador --> ColetorDeMetricas
    TopologiaDeRede *-- No
    TopologiaDeRede *-- Enlace
    No <|-- Host
    No <|-- Roteador
    No <|-- Switch
    ProtocoloDeRoteamento <|-- RoteamentoDijkstra
```

| Classe | Responsabilidade |
| --- | --- |
| `Simulador` | Interpreta os comandos, controla o estado (parado, em execução, pausado, encerrado) e o tempo global |
| `TopologiaDeRede` | Guarda os nós e enlaces e valida se a rede está conectada antes de iniciar |
| `No` (`Host`, `Roteador`, `Switch`) | Representa cada equipamento; o comportamento muda conforme o tipo |
| `Enlace` | Liga dois nós, com latência, banda e estado (ativo ou com falha) |
| `ProtocoloDeRoteamento` / `RoteamentoDijkstra` | Calcula o caminho entre origem e destino, ignorando enlaces com falha |
| `EscalonadorDeEventos` | Executa os eventos na ordem do tempo simulado |
| `ColetorDeMetricas` | Conta pacotes transmitidos, entregues e descartados e exporta em CSV |

---

## Decisões de engenharia

**Herança e polimorfismo nos nós.** `Host`, `Roteador` e `Switch` herdam da classe abstrata `No` e sobrescrevem `receberPacote()`. O simulador trata todos os nós da mesma forma, e cada tipo decide o que fazer com o pacote.

**Protocolo de roteamento como interface.** O `Simulador` depende da interface `ProtocoloDeRoteamento`, e não do Dijkstra diretamente. Para testar outro algoritmo, basta criar uma nova classe que implemente `calcularCaminho()`, sem mexer no resto do código.

**Dono único da memória.** A topologia guarda nós e enlaces em `std::unique_ptr`, o que deixa claro quem é responsável por liberar cada objeto e evita vazamentos sem `delete` manual.

**Eventos em fila de prioridade.** Cada evento tem um instante e uma ação (`std::function`). A `std::priority_queue` garante que eles rodem sempre na ordem do tempo, mesmo que tenham sido agendados fora de ordem.

**Erros com uma hierarquia de exceções.** `ExcecaoRede`, `ExcecaoEntrada`, `ExcecaoArquivo`, `ExcecaoEstado` e `ExcecaoMemoria` herdam de `ExcecaoSimulador`. Um comando inválido gera uma mensagem clara no terminal, e a simulação continua rodando.

---

## O que aprendi

- **Redes por dentro:** montar a topologia, calcular rotas e simular falhas me fez entender, na prática, como um pacote encontra o caminho até o destino e por que a rede continua funcionando quando um enlace cai.
- **Orientação a objetos com propósito:** herança, polimorfismo e interfaces deixaram de ser teoria quando precisei trocar o comportamento de cada tipo de nó e isolar o algoritmo de roteamento.
- **Grafos e algoritmos:** implementar o Dijkstra sobre a topologia, considerando só os enlaces ativos.
- **Gerenciamento de memória em C++ moderno:** `unique_ptr` e posse clara dos objetos.
- **Projeto antes do código:** as user stories e os cartões CRC da pasta `design/` definiram as responsabilidades de cada classe antes da implementação.
- **Testes automatizados:** escrever testes de unidade e medir a cobertura para garantir que cada classe faz o que promete.

---

## Pré-requisitos

- g++ com suporte a C++17
- make
- gcovr (para relatório de cobertura):

```bash
pip install gcovr
```

> O arquivo tests/doctest.h já está incluído no repositório — não é preciso instalar nada além do acima.

---

## Como compilar e executar

```bash
# Compilar o simulador
make

# Executar
./simulador
```

---

## Testes de unidade e cobertura

O projeto usa o framework doctest para testes de unidade e gcovr para medir a cobertura.

### Executar os testes

```bash
make test
```

O comando acima:
1. Compila o runner de testes com flags de cobertura (--coverage).
2. Executa todos os testes e exibe o resultado no terminal.
3. Gera o relatório de cobertura em coverage/index.html e coverage/coverage.xml.

### Resultado esperado

```text
[doctest] test cases: 54 | 54 passed | 0 failed | 0 skipped
[doctest] assertions: 91 | 91 passed | 0 failed |

lines:     58.3% (434 out of 744)
functions: 82.1% (69 out of 84)
```

### Classes testadas

| Suite de testes | Arquivo testado | Casos |
| --- | --- | --- |
| No | src/No.cpp | 9 |
| ColetorDeMetricas | src/ColetorDeMetricas.cpp | 7 |
| EscalonadorDeEventos | src/EscalonadorDeEventos.cpp | 7 |
| TopologiaDeRede | src/TopologiaDeRede.cpp | 14 |
| RoteamentoDijkstra | src/ProtocoloDeRoteamento.cpp | 6 |
| Simulador | src/Simulador.cpp | 11 |

---

## Limpar arquivos gerados

```bash
make clean
```

Remove o binário do simulador, o runner de testes, os arquivos .gcda/.gcno e a pasta coverage/.

---

## Exemplo de uso completo

### 1. Montar a topologia

```text
H1 ---[E1, 5ms]--- R1 ---[E2, 10ms]--- R2 ---[E3, 5ms]--- H2
```

```text
> add_no host H1
[OK] No H1 (host) adicionado.

> add_no roteador R1
[OK] No R1 (roteador) adicionado.

> add_no roteador R2
[OK] No R2 (roteador) adicionado.

> add_no host H2
[OK] No H2 (host) adicionado.

> add_enlace E1 H1 R1 latencia=5
[OK] Enlace E1 adicionado: H1 <-> R1

> add_enlace E2 R1 R2 latencia=10
[OK] Enlace E2 adicionado: R1 <-> R2

> add_enlace E3 R2 H2 latencia=5
[OK] Enlace E3 adicionado: R2 <-> H2
```

### 2. Iniciar a simulação

```text
> iniciar
[t=0] Topologia validada: 4 nos, 3 enlaces.
[t=0] Simulacao iniciada.
```

### 3. Injetar um pacote e avançar passo a passo

```text
> injetar H1 H2
[t=0] Pacote injetado: H1 -> H2
[t=0] Caminho calculado: H1 -> R1 -> R2 -> H2

> proximo
[t=1] H1 -> R1 (E1, latencia=5ms) OK

> proximo
[t=2] R1 -> R2 (E2, latencia=10ms) OK

> proximo
[t=3] R2 -> H2 (E3, latencia=5ms) OK
[t=3] Pacote entregue em H2.
```

### 4. Simular uma falha de enlace

```text
> injetar H1 H2
[t=3] Pacote injetado: H1 -> H2
[t=3] Caminho calculado: H1 -> R1 -> R2 -> H2

> falha E2
[t=3] Enlace E2 marcado como falho.
[t=3] Recalculando rotas...
[t=3] Nenhuma rota disponivel. Pacote descartado.

> recuperar E2
[t=3] Enlace E2 restaurado.
```

### 5. Ver métricas e encerrar

```text
> metricas

=== Metricas por Enlace ===
E1 | transmitidos: 2 | descartados: 0
E2 | transmitidos: 2 | descartados: 1
E3 | transmitidos: 2 | descartados: 0

=== Totais Globais ===
Pacotes injetados:  2
Pacotes entregues:  1
Pacotes perdidos:   1

> exportar resultados.csv
[OK] Metricas exportadas para resultados.csv

> encerrar
[t=3] Simulacao encerrada.
```

---

## Referência de comandos

| Comando | Quando usar | Descrição |
| --- | --- | --- |
| add_no <tipo> <id> | Antes de iniciar | Adiciona um nó. Tipos: host, roteador, switch |
| add_enlace <id> <noA> <noB> latencia=<ms> | Antes de iniciar | Conecta dois nós com um enlace |
| iniciar | Após montar a topologia | Valida a rede e inicia a simulação |
| pausar | Durante a simulação | Pausa a simulação |
| retomar | Após pausar | Retoma a simulação pausada |
| proximo | Durante a simulação | Avança um passo de tempo |
| injetar <origem> <destino> | Durante a simulação | Injeta um pacote entre dois nós |
| falha <idEnlace> | Durante a simulação | Marca um enlace como falho |
| recuperar <idEnlace> | Durante a simulação | Restaura um enlace falho |
| metricas | Qualquer momento | Exibe métricas no terminal |
| exportar <arquivo.csv> | Qualquer momento | Exporta métricas para um arquivo CSV |
| encerrar | Qualquer momento | Encerra a simulação |
| ajuda | Qualquer momento | Lista os comandos disponíveis |

---

## Estrutura do projeto

```text
simulador-de-redes/
├── include/
│   ├── ColetorDeMetricas.hpp
│   ├── Enlace.hpp
│   ├── EscalonadorDeEventos.hpp
│   ├── Excecoes.hpp
│   ├── No.hpp
│   ├── ProtocoloDeRoteamento.hpp
│   ├── Simulador.hpp
│   ├── TopologiaDeRede.hpp
│   └── Validacao.hpp
├── src/
│   ├── ColetorDeMetricas.cpp
│   ├── Enlace.cpp
│   ├── EscalonadorDeEventos.cpp
│   ├── main.cpp
│   ├── No.cpp
│   ├── ProtocoloDeRoteamento.cpp
│   ├── Simulador.cpp
│   └── TopologiaDeRede.cpp
├── tests/
│   ├── doctest.h
│   └── testes.cpp
├── design/
│   ├── crc_01_Simulador.txt
│   ├── crc_02_TopologiaDeRede.txt
│   ├── crc_03_No.txt
│   ├── crc_04_Enlace.txt
│   ├── crc_05_EscalonadorDeEventos.txt
│   ├── crc_06_ProtocoloDeRoteamento.txt
│   ├── crc_07_ColetorDeMetricas.txt
│   └── user_stories_v2.md
├── Doxyfile
├── Makefile
├── README.md
└── build/
```

---

## Escopo atual

O simulador é didático: foi feito para estudar redes e C++, não para emular protocolos reais.

### Implementado

- Criação de nós do tipo host, roteador e switch
- Criação de enlaces com identificador, nós, banda e latência
- Validação de conectividade da topologia
- Controle de estado da simulação: iniciar, pausar, retomar e encerrar
- Execução passo a passo por proximo
- Injeção de pacotes entre origem e destino
- Cálculo de rota por Dijkstra considerando enlaces ativos
- Alteração de estado de enlace para falho/ativo
- Coleta de métricas por enlace e por nó
- Exportação de métricas em CSV
- CLI em terminal para interação do usuário

### Parcialmente implementado ou limitado

- Persistência em JSON: salvarJSON() funciona; carregarJSON() foi deixado como stub e não realiza leitura real do arquivo
- Log em arquivo de eventos: não há gravação persistente de histórico em disco na versão atual
- Recalculo automático de rotas após falha: a troca de estado do enlace é registrada, mas a rota é recalculada no momento do próximo envio de pacote, não em um processo contínuo de atualização automática da tabela de todos os nós
- Tabela de roteamento distribuída por nó: a classe ProtocoloDeRoteamento mantém a estrutura de tabelas, mas a atualização completa por todos os nós não é exposta como uma funcionalidade finalizada

### Não implementado no escopo atual

- Gerenciamento de rede real com protocolos de camada de enlace, transporte ou aplicação
- Suporte a múltiplos fluxos simultâneos com fila por pacote em tempo contínuo
- Simulação de congestionamento avançado além dos contadores básicos
- Carregamento completo de topologias em JSON
- Registro automático de log em arquivo texto de execução

---

## Gerar documentação

Com o Doxygen instalado:

```bash
doxygen Doxyfile
```
