# 🧮 Trabalho 1 — ULA (Unidade Lógica e Aritmética)

## 📘 Descrição Geral
Este trabalho tem como objetivo desenvolver uma **ULA de 32 bits** no **Logisim Evolution**, capaz de realizar operações aritméticas e lógicas básicas.  
A ULA foi projetada para receber dois operandos de 32 bits (`A` e `B`) e um sinal de controle de 4 bits (`AluOP`) que define qual operação será executada.

---

## ⚙️ Funcionalidades Implementadas

| **AluOP** | **Mnemônico** | **Resultado** | **Descrição** |
|:----------:|:--------------|:---------------|:---------------|
| `0000` | `add` | A + B | Addition |
| `0010` | `sub` | A - B | Subtraction |
| `0100` | `and` | A and B | Bitwise AND |
| `0101` | `or`  | A or B | Bitwise OR |
| `0110` | `xor` | A xor B | Bitwise XOR |
| `0111` | `nor` | A nor B | Bitwise NOR |
| `1010` | `slt` | A < B com sinal | Set on Less Than |
| **Outros** | — | Don’t Care | — |

---

## 🧩 Estrutura do Circuito
- **Entradas:**
  - `A` (32 bits)
  - `B` (32 bits)
  - `AluOP` (4 bits)

- **Saída:**
  - `RESULTED` (32 bits), resultado da operação
  - `tudo_zer_cont` e `tudo_zer_logic` (1 bit cada), saídas de indicação de zero

---

## 🧠 Lógica do Projeto
- As operações lógicas (AND, OR, XOR, NOR) são realizadas bit a bit.
- As operações aritméticas (ADD, SUB) utilizam somadores e inversores para suportar subtração por complemento de dois.
- A operação `SLT` retorna `1` se `A < B`, caso contrário `0`.

---

## 🧰 Ferramentas Utilizadas
- **Logisim Evolution** (versão recomendada: 3.8.0 ou superior)
- **Sistema de simulação digital** com barramentos e multiplexadores para seleção de operação.

---

O [arquivo do circuito](trabalho_logica.circ) abre no circuito principal `ULA`.

## Verificação com sinal

Na pasta trabalho1_ula, use `java -jar logisim-evolution-3.9.0-all.jar --test-vector ULA vetores.txt trabalho_logica.circ`. A tabela verifica duas operações de controle e oito comparações de inteiros em complemento de dois. O menor inteiro de 32 bits deve ser menor que 1. A subtração de 1 desse valor produz 0x7fffffff por overflow, portanto observar apenas o sinal da diferença é insuficiente.

O teste inicial falhou em três dos dez vetores, inclusive −1 contra 0. No subcircuito stl, o comparador interpreta os operandos em complemento de dois e envia a saída menor que para um extensor com zeros. Os pinos externos mantêm suas posições e larguras.
