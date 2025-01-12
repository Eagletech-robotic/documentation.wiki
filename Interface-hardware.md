# LAYOUT

![PCB](https://github.com/user-attachments/assets/fa2bfd56-6453-4595-8391-e8160d934f52)

![connecteur arduino](https://github.com/user-attachments/assets/8367c0ba-8690-493b-a166-bd9cba201a74)
![connecteur CN9](https://github.com/user-attachments/assets/c1374021-b5e7-4509-b098-43af48b914ac)
![PMOD CN10](https://github.com/user-attachments/assets/c7fd50ba-7170-4f94-adb2-d25217f42001)

# Connecteur PINOUT

| Connector| Pin number | Pin name | arduino name | STM32 pin | STM32 Function | Robot SW | 
| -------- | -------    | -------- | -------      | --------  |  -------       | -------  |
| CN2      | 1          | E5V      |              | -         |                |          |
|          | 2          | IOREF    |              | -         |
|          | 3          | NRST     | STM_NRST     | NRST      | Reset          |
|          | 4          |          |              | -         |                |
|          | 5          |          |              | -         |                |          |   
|          | 6          | GND      | -            |           |                |          |
|          | 7          | GND      | -            |           |                |          |
|          | 8          | VIN      | -            |           | Power Input
| CN4      | 1          | A0       | A0-ADC       | PC5       | ADC/**UART3_RX**|          |
|          | 2          | A1       | A1-ADC       | PC4       | ADC/**UART3_TX**|          | 
|          | 3          | A2       | A2-ADC       | PC3       | ADC            |     jack?|
|          | 4          | A3       | A3-ADC       | PC2       | ADC            |          |
|          | 5          | A4       | A4-ADC       | PC1       | ADC/**LPUART1_TX** |          |
|          | 6          | A5       | A5-ADC       | PC0       | ADC/**LPUART1_RX** |          |
| CN1      | 10         |          | D15-I2C1_SCL | PB8       | I2C1_SCL       |          |
|          | 9          |          | D14-I2C1_SDA | PB9       | I2C1_SDA       |          |
|          | 8          | AVDD     |              |           |                |          |
|          | 7          | GND      |              |           |                |          |
|          | 6          |          | D13          | PA5       | ADC/DAC        |          |
|          | 5          |          | D12          | PA6       | TIM3_CH1       | encoder2_1
|          | 4          |          | D11          | PA7       | TIM3_CH2       | encoder2_2
|          | 3          |          | D10          | PA2       | TIM2_CH3       | PWM2
|          | 2          |          | D9           | PA15      | TIM2_CH1       | PWM1
|          | 1          |          | D8           | PB2       | output         | sens moteur1
| CN3      | 8          |          | D7           | PA4       | output         | sens moteur2
|          | 7          |          | D6           | PB1       |                |          |
|          | 6          |          | D5           | PB4       |                |          |
|          | 5          |          | D4           | PA3       | USART2_RX      |          |
|          | 4          |          | D3           | PB0       | ADC            |          |
|          | 3          |          | D2           | PD14      |                |          |
|          | 2          | TX / D1  |ARD.D1-UART4_TX| PA0      | TIM5_CH1       | encoder1_1
|          | 1          | RX / D0  |ARD.D1-UART4_RX| PA1      | TIM5_CH2       | encoder1_2
| CN9 USB  | 1          | PA9      | -            | PA9       | **USART1_TX**  |
|          | 2          | PA11     | -            | PA11      | USART1_CTS / TIM1_CH4
|          | 3          | PA12     | -            | PA12      | USART1_RTS/DE  |
|          | 4          | PA10     | -            | PA10      | **USART1_RX**  |
|          | 5          | GND      | -            |           |                |
| CN10 PMOD| 1          | PD3/PD5  | -            |           |SPI2_MISO/UART2_TX         |
|          | 2          | PD5/PD4  | -            |           |**UART2_TX**/analog            | 
|          | 3          | PD6/PD3  | -            |           |**UART2_RX**/analog
|          | 4          | PD4/PD1  | -            |           |analog/analog
|          | 5          | GND      | -            ||
|          | 6          | 3.3V     | -            ||
|          | 7          | PD2      | -            |           |**UART5_RX**
|          | 8          | PD0      | -            |           |analog
|          | 9          | (NC)     | -            ||
|          | 10         | (NC)     | -            ||
|          | 11         | GND      | -            ||
|          | 12         | 3.3V     | -            ||

| Connector| Pin number | Pin name | arduino name | STM32 pin | Function v0| Robot v0| Function v1| Robot v1| Function v2| Robot v2| 
| -------- | -------    | -------- | -------      | --------  | -------    | ------- | -------    | ------- | -------    | ------- |
| CN2      | 1          | E5V      |              | -         |
|          | 2          | IOREF    |              | -         |
|          | 3          | NRST     | STM_NRST     | NRST      | Reset      |
|          | 4          |          |              | -         |            |
|          | 5          |          |              | -         | 
|          | 6          | GND      | - |  | 
|          | 7          | GND      | - |  | 
|          | 8          | VIN      | - |  | Power Input
| CN4 | 1 | A0 | A0-ADC | PC5      |  || input | jack| input | jack
| | 2 | A1 | A1-ADC | PC4 | 
| | 3 | A2 | A2-ADC | PC3 | 
| | 4 | A3 | A3-ADC | PC2 | 
| | 5 | A4 | A4-ADC | PC1 | 
| | 6 | A5 | A5-ADC | PC0 | 
| CN1| 10 | | D15-I2C1_SCL | PB8 | I2C1_SCL 
|  | 9 | | D14-I2C1_SDA | PB9 | I2C1_SDA
|  | 8 | AVDD |  |  |
| | 7 | GND |  |  |
| | 6 | | D13 | PA5 | | |
| | 5 | | D12 | PA6 | | | TIM16_CH1 | PWM1 | TIM3_CH1 | encoder2_1
| | 4 | | D11 | PA7 | | | TIM17_CH1 | PWM2 | TIM3_CH2 | encoder2_2
| | 3 | | D10 | PA2 | TIM2_CH3 | PWM moteur? | TIM5_CH3 | encoder1_1 | TIM2_CH3 | PWM2
| | 2 | | D9 | PA15 | TIM2_CH1 | PWM moteur? ||| TIM2_CH1 | PWM1
| | 1 | | D8 | PB2 | output | sens moteur? | output | sens moteur1 | output | sens moteur1
| CN3| 8 | | D7 | PA4 | output | sens moteur? | output | sens moteur2 | output | sens moteur2
| | 7 | | D6 | PB1 | | | TIM3_CH4 | encoder2_2
| | 6 | | D5 | PB4 |
| | 5 | | D4 | PA3 |  |  | TIM5_CH4 | encoder1_2
| | 4 | | D3 | PB0 |  |  | TIM3_CH3 | encoder2_1
| | 3 | | D2 | PD14 |
| | 2 | TX / D1 | ARD.D1-UART4_TX | PA0 | UART4_TX |||| TIM5_CH1 | encoder1_1
|           | 1 | RX / D0 | ARD.D1-UART4_RX | PA1 | UART4_RX |||| TIM5_CH2 | encoder1_2
| CN9       | 1  | PA9 | TX1
| µUSB AB   | 2  | PA11
|           | 3  | PA12
|           | 4  | PA10 | RX1
|           | 5  | GND
| CN10 PMOD | 1  | (UART2)

# TIMER 
up/down counting only in 1 2 3 4 5 8 on channel 1&2

| Pin | TIM1 | TIM2 | TIM3 | TIM4 | TIM5 | TIM8 | *TIM15* | *TIM16* | *TIM17* | *LPTIM1* | *LPTIM2* |
| -------- | -------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| PC5 ||||||||||||||
| PC4 ||||||||||||||
| PC3 ||||||||||LPTIM1_ETR|LPTIM2_ETR|
| PC2 ||||||||||LPTIM1_IN2||
| PC1 ||||||||||LPTIM1_OUT||
| PC0 ||||||||||LPTIM1_IN1|LPTIM2_IN1|
| PB8 ||||TIM4_CH3||||TIM16_CH1||||
| PB9 ||||TIM4_CH4|||||TIM17_CH1|||
| PA5 ||**TIM2_CH1** ETR||||TIM8_CH1N|||||LPTIM2_ETR|
| PA6 |TIM1_BKIN BKIN_COMP2||**TIM3_CH1**|||TIM8_BKIN BKIN_COMP2||TIM16_CH1
| PA7 |TIM1_CH1N||**TIM3_CH2**|||TIM8_CH1N|||TIM17_CH1|
| PA2 ||TIM2_CH3|||TIM5_CH3||TIM15_CH1|
| PA15 ||**TIM2_CH1** ETR|
| PB2 ||||||||||LPTIM1_OUT||
| PA4 |||||||||||LPTIM2_OUT|
| PB1 |TIM1_CH3N||TIM3_CH4|||TIM8_CH3N|
| PB4 |||**TIM3_CH1**||||||TIM17_BKIN|
| PA3 ||TIM2_CH4|||TIM5_CH4||TIM15_CH2|
| PB0 |TIM1_CH2N||TIM3_CH3|||TIM8_CH2N|
| PD14 ||||TIM4_CH3|
| PA0 ||TIM2_ETR|||**TIM5_CH1**|TIM8_ETR|
| PA1 ||**TIM2_CH2**|||**TIM5_CH2**||TIM15_CH1N||||