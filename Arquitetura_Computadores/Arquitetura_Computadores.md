# Arquitetura e Organização de Computadores

Para compreender a estrutura e o funcionamento dos computadores modernos, devemos analisar vários fatores, desde aspectos gerais, como o conceito de arquitetura de computadores, até a implementação prática desses modelos, além das características internas dos componentes. Para estabelecer os conceitos a serem compreendidos, pode-se aplicar a seguinte distinção:

- **Arquitetura:** Refere-se aos modelos conceituais (Von Neumann e Harvard), aos modelos de instruções da CPU (CISC e RISC) ou aos conjuntos de instruções (ISA) implementados (x86 e ARM).
- **Organização:** Refere-se à implementação prática desses modelos, considerando os dispositivos utilizados (placa-mãe, CPU e memória), seus barramentos (controle, dados e endereço), os dispositivos de I/O (teclado e monitor) e a tecnologia empregada (RAM).

## Modelos de Arquitetura Conceitual

Os modelos de arquitetura conceitual representam os princípios fundamentais de funcionamento de um computador, definindo como suas unidades funcionais se relacionam e como ocorre o fluxo de informações entre elas. Esses modelos não descrevem necessariamente a implementação física dos componentes, mas servem como referência para compreender a estrutura e o funcionamento dos sistemas computacionais.

### Arquitetura Von Neumann (1940)

Criada por volta de 1940 por John von Neumann, tornou-se o modelo-base dos computadores modernos. Baseia-se no conceito de programa armazenado, que define que programas e dados são armazenados em uma memória compartilhada. Esse modelo conta com cinco componentes básicos:

- **Unidade de Controle (UC):** Responsável por gerenciar os recursos do computador e coordenar o funcionamento de suas partes.
- **Unidade Lógica e Aritmética (ULA):** Executa as operações solicitadas pela UC, como operações matemáticas e lógicas.
- **Memória Principal:** Armazena tanto os dados quanto as instruções dos programas em execução, fornecendo-os quando necessário.
- **Unidades de Entrada e Saída (I/O):** Gerenciam a transferência de dados entre o computador e os periféricos externos, como teclados (Input) e monitores (Output).
- **Estrutura de Interconexão:** Conjunto de caminhos, como o **barramento do sistema**, dividido em linhas de dados, de endereço e de controle, destinadas à transferência de dados entre os componentes.

![Modelo conceitual da arquitetura Von Neumann](imagens/Von_Neumann.png)
*Modelo Conceitual Von Neumann*

**Ciclo de execução de Von Neumann**

O ciclo de execução de uma máquina de Von Neumann é composto por três etapas:

1. **Busca:** Realiza a busca da instrução na memória.
2. **Decodificação:** Interpreta a instrução recebida, identificando a operação a ser realizada e os dados ou registradores necessários para sua execução.
3. **Execução:** Executa as instruções determinadas.

**O Gargalo de Von Neumann**

Refere-se à limitação na taxa de transferência de informações entre o processador e a memória. Como existe apenas um caminho (barramento) compartilhado para a transferência de instruções e dados, essas operações disputam o mesmo meio de comunicação, podendo fazer com que o processador precise aguardar a transferência das informações necessárias para continuar sua execução.

### Arquitetura Harvard (1940)

A arquitetura Harvard é um modelo cuja característica central é a separação entre a memória de instruções e a memória de dados. Diferentemente do modelo Von Neumann, as instruções e os dados são armazenados em memórias independentes, contando com barramentos dedicados para seu acesso.

Sua estrutura apresenta os mesmos componentes básicos do modelo Von Neumann, diferenciando-se principalmente pela organização das memórias e da estrutura de interconexão:

- **Memória de Instruções:** Armazena as instruções dos programas, fornecendo-as à UC quando necessário.
- **Memória de Dados:** Armazena os dados utilizados durante a execução dos programas.
- **Estrutura de Interconexão:** Conjunto de barramentos independentes, destinados à transferência de instruções e dados entre o processador e suas respectivas memórias.

![Modelo conceitual da arquitetura Harvard](imagens/Harvard.png)
*Modelo conceitual Harvard*

**Ciclo de execução de Harvard**

Assim como no modelo Von Neumann, o ciclo de execução de uma máquina Harvard é composto por três etapas:

1. **Busca:** Realiza a busca da instrução na memória de instruções.
2. **Decodificação:** Interpreta a instrução recebida, identificando a operação a ser realizada e os dados ou registradores necessários para sua execução.
3. **Execução:** Executa as instruções determinadas, acessando a memória de dados quando necessário.

Entretanto, devido à independência das memórias e de seus respectivos barramentos, a busca de uma nova instrução pode ocorrer simultaneamente ao acesso aos dados de uma instrução anterior, favorecendo o uso da técnica de *pipelining*.

**Pipelining**

O *pipelining* é uma técnica de paralelismo que consiste na sobreposição das etapas do ciclo de execução de diferentes instruções, permitindo iniciar o processamento de uma nova instrução antes que a anterior seja concluída.

| Etapa | Ciclo 1 | Ciclo 2 | Ciclo 3 | Ciclo 4 | Ciclo 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Busca** | I1 | I2 | I3 | | |
| **Decodificação** | | I1 | I2 | I3 | |
| **Execução** | | | I1 | I2 | I3 |

*Exemplo de ciclo de execução de instruções na arquitetura Harvard*

Neste exemplo, durante o terceiro ciclo, a primeira instrução (I1) está sendo executada, enquanto a segunda (I2) está sendo decodificada e a terceira (I3) está sendo buscada na memória de instruções.

Essa técnica aumenta a quantidade de instruções processadas em determinado intervalo de tempo, proporcionando um melhor aproveitamento dos recursos do processador.

### Aplicações dos Modelos em Computadores Modernos

Os computadores modernos não seguem a aplicação de apenas um único modelo teórico, mas sim de uma combinação dos modelos apresentados, buscando a melhor relação entre custo, complexidade e desempenho.

Na organização dos computadores atuais, o sistema é composto por:

- **Processador (CPU):** Agrega em si a UC, a ULA e os registradores.
- **Memória Cache:** Componente interno da CPU. Possui memórias separadas para instruções e dados, permitindo acessos simultâneos e favorecendo o uso da técnica de *pipelining*.
- **Memória Principal (RAM):** Realiza o trabalho de armazenar os programas e os dados a serem processados.
- **Placa-Mãe (MB):** Componente que fornece as conexões (barramentos) para o sistema.


Este modelo é chamado de arquitetura híbrida, combinando características da arquitetura Harvard internamente no processador, por meio de memórias cache separadas, com características externas da arquitetura Von Neumann, por meio de uma memória principal compartilhada entre instruções e dados.

## Processadores Modernos
