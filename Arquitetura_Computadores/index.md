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

## Modelos de Instruções

Na computação atual, basicamente dois modelos norteiam o construção dos conjuntos de instruções de processadores modernos, sendo eles CISC e RISC, com cada um tendo uma filosofia e abordagem diferentes para trabalhar e desenvolver as instruções da CPU.

### CISC (Complex Instruction Set Computer)

A arquitetura CISC se baseia no conceito de instruções complexas capazes de executar múltiplas operações em uma única instrução.

Esse modelo surgiu para atender principalmente a uma restrição de sua época, que era a baixa capacidade de armazenamento na memória principal, o que forçava a redução da quantidade de instruções armazenadas, visando economizar memória à custa de processamento.

Neste modelo, a decodificação da instrução pela UC tende a ser mais demorada devido à complexidade do conjunto de instruções e ao tamanho variável (em bits) das instruções, exigindo a identificação de seu comprimento, da operação a ser realizada e dos operandos envolvidos, tornando, assim, essa etapa mais complexa.

Em microarquiteturas modernas, as instruções x86 são convertidas internamente em micro-operações mais simples, visando aumentar a velocidade de execução.

``` Assembly
; Opção A: Ultra-enxuta (2 instruções — faz num1 = num1 + num2)
mov eax, [num2]    ; 1. Carrega num2 da memória para EAX
add [num1], eax    ; 2. Lê num1 da RAM, soma com EAX e grava na RAM numa só instrução

; Opção B: Preservando ambos os operandos (3 instruções — faz res = num1 + num2)
mov eax, [num1]    ; 1. Carrega num1 da memória para EAX
add eax, [num2]    ; 2. Lê num2 da RAM e soma diretamente ao EAX
mov [res], eax     ; 3. Salva o resultado na memória
```

*Exemplo de código Assembly CISC (x86)*

O maior exemplo da arquitetura CISC nos dias de hoje são os processadores x86-64.

### RISC (Reduced Instruction Set Computer)

A arquitetura RISC se baseia no conceito de instruções simples, capazes de executar, cada uma, uma única operação, favorecendo o processamento contínuo de instruções. Além disso, as instruções nesse modelo possuem tamanho fixo em bits, o que simplifica a decodificação pela UC, dispensando a necessidade de identificar individualmente o comprimento de cada instrução.

Este modelo traz benefícios ao ciclo de execução devido à maior simplicidade das operações, podendo favorecer o IPC do processador e reduzir o tempo de decodificação devido ao tamanho fixo das instruções, que fornece maior previsibilidade. Outro ponto positivo deste modelo é o favorecimento do *pipelining*, devido à simplicidade e à regularidade das instruções.

Outra característica deste modelo é a utilização de instruções específicas para o acesso à memória (`Load/Store`). Diferentemente do modelo CISC, que permite incorporar o acesso à memória em uma instrução aritmética, o modelo RISC utiliza instruções de carregamento (`Load`) para transferir dados da memória para os registradores e instruções de armazenamento (`Store`) para realizar o processo inverso. Dessa forma, as operações aritméticas não acessam diretamente os operandos na memória.

Um ponto de atenção é que pode ser necessário utilizar múltiplas instruções para realizar uma mesma operação que um processador CISC poderia realizar com menos instruções.

```asm
lw   t0, num1      # Carrega num1 da memória para t0
lw   t1, num2      # Carrega num2 da memória para t1
add  t2, t0, t1    # Soma os valores e guarda o resultado em t2
sw   t2, res, t3   # Armazena o resultado na memória
```

*Exemplo de código Assembly RISC (RISC-V)*

O maior exemplo da arquitetura RISC nos dias de hoje são os processadores ARM.

## Conjuntos de Instruções (ISA)

A ISA (Instruction Set Architecture) é o conjunto de instruções que o processador é capaz de compreender, fornecendo uma arquitetura geral de instruções ("comandos") que podem ser utilizadas para desenvolver softwares e processadores.

Processadores que possuem a mesma arquitetura são capazes de compreender as mesmas instruções, mantendo a compatibilidade entre si, exceto nos casos em que um dos processadores não oferece suporte às extensões utilizadas.

### x86 (1978)

A arquitetura x86 é uma família de conjuntos de instruções baseada no modelo CISC, desenvolvida pela Intel em 1978, com o lançamento do processador Intel 8086.

Sua nomenclatura deriva da terminação numérica dos primeiros processadores dessa família Intel, como o 8086, 80186, 80286, 80386 e 80486.

**Evolução da arquitetura x86**

A arquitetura x86 passou por evoluções ao longo do tempo, modificando-se para trabalhar com registradores maiores, iniciando com o Intel 8086 de 16 bits, passando pelo Intel 80386 de 32 bits, até chegar ao padrão atual de 64 bits.

| Arquitetura | Ano | Processador de referência | Bits |
| :--- | :---: | :---: | :---: |
| x86 original | 1978 | Intel 8086 | 16 |
| IA-32 (x86-32) | 1985 | Intel 80386 | 32 |
| x86-64 (AMD64) | 2003 | AMD Opteron | 64 |

*Tabela de evolução da arquitetura*

**Características da arquitetura x86**

