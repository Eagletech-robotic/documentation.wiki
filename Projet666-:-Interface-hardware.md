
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
|  10   | PA0      |TIM2_CH1|ENCODER1_1|
|  11   | PA1      |TIM2_CH1|ENCODER1_2|
|  12   | PA2      |?|PWM1|
|  13   | PA3      |
|  14   | PA4      |
|  15   | PA5      ||PWM2
|  16   | PA6      |
|  17   | PA7      |
|  18   | PC4      |
|  19   | PC5      |
|  20   | PB0      |
|  21   | PB1      |
|  22   | PB2      |
|  23   | VSS      |
|  24   | VDD      |
|  25   | PB10     |
|  26   | PB11     |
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
|  42   | PA15     |
|  43   | PC10     |
|  44   | PC11     |
|  45   | PC12     |
|  46   | VSS      |
|  47   | VDD      |
|  48   | PD2      |
|  49   | PB3      |
|  50   | PB4      |
|  51   | PB5      |
|  52   | PB6      |
|  53   | PB7      |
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
