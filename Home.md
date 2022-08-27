# Welcome to the ELi_McM_4_00 wiki!

# Provides Documentation for Preprocessor directives definition

## Definitions for SPI interface, Just use these words directly in the program
1. MISO // Master in Slave Out 
2. MOSI // Master out Slave in
3. SCLK // SPI Clock

## Definitions for I2C interface, Just use these words directly in the program
1. SCL // I2C clock
2. SDA // Serial Data

## Definitions for Internal MUX, Use MCM_ESP32D_4_00_Setmux(uint8_t) to set the MUX
1. MUX_S0
2. MUX_S1
3. MUX_S2
4. MUX_S3

## MUX Channel Definitions

1. McM_ESP32D_4_00_CH_A - Channel A
2. McM_ESP32D_4_00_CH_B - Channel B
3. McM_ESP32D_4_00_CH_C - Channel C
4. McM_ESP32D_4_00_CH_D - Channel D
5. McM_ESP32D_4_00_CH_E - Channel E
6. McM_ESP32D_4_00_CH_F - Channel F
7. McM_ESP32D_4_00_CH_G - Channel G
8. McM_ESP32D_4_00_CH_H - Channel H
9. McM_ESP32D_4_00_CH_I - Channel I
10.McM_ESP32D_4_00_CH_J - Channel J
11.McM_ESP32D_4_00_CH_K - Channel K
12.McM_ESP32D_4_00_CH_L - Channel L
13.McM_ESP32D_4_00_CH_M - Channel M
14.McM_ESP32D_4_00_CH_N - Channel N
15.McM_ESP32D_4_00_CH_O - Channel O
16.McM_ESP32D_4_00_CH_P - Channel P

## Other definition
1. McM_ESP32D_4_00_CH_ADC_DAC - ADC and DAC definitions
2. McM_4_00_LED  -  On board LED

## Functions
### int MCM_ESP32D_4_00_Setmux(uint8_t) 
- Sets mux to the Input or output of the board. 
Input: McM_ESP32D_4_00_CH_A to McM_ESP32D_4_00_CH_P