- **Instruções complexas:** É baseada na arquitetura CISC, seguindo o padrão de instruções complexas.
- **Tamanho variável das instruções:** As instruções possuem tamanhos variáveis em bits.
- **Acesso à memória:** Permite instruções que operam diretamente com valores na memória.
- **Registradores:** Possui um conjunto de registradores para dados, controle e endereços.
- **Extensões do conjunto de instruções:** Permite a incorporação de novas instruções na forma de extensões, sem comprometer o conjunto central.

**Retrocompatibilidade**

Uma das características centrais da arquitetura x86 é a retrocompatibilidade. Os processadores x86-64 são capazes de executar instruções desenvolvidas para o x86 original, sem necessariamente serem capazes de executar softwares desenvolvidos para versões anteriores da arquitetura, como a de 16 bits. Isso acontece porque não só o processador deve ser capaz de executar essas instruções, como também o próprio sistema operacional (ambiente de execução) deve permitir a execução desses softwares.

**Aplicações**

A arquitetura x86 é amplamente adotada em dispositivos modernos, como desktops, servidores e workstations, enquanto outras arquiteturas predominam em dispositivos móveis e de baixo consumo.

### ARM (1985)

A arquitetura ARM (Advanced RISC Machines) foi desenvolvida pela Acorn Computers, implementando a filosofia RISC. Seu primeiro chip foi desenvolvido em 1985, chamado ARM1, cuja sigla significava "Acorn RISC Machine", denominação que posteriormente seria modificada para a que conhecemos hoje.

**Evolução da arquitetura ARM**

A arquitetura ARM surgiu com registradores de 32 bits, evoluindo até o padrão de 64 bits, presente originalmente na ARMv8-A, que se tornaria a base para os processadores modernos presentes em muitos sistemas embarcados.

| Arquitetura | Ano da arquitetura | Processador de referência | Bits |
| :---: | :---: | :---: | :---: |
| ARMv1 | 1985 | ARM1 | 32 |
| ARMv7-A | 2005 | Cortex-A8 | 32 |
| ARMv8-A | 2011 | Cortex-A53 | 32/64 |
| ARMv9-A | 2021 | Cortex-X2 | 64 |

*Tabela de evolução da arquitetura*

**Características da arquitetura ARM**

- **Instruções simples:** É baseada na arquitetura RISC, seguindo o princípio de instruções simples.
- **Tamanho das instruções:** No modelo clássico, utiliza instruções de tamanho fixo de 32 bits.
- **Acesso à memória:** Segue o modelo de implementação Load/Store, que limita as operações aritméticas e lógicas apenas aos dados que estão nos registradores. Para a realização dessas operações, os dados são carregados nos registradores (Load), e o resultado é posteriormente armazenado na memória (Store).
- **Registradores:** Possui modelos com registradores de 32 ou 64 bits, permitindo, quando disponível, operar com dados de 64 bits enquanto executa instruções de tamanho fixo de 32 bits.
- **Extensões do conjunto de instruções:** Permite a incorporação de novas instruções na forma de extensões, como as destinadas à criptografia.

**Conjuntos de instruções**

A arquitetura ARM possui diferentes conjuntos de instruções, desenvolvidos ao longo de sua evolução:

| Conjunto de instruções | Tamanho das instruções | Registradores |
| :---: | :---: | :---: |
| A32 (ARM) | 32 bits | 32 bits |
| T32 (Thumb) | 16 ou 32 bits | 32 bits |
| A64 | 32 bits | 64 bits |

*Tabela de conjuntos de instruções*

Devemos distinguir o tamanho das instruções do tamanho dos registradores. Um processador que possui instruções de 32 bits pode trabalhar com dados de 64 bits, desde que os registradores comportem as operações.

**Perfis da arquitetura ARM**

A arquitetura ARM é dividida em três perfis, destinados a atender diferentes necessidades computacionais:

- **A (Application):** Focado em dispositivos de propósito geral, como computadores, servidores e smartphones.
- **R (Real-Time):** Focado em sistemas que operam em tempo real, como drones e equipamentos médicos.
- **M (Microcontroller):** Focado em sistemas embarcados e microcontroladores, visando à eficiência e ao baixo consumo.

**Retrocompatibilidade**

A arquitetura ARM possui mecanismos de retrocompatibilidade entre suas diferentes gerações. A arquitetura ARMv8-A, por exemplo, introduziu um conjunto de instruções para operações de 64 bits, preservando também o suporte aos conjuntos de instruções de 32 bits.

Entretanto, diferentemente do que ocorre tradicionalmente na arquitetura x86, nem todos os processadores ARM de 64 bits oferecem suporte à execução de programas desenvolvidos para a arquitetura de 32 bits.

Dessa forma, a retrocompatibilidade depende tanto dos conjuntos de instruções implementados pelo processador quanto do ambiente de execução fornecido pelo sistema operacional.

**Aplicações**

A arquitetura ARM é amplamente adotada em dispositivos de baixo consumo energético, dispositivos móveis, microcontroladores e sistemas embarcados, estando também presente em desktops, workstations, notebooks e servidores.

## Processadores Modernos
### Estrutura e Funcionamento
### Processadores de 32 e 64 Bits
### Núcleos e Threads
### Clock
### Microarquitetura
### IPC
### Soquetes de Processadores