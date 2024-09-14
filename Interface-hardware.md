| Connector| Pin number | Pin name | arduino name | STM32 pin | Function | Robot |
| -------- | ------- | -------- | ------- | -------- | ------- |------- |
| CN2  | 1 | E5V | | - |
|  | 2 | IOREF | | - |
|  | 3 | NRST | STM_NRST | NRST | Reset |
|  | 4 |  |  | - |  |
|  | 5 |  |  | - | 
|  | 6 | GND | - |  | 
|  | 7 | GND | - |  | 
|  | 8 | VIN | - |  | Power Input
| CN4 | 1 | A0 | A0 | PC5 |  | 
| | 2 | A1 | A1 | PC4 | 
| | 3 | A2 | A2 | PC3 | 
| | 4 | A3 | A3 | PC2 | 
| | 5 | A4 | A4 | PC1 | 
| | 6 | A5 | A5 | PC0 | 
| CN1| 10 | | D15 | PB8 | I2C1_SCL 
|  | 9 | | D14 | PB9 | I2C1_SDA
|  | 8 | AVDD |  |  |
| | 7 | GND |  |  |
| | 6 | | D13 | PA5 |
| | 5 | | D12 | PA6 |
| | 4 | | D11 | PA7 |
| | 3 | | D10 | PA2 | TIM2_CH3 | PWM moteur?
| | 2 | | D9 | PA15 | TIM2_CH1 | PWM moteur?
| | 1 | | D8 | PB2 | output | sens moteur?
| CN3| 8 | | D7 | PA4 | output | sens moteur?
| | 7 | | D6 | PB1 |
| | 6 | | D5 | PB4 |
| | 5 | | D4 | PA3 | TIM5_CH4 | encoder1 moteur?
| | 4 | | D3 | PB0 |
| | 3 | | D2 | PD14 |
| | 2 | TX / D1 | ARD.D1-UART4_TX | PA0 | UART4_TX
| | 1 | RX / D0 | ARD.D1-UART4_RX | PA1 | UART4_RX

up/down counting only in 1 2 3 4 5 8  

| Pin | TIM1 | TIM2 | TIM3 | TIM4 | TIM5 | *TIM6* | *TIM7* | TIM8 | *TIM15* | *TIM16* | *TIM17* | *LPTIM1* | *LPTIM2* |
| -------- | ------- | -------- | ------- | -------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| PC5 ||||||||||||||
| PC4 ||||||||||||||
| PC3 ||||||||||||LPTIM1_ETR|LPTIM2_ETR|
| PC2 ||||||||||||LPTIM1_IN2||
| PC1 ||||||||||||LPTIM1_OUT||
| PC0 ||||||||||||LPTIM1_IN1|LPTIM2_IN1|
| PB8 ||||TIM4_CH3||||||TIM16_CH1||||
| PB9 ||||TIM4_CH4|||||||TIM17_CH1|||
| PA5 ||TIM2_CTIM1_H1 ETR||||||TIM8_CH1N|||||LPTIM2_ETR|
| PA6 |TIM1_BKIN BKIN_COMP2||TIM3_CH1|||||TIM8_BKIN BKIN_COMP2||TIM16_CH1
| PA7 |
| PA2 |
| PA15 |
| PB2 |
| PA4 |
| PB1 |
| PB4 |
| PA3 |
| PB0 |
| PD14 |
| PA0 |
| PA1 |||||||||||||