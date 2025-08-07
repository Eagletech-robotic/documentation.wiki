
|   n   | Pin name | STM32 function | robot |
|-------|----------|----------|----------|
|   1   | VBAT     |||
|   2   | PC13     |
|   3   | PC14     |
|   4   | PC15     |
|   5   | PH0      |
|   6   | PH1      |
|   7   | NRST     |
|   8   | VSSA     |
|   9   | VDDA     |
|  10   | PA0      |TIM5_CH1|PWM1|
|  11   | PA1      |TIM5_CH2|PWM2|
|  12   | PA2      |
|  13   | PA3      |
|  14   | PA4      |
|  15   | PA5      |
|  16   | PA6      |TIM3_CH1|ENCODER1_1
|  17   | PA7      |TIM3_CH2|ENCODER1_2
|  18   | PC4      |
|  19   | PC5      |
|  20   | PB0      |
|  21   | PB1      |
|  22   | PB2      |
|  23   | VSS      |
|  24   | VDD      |
|  25   | PB10     |TIM2_CH3|SERV3|
|  26   | PB11     |TIM2_CH4|SERV4|
|  27   | PB12     |
|  28   | PB13     |
|  29   | PB14     |
|  30   | PB15     |
|  31   | PC6      |
|  32   | PC7      |
|  33   | PC8      |
|  34   | PC9      |
|  35   | PA8      |
|  36   | PA9      |
|  37   | PA10     |
|  38   | PA11     |
|  39   | PA12     |
|  40   | PA13     |
|  41   | PA14     |
|  42   | PA15     |TIM2_CH1|SERV1
|  43   | PC10     |
|  44   | PC11     |
|  45   | PC12     |
|  46   | VSS      |
|  47   | VDD      |
|  48   | PD2      |
|  49   | PB3      |TIM2_CH2|SERV2
|  50   | PB4      |
|  51   | PB5      |
|  52   | PB6      |TIM4_CH1|ENCODER2_1|
|  53   | PB7      |TIM4_CH2|ENCODER2_2|
|  54   | BOOT0    |
|  55   | PB8      |
|  56   | PB9      |
|  57   | VSS      |
|  58   | VDD      |
|  59   | PC0      |
|  60   | PC1      |
|  61   | PC2      |
|  62   | PC3      |
|  63   | VSSA     |
|  64   | VDDA     |


# Besoins

On a les 2 TOF (2 I2C), 4 servos (4 PWMs), la IMU (I2C), l'UART pour le modem, les 2 PWM + 2 sens pour les moteurs. L'ADC pour mesurer la tension de la batterie. bouton boot0 et reset.
Une led de statue ?

TIM2 et TIM5 sont 32 bits pour avoir des PWM précis.
TIM1 3 4 sont 16 bits avec quadrature.

PWM1 et PWM2 : TIM2
servo0 à 3 : TIM5

