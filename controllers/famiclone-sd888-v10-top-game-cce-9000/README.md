# Famiclone Controller Adaptation – SD-888 v10
### Top Game CCE 9000 Compatibility Project

**Project:** 001  
**Category:** Controller Modification / Hardware Adaptation  
**Original hardware:** Famiclone controller – SD-888 v10 PCB  
**Target console:** Top Game CCE 9000 (dual cartridge system)  
**Status:** Tested and working  
**Documentation:** Work in progress

---

## 🇧🇷 Português

### 1. Apresentação

Este projeto documenta a adaptação de um controle de Famiclone equipado com uma placa SD-888 v10 para funcionar no console brasileiro Top Game CCE 9000.

O objetivo foi identificar os sinais elétricos do controle e estabelecer a correspondência correta entre os cinco sinais necessários para seu funcionamento.

### 2. Hardware original

- Controle de Famiclone.
- Placa identificada como SD-888 v10.
- Circuito integrado principal encapsulado em resina (COB).
- Interface de conexão com cinco sinais.

### 3. Pinagem funcional identificada

Após testes e diferentes combinações de ligação, foi encontrada a seguinte configuração funcional:

| Pino | Sinal | Descrição |
|---|---|---|
| 1 | VCC | Alimentação positiva |
| 2 | GND | Terra |
| 3 | LATCH | Sincronização dos dados |
| 4 | CLOCK | Pulso de sincronização |
| 5 | DATA | Transmissão dos comandos |

**Configuração final confirmada:**

`VCC → GND → LATCH → CLOCK → DATA`

A configuração foi testada e o controle funcionou corretamente no Top Game CCE 9000.

### 4. Processo de desenvolvimento

A adaptação envolveu:

1. Identificação da placa eletrônica original.
2. Inspeção dos pontos de soldagem.
3. Investigação da correspondência dos sinais.
4. Testes de diferentes combinações de ligação.
5. Identificação da sequência funcional.
6. Teste final no console.

Algumas combinações iniciais não funcionaram corretamente, incluindo uma configuração que provocava acionamento contínuo do botão Select.

A sequência final resolveu o problema.

### 5. Documentação fotográfica

*Photographic documentation pending.*

Serão adicionadas fotografias de:

- Placa original SD-888 v10.
- Circuito eletrônico e encapsulamento COB.
- Pontos de soldagem.
- Identificação dos fios.
- Modificação concluída.
- Conector e orientação dos pinos.
- Teste de funcionamento no console.

### 6. Observações

Esta documentação descreve uma adaptação específica, validada no conjunto de hardware utilizado neste projeto.

A pinagem não deve ser considerada universal para todos os controles NES ou Famiclone.

Antes de reproduzir a modificação, confirme a orientação física do conector e as tensões de alimentação.

---

## 🇺🇸 English

### 1. Overview

This project documents the adaptation of a Famiclone controller equipped with an SD-888 v10 PCB to work with the Brazilian Top Game CCE 9000 console.

The objective was to identify the controller's electrical signals and establish the correct wiring configuration for the five required connections.

### 2. Original hardware

- Famiclone controller.
- SD-888 v10 PCB.
- Main circuit encapsulated in epoxy resin (COB).
- Five-signal controller interface.

### 3. Verified working pinout

After testing different wiring combinations, the following configuration was identified as functional:

| Pin | Signal | Description |
|---|---|---|
| 1 | VCC | Positive power supply |
| 2 | GND | Ground |
| 3 | LATCH | Data synchronization |
| 4 | CLOCK | Clock signal |
| 5 | DATA | Controller data transmission |

**Final verified configuration:**

`VCC → GND → LATCH → CLOCK → DATA`

This configuration was successfully tested with the Top Game CCE 9000.

### 4. Development process

The adaptation involved:

1. Identifying the original controller PCB.
2. Inspecting the soldering points.
3. Investigating the signal assignments.
4. Testing different wiring combinations.
5. Identifying the working pin configuration.
6. Performing a final test on the console.

Some initial wiring combinations did not work correctly. One configuration caused the Select button to behave as if it were continuously pressed.

The final wiring configuration resolved the issue.

### 5. Photographic documentation

*Photographic documentation pending.*

The following images will be added:

- Original SD-888 v10 PCB.
- Electronic circuit and COB encapsulation.
- Soldering points.
- Wire identification.
- Completed modification.
- Connector and pin orientation.
- Final test with the console.

### 6. Notes

This documentation describes a specific hardware adaptation successfully tested with the equipment used in this project.

This pinout should not be considered universal for all NES or Famiclone controllers.

Before reproducing the modification, verify the physical connector orientation and power supply voltage.

---

**Project documentation:** Retro Hardware Brasil  
**Repository:** https://github.com/Nestalgic/retro-hardware-brasil
