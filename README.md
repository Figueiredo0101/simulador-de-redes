# Simulador de Redes de Computadores

> Simulador discreto de redes de computadores, executado no terminal, desenvolvido em C++.

---

## Visão geral

Redes de computadores são sistemas complexos cujo comportamento depende de diversos fatores: topologia, protocolos de roteamento e capacidade dos enlaces. Avaliar como uma rede responde a diferentes cenários — como falhas de enlaces ou congestionamento — normalmente exige infraestrutura física cara ou ferramentas de simulação sofisticadas.

Este projeto propõe um simulador simples e didático, que roda inteiramente no terminal. O usuário monta uma rede digitando comandos, injeta pacotes entre os nós e observa o encaminhamento hop a hop em tempo simulado. É possível derrubar enlaces durante a simulação e ver como o roteamento se adapta em tempo real.

O objetivo principal é acadêmico: aplicar os conceitos de orientação a objetos (herança, polimorfismo, encapsulamento) em um problema concreto, usando apenas a STL do C++, sem dependências externas.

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
│   ├── TopologiaDeRede.cpp
│   └── testes.cpp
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

## Escopo funcional e requisitos do produto

### Estado real do projeto

A implementação atual está funcional e compilável com a estrutura de classes e comandos existentes no repositório. O documento deve refletir o estado real do código, e não uma visão idealizada do produto.

#### Implementado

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

#### Parcialmente implementado ou limitado

- Persistência em JSON: salvarJSON() funciona; carregarJSON() foi deixado como stub e não realiza leitura real do arquivo
- Log em arquivo de eventos: não há gravação persistente de histórico em disco na versão atual
- Recalculo automático de rotas após falha: a troca de estado do enlace é registrada, mas a rota é recalculada no momento do próximo envio de pacote, não em um processo contínuo de atualização automática da tabela de todos os nós
- Tabela de roteamento distribuída por nó: a classe ProtocoloDeRoteamento mantém a estrutura de tabelas, mas a atualização completa por todos os nós não é exposta como uma funcionalidade finalizada

#### Não implementado no escopo atual

- Gerenciamento de rede real com protocolos de camada de enlace, transporte ou aplicação
- Suporte a múltiplos fluxos simultâneos com fila por pacote em tempo contínuo
- Simulação de congestionamento avançado além dos contadores básicos
- Carregamento completo de topologias em JSON
- Registro automático de log em arquivo texto de execução

### Objetivo do produto

O produto é um simulador educativo de redes, focado em:

1. montar uma topologia simples em terminal;
2. simular transmissão de pacotes;
3. validar conectividade e caminhos;
4. testar falhas de enlace;
5. coletar métricas e apresentar resultados.

Ele foi desenvolvido como material de aprendizado em C++, não como um emulador completo de redes reais.

### Requisitos funcionais

#### RF01 — Configuração da topologia

Como usuário, desejo definir a topologia da rede por comandos de texto.

Critérios de aceitação:

- Adicionar nós com tipos host, roteador e switch.
- Garantir que cada identificador de nó seja único.
- Conectar dois nós por meio de um enlace com id, noA, noB, latencia e banda.
- Validar a conectividade da rede antes de iniciar a simulação.

#### RF02 — Controle da simulação

Comandos suportados pela implementação atual:

- add_no <tipo> <id>
- add_enlace <id> <noA> <noB> latencia=<ms>
- iniciar
- pausar
- retomar
- proximo
- injetar <origem> <destino>
- falha <idEnlace>
- recuperar <idEnlace>
- metricas
- exportar <arquivo.csv>
- encerrar
- ajuda

#### RF03 — Transmissão de pacotes e roteamento

Critérios de aceitação:

- Um pacote pode ser injetado a partir de um nó origem para um destino.
- O algoritmo usa a latência dos enlaces como base de custo.
- O roteamento usa Dijkstra para encontrar o caminho mais curto entre os nós.
- Enlaces inativos são ignorados no cálculo da rota.

#### RF04 — Falha e recuperação de enlace

Critérios de aceitação:

- Alterar o estado de um enlace para falho ou ativo por comando.
- Exibir a mensagem de falha ou recuperação no terminal.
- Ignorar enlaces falhos na rota calculada.

#### RF05 — Métricas

Critérios de aceitação:

- Exibir totais por enlace e por nó.
- Registrar pacotes transmitidos, descartados e entregues.
- Exportar os dados em CSV.

---

## Divergências identificadas e correções do PRD

As principais divergências encontradas em relação ao código real foram:

1. O PRD original descrevia um produto mais completo do que a implementação atual, especialmente em persistência e log de eventos.
2. A funcionalidade de carregamento de JSON foi documentada como completa, mas o código atual implementa apenas escrita em JSON e retorno de falha para leitura.
3. Há referências a eventos automáticos e tabela de roteamento global mais sofisticada do que a implementação efetiva do projeto.
4. O documento idealizava um produto mais próximo de um roteador real do que de um simulador didático de rede.

Essas divergências foram corrigidas neste documento para manter o PRD consistente com o código do repositório.

---

## Observações finais

Este documento representa o escopo funcional que o código atual realmente atende. A implementação é adequada para fins didáticos e acadêmicos, mas não deve ser tratada como uma simulação completa de rede com protocolos de produção.

O projeto permanece valioso como estudo de grafos, filas de eventos, arquitetura orientada a objetos e algoritmos de roteamento em C++.

---

## Gerar documentação

Com o Doxygen instalado:

```bash
doxygen Doxyfile
```