| Pin  | TIM1                       | TIM2                 | TIM3                 | TIM4                 | TIM5        | TIM8                       | *TIM15*             | *TIM16*              | *TIM17*              | *LPTIM1*            | *LPTIM2*            |
|------|---------------------------|----------------------|----------------------|----------------------|-------------|----------------------------|---------------------|----------------------|----------------------|---------------------|---------------------|
| PA0  |                           | CH1                  |                      |                      | **CH1**     | ETR                        | BKIN                |                      |                      |                     |                     |
| PA1  |                           | CH2                  |                      |                      | **CH2**     |                            | **CH1N**            |                      |                      |                     |                     |
| PA2  |                           | CH3                  |                      |                      | **CH3**     |                            | **CH1**             |                      |                      |                     |                     |
| PA3  |                           | CH4                  |                      |                      | **CH4**     |                            | **CH2**             |                      |                      |                     |                     |
| PA4  |                           |                      |                      |                      | **ETR**     |                            |                     |                      |                      | CH1                 |                     |
| PA5  | **CH1N**                  |                      |                      |                      |             | **CH1N**                   |                     |                      |                      |                     |                     |
| PA6  | **BKIN**                  |                      | **CH1**              |                      |             | **BKIN**                   |                     |                      |                      |                     |                     |
| PA7  | **CH1N**                  |                      | **CH2**              |                      |             | **CH1N**                   |                     |                      |                      |                     |                     |
| PA8  | **CH1**                   |                      |                      |                      |             | **BKIN2**                  |                     |                      |                      |                     |                     |
| PA9  | **CH2**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PA10 | **CH3**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PA11 | **CH4**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PA12 | **ETR**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PA15 |                           | CH1                  |                      |                      |             |                            |                     |                      |                      | **IN2**             |                     |
| PB0  | **CH2N**                  |                      | **CH3**              |                      |             | **CH2N**                   |                     |                      |                      | **CH1**             |                     |
| PB1  | **CH3N**                  |                      | **CH4**              |                      |             | **CH3N**                   |                     |                      |                      | **CH2**             |                     |
| PB2  |                           |                      |                      |                      |             | **CH4N**                   |                     |                      |                      | **CH1**             |                     |
| PB3  |                           | CH2                  |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PB4  |                           |                      | **CH1**              |                      |             |                            |                     | **BKIN**             |                      | **CH2**             | **CH1**             |
| PB5  |                           |                      | **CH2**              |                      |             |                            |                     |                      | **BKIN**             |                     | **CH1**             |
| PB6  |                           |                      |                      | **CH1**              |             |                            |                     | **CH1N**             |                      |                     |                     |
| PB7  |                           |                      |                      | **CH2**              |             |                            |                     |                      | **CH1N**             |                     |                     |
| PB8  |                           |                      |                      | **CH3**              |             |                            |                     | **CH1**              |                      |                     |                     |
| PB9  |                           |                      |                      | **CH4**              |             |                            |                     |                      | **CH1**              |                     |                     |
| PB10 |                           | **CH3**              |                      |                      |             |                            |                     |                      |                      | **CH1 / IN1**       | **IN1**             |
| PB11 |                           | **CH4**              |                      |                      |             |                            |                     |                      |                      |                     | **ETR**             |
| PB12 | **BKIN**                  |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PB13 | **CH1N**                  |                      |                      |                      |             |                            |                     |                      |                      | **IN1**             | **CH1**             |
| PB14 | **CH2N**                  |                      |                      |                      |             | **CH2N**                   |                     |                      |                      |                     |                     |
| PB15 | **CH3N**                  |                      |                      |                      |             | **CH3N**                   |                     |                      |                      |                     |                     |
| PC0  |                           |                      |                      |                      |             |                            |                     | **BKIN**             |                      |                     |                     |
| PC2  |                           |                      |                      | **CH4**              |             |                            |                     |                      | **CH1**              |                     |                     |
| PC4  |                           | **CH4**              |                      |                      |             |                            |                     |                      |                      |                     | **ETR**             |
| PC5  | **CH4N**                  |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PC6  |                           |                      | **CH1**              |                      |             | **CH1**                   |                     |                      |                      |                     |                     |
| PC7  |                           |                      | **CH2**              |                      |             | **CH2**                   |                     |                      |                      |                     |                     |
| PC8  |                           |                      | **CH3**              |                      |             | **CH3**                   |                     |                      |                      |                     |                     |
| PC9  |                           |                      | **CH4**              |                      |             | **CH4**                   |                     |                      |                      |                     |                     |
| PD2  |                           |                      | **ETR**              |                      |             |                            |                     | **BKIN**             |                      |                     |                     |
| PD12 |                           |                      |                      | **CH1**              |             |                            |                     |                      |                      | **IN1**             | **IN1**             |
| PD13 |                           |                      |                      | **CH2**              |             |                            |                     |                      |                      | **CH1**             | **CH1**             |
| PD14 |                           |                      |                      | **CH3**              |             |                            |                     |                      |                      |                     |                     |
| PD15 |                           |                      |                      | **CH4**              |             |                            |                     |                      |                      |                     |                     |
| PE0  |                           |                      |                      | **ETR**              |             |                            |                     |                      |                      | **ETR**             | **CH2**             |
| PE6  | **BKIN2**                 |                      |                      |                      |             |                            | **CH2**             |                      |                      |                     |                     |
| PE8  | **CH1N**                  |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE9  | **CH1**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE10 | **CH2N**                  |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE11 | **CH2**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE12 | **CH3N**                  |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE13 | **CH3**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE14 | **CH4**                   |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PE15 | **BKIN / CH4N**           |                      |                      |                      |             |                            |                     |                      |                      |                     |                     |
| PF6  |                           |                      |                      |                      |             |                            |                     | **CH1**              |                      |                     |                     |
| PF8  |                           |                      |                      |                      |             |                            |                     | **CH1N**             |                      |                     |                     |
| PF7  |                           |                      |                      |                      |             |                            |                     |                      | **CH1**              |                     |                     |
| PF9  |                           |                      |                      |                      |             |                            |                     |                      | **CH1N**             |                     |                     |
| PF10 |                           |                      |                      |                      |             |                            |                     | **BKIN**             |                      |                     |                     |

| Pin | I2C1 | I2C2 | I2C3 | I2C4 | I3C1 |
|-----|------|------|------|------|------|
| **PA8** |  |  | SCL |  |  |
| **PA9** |  |  | SMBA |  |  |
| **PB3** |  | SDA |  |  |  |
| **PB5** | SMBA |  |  | SMBA |  |
| **PB6** | SCL |  |  | SCL | SCL |
| **PB7** | SDA |  |  | SDA | SDA |
| **PB8** | SCL |  |  | SCL | SCL |
| **PB9** | SDA |  |  | SDA | SDA |
| **PB10**|  | SCL |  |  |  |
| **PB11**|  | SDA |  |  |  |
| **PB12**|  | SDA |  |  |  |
| **PB13**|  | SMBA |  |  |  |
