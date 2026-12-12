# Testes do MicroEdu-8

Registro do que foi testado, como foi testado e o resultado. Os testes foram
feitos em simulação e na placa DE1-SoC (Cyclone V 5CSEMA5F31C6).

## 1. Ambiente

| Item | Detalhe |
|---|---|
| Placa | DE1-SoC (5CSEMA5F31C6) |
| Ferramenta | Quartus Prime Lite Edition 20.1 |
| Gravação | `output_files/microedu8_top.sof`, via Programmer (JTAG, DE-SoC [USB-1]) |
| Simulação | simulador web da disciplina e testbench em Verilog |
| Testes na placa | 27/11/2026 e 11/12/2026 |

Configuração das chaves nos testes: **SW9 e SW8 ligadas** (execução
automática rápida), exceto no teste P10 (passo a passo). KEY1 é o reset e
KEY2 é o ENTER.

## 2. Compilação (Quartus)

| Item | Resultado |
|---|---|
| Erros | 0 |
| Avisos | 14 (sem arquivo `.sdc`, restrições de tempo não definidas) |
| Lógica usada | 755 ALMs de 32.070 (2%) |
| Registradores | 1.187 |
| Pinos | 53 de 457 (12%) |
| Memória em blocos | 0 bits |

Os avisos de temporização aparecem porque o projeto não define restrições de
clock. Não afetaram o funcionamento na placa.

## 3. Testes em simulação

| # | Teste | Resultado esperado | Situação |
|---|---|---|---|
| S1 | Boot após reset | `b0` e depois o menu `F0` | OK |
| S2 | Soma pelo menu (3 + 4) | `A1`, `A2` e resultado `07` | OK |
| S3 | ENTER no resultado | volta ao menu `F0` | OK |
| S4 | Assinatura da imagem inválida | mostra `EE` e para | OK |
| S5 | Tamanho da imagem igual a zero | mostra `EE` e para | OK |
| S6 | Limite entre ROM e RAM (endereço 98) | leitura na ROM abaixo, RAM acima | OK |

Observação: no simulador da disciplina, é preciso segurar KEY2 por cerca de
1 segundo para o ENTER ser reconhecido.

## 4. Testes na placa

| # | Teste | Procedimento | Resultado esperado | Situação |
|---|---|---|---|---|
| P1 | Gravação | Programmer, Start | progresso 100% (Successful) | OK |
| P2 | Boot | SW9 e SW8 ligadas, KEY1 e esperar cerca de 11 s | `b0` e depois `F0` | OK |
| P3 | Soma | `F0`, chaves = 1, KEY2; 1º número = 3, KEY2; 2º número = 4, KEY2 | `A1`, `A2` e `07` | OK |
| P4 | Subtração | `F0`, chaves = 2, KEY2; 5, KEY2; 3, KEY2 | `02` | OK |
| P5 | Resultado negativo | subtração 3 − 5 | `FE` (complemento de dois) | OK |
| P6 | Volta ao menu | KEY2 no resultado | `F0` | OK |
| P7 | Reset | KEY1 com a máquina em uso | passa por `b0` e volta a `F0` | OK |
| P8 | Mudança ao vivo | trocar a constante do menu de `F0` para `C0` no Verilog, compilar, gravar e dar reset | menu mostra `C0` | OK (27/11 e 11/12) |
| P9 | Restaurar | voltar a constante para `F0`, compilar e gravar | menu mostra `F0` | OK |
| P10 | Reset passo a passo | todas as chaves para baixo, KEY1 e KEY0 aperto a aperto | `B0` em HEX1:HEX0 após 4 apertos e em HEX3:HEX2 após mais 4 | OK |
| P11 | Estouro na soma | FF + 01 | `00` | OK |
| P12 | Estouro na subtração | 00 − 01 | `FF` | OK |
| P13 | Reset no meio de uma conta | parar em `A2` e apertar KEY1 | `b0` e depois `F0` | OK |
| P14 | Ligar do zero | desligar e religar a placa, regravar o `.sof` | `F0` após o reset | OK |
| P15 | Reprodutibilidade | baixar o ZIP do GitHub em pasta nova e seguir o README | projeto compila e o `F0` aparece | OK |

Os testes de 27/11 foram gravados em vídeo.

## 5. Medidas

- Cada instrução curta (`LDI`, `OUT`) leva **4 passos** de clock: T0 (PC → MAR),
  T1 (opcode → IR e PC avança), T2 (PC → MAR) e T3 (execução).
- Boot: cerca de 11 s até o menu, com SW9 e SW8 ligadas.
- Modo automático: 2 passos por segundo; com SW8, cerca de 500 passos por
  segundo.

## 6. Problemas encontrados

| Problema | Causa | Solução |
|---|---|---|
| A máquina parece travada em `A2` depois do ENTER | SW8 e SW9 foram desligadas junto com as outras chaves, e o clock automático parou | manter SW9 e SW8 sempre ligadas durante o uso |
| ENTER não é reconhecido no simulador | o simulador precisa de um toque longo | segurar KEY2 por cerca de 1 s |
| Os displays mudam sozinhos no modo passo a passo | alguma chave de execução automática (SW8 ou SW9) estava ligada | colocar todas as chaves para baixo antes do reset |
| README antigo difícil de seguir | passos curtos demais para o assistente do Quartus | README reescrito com cada tela do assistente (teste P15) |

## 7. Evidências

Os prints do Quartus estão na pasta `docs/imagens`:

- `pin_planner_chip.png` e `pin_planner_tabela_*.png`: alocação de pinos;
- `flow_summary.png`: resumo da compilação;
- `rtl_viewer.png`: diagrama do circuito sintetizado.

## 8. Como repetir os testes

1. Compile o projeto no Quartus conforme o README e grave o `.sof`.
2. Ligue SW9 e SW8, aperte KEY1 e espere o `F0`.
3. Execute os testes P3 a P7 e P11 a P13 da tabela da seção 4.

## 9. Ainda por testar

- Provocar o `EE` na placa (troca da assinatura `5A` do bootloader).
