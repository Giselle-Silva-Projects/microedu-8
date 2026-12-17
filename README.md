# MicroEdu-8

Computador educacional de 8 bits, construído do zero em Verilog para a placa
**DE1-SoC** (Cyclone V 5CSEMA5F31C6), com **bootloader** próprio, **mini sistema
operacional com menu** e **assembler** em Python.

Projeto Garagem: "do bit ao jogo" — Pós-graduação em Computação Aplicada,
IFSP Guarulhos. Autora: Giselle Creuza Silva.

## Estado atual

| Parte | Situação |
|---|---|
| CPU (microcódigo, 17 instruções) | pronta, testada em simulação e na placa |
| Bootloader (ROM) | pronto, testado em simulação e na placa |
| Sistema com menu: soma e subtração | pronto, testado em simulação e na placa |
| Assembler (`montador.py`) | pronto |
| Teste na placa DE1-SoC | feito: boot, menu, soma, subtração, reset (ver `docs/testes.md`) |
| Mudança ao vivo de uma linha de código | testada (menu F0 → C0) |
| Programa de demonstração | calculadora (soma e subtração), funcionando |
| Artigo (resumo expandido) e slides | prontos; defesa e demonstração na Mostra Garagem (17/12) |

## Como funciona (visão geral)

1. Ao ligar, a CPU executa o **bootloader**, que está gravado na ROM.
2. O bootloader mostra `b0`, confere a assinatura `5A` da imagem do sistema,
   copia a imagem do "armazenamento" (ROM) para a RAM e pula para ela.
   Se a imagem for inválida, mostra `EE` e para.
3. O sistema mostra o menu (`F0`). Você escolhe a opção nas chaves e confirma
   com o botão ENTER:
   - opção `1`: soma de dois números;
   - opção `2`: subtração de dois números;
   - outra opção: volta ao menu.
4. A calculadora pede o 1º número (`A1`), o 2º número (`A2`) e mostra o
   resultado. ENTER volta ao menu. Na subtração, um resultado negativo aparece
   em complemento de dois (3 − 5 = `FE`).

A rotina `le_numero` (espera ENTER e lê as chaves) é usada pelo menu e pela
calculadora, e faz o papel de uma "chamada de sistema".

O boot leva cerca de 11 segundos na placa, com SW9 e SW8 ligadas.

## Entradas e saídas (DE1-SoC)

| Elemento | Função |
|---|---|
| KEY0 | dá um passo (um clock da CPU) |
| KEY1 | reset |
| KEY2 | ENTER (confirma o que está nas chaves) |
| SW0–SW7 | entrada de dados (instrução `IN`) |
| SW9 | 1 = executa sozinho; 0 = só por botão |
| SW8 | 1 = automático rápido (250x) |
| HEX3:HEX2 | registrador de saída (instrução `OUT`) |
| HEX1:HEX0 | acumulador A |
| LEDR0–7 | acumulador A em binário |
| LEDR8 | acende quando a CPU executou `HLT` |
| LEDR9 | muda a cada passo |

Para o uso normal, **SW9 e SW8 ficam sempre ligadas**.

## Esquemático (diagrama de blocos)

Como o projeto usa somente os elementos da própria DE1-SoC (sem placa de
circuito impresso própria), o esquemático é a ligação entre esses elementos e a
máquina dentro do FPGA:

```
 ENTRADAS (DE1-SoC)                FPGA                SAÍDAS (DE1-SoC)

 CLOCK_50 ------------>+---------------------------+--> HEX3:HEX2  (OUT)
 KEY0 (passo)  ------->|        MicroEdu-8         |--> HEX1:HEX0  (A)
 KEY1 (reset)  ------->|                           |--> LEDR0-7    (A em bin.)
 KEY2 (ENTER)  ------->|  CPU + ROM + RAM          |--> LEDR8      (HLT)
 SW0-SW7 (dados) ----->|  bootloader + menu        |--> LEDR9      (passo)
 SW8, SW9 (velocidade)>+---------------------------+
```

Os pinos usados estão em `hdl/pinos_de1soc.qsf` (53 sinais, padrão 3,3 V LVTTL).
Principais:

| Sinal | Pino |
|---|---|
| CLOCK_50 | AF14 |
| KEY0, KEY1, KEY2 | AA14, AA15, W15 |
| SW0–SW9 | AB12, AC12, AF9, AF10, AD11, AD12, AE11, AC9, AD10, AE12 |
| LEDR0–LEDR9 | V16, W16, V17, V18, W17, W19, Y19, W20, W21, Y21 |

Os pinos dos displays HEX0 a HEX3 estão no arquivo `.qsf`.

## Layout da placa FPGA

Como o projeto usa os elementos da própria placa DE1-SoC (sem PCB própria,
por orientação do professor), o layout é a alocação dos sinais do projeto nos
pinos do FPGA Cyclone V 5CSEMA5F31C6, gerada no Pin Planner do Quartus.

| Figura | O que mostra |
|---|---|
| ![Pin Planner: chip](docs/imagens/pin_planner_chip.png) | pinos do chip usados pelo projeto |
| ![Pin Planner: tabela 1](docs/imagens/pin_planner_tabela_1.png) | sinais e seus pinos (parte 1) |
| ![Pin Planner: tabela 2](docs/imagens/pin_planner_tabela_2.png) | sinais e seus pinos (parte
