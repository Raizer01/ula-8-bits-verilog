# ULA de 8 bits em Verilog

Projeto acadêmico de uma Unidade Lógica Aritmética (ULA) com operandos de 8 bits, desenvolvido em Verilog.

## Operações previstas

- Lógicas: AND, NAND, OR, NOR e XOR.
- Aritméticas: soma, subtração, multiplicação e divisão.
- Comparações: maior ou igual (GE), menor ou igual (LE) e igualdade (EQ).

## Organização dos arquivos

- `codigo/`: módulos Verilog e bancada de testes (`testbench_ULA.v`).
- `resultados/`: arquivo VCD e imagens das formas de onda das simulações.

## Arquivos Verilog

- `ula.v`: módulo principal e seleção da operação.
- `somador_sub.v`: módulo de soma e subtração.
- `multiplicador.v`: módulo multiplicador.
- `divisor.v`: módulo divisor.
- `comparador.v`: módulo comparador.
- `testbench_ULA.v`: bancada de testes.

## Como executar a simulação

É necessário ter o Icarus Verilog instalado. No terminal, entre na pasta `codigo/` e execute:

```bash
iverilog -g2012 -o tb_ula testbench_ULA.v
vvp tb_ula
```

O testbench gera o arquivo `tb_ULA.vcd` no diretório em que a simulação for executada. Para visualizar as formas de onda, abra esse arquivo com o GTKWave, caso esteja instalado:

```bash
gtkwave tb_ULA.vcd
```

## Resultados já registrados

A pasta `resultados/` contém o arquivo VCD fornecido com o projeto. As quatro capturas originais das simulações (somador/subtrator, multiplicador, divisor e comparador), em formato WEBP, estão no pacote ZIP do projeto e podem ser adicionadas a esta pasta pelo upload de arquivos do GitHub.

## Observação

Os arquivos Verilog foram incluídos sem alteração em relação aos arquivos fornecidos para organização do repositório. O testbench atual aplica os estímulos que estão descritos no próprio arquivo; portanto, a lista de operações previstas não significa, por si só, que todas elas já tenham sido exercitadas pela bancada.
