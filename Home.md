# Welcome to the ELi_McM_4_00 wiki!

# Provides Documentation for Preprocessor directives definition

## Definitions for SPI interface, Just use these words directly in the program
01. MISO // Master in Slave Out 
02. MOSI // Master out Slave in
03. SCLK // SPI Clock

## Definitions for I2C interface, Just use these words directly in the program
01. SCL // I2C clock
02. SDA // Serial Data

## Definitions for Internal MUX, Use MCM_ESP32D_4_00_Setmux(uint8_t) to set the MUX
01. MUX_S0
02. MUX_S1
03. MUX_S2
04. MUX_S3

## MUX Channel Definitions

01. McM_ESP32D_4_00_CH_A - Channel A
02. McM_ESP32D_4_00_CH_B - Channel B
03. McM_ESP32D_4_00_CH_C - Channel C
04. McM_ESP32D_4_00_CH_D - Channel D
05. McM_ESP32D_4_00_CH_E - Channel E
06. McM_ESP32D_4_00_CH_F - Channel F
07. McM_ESP32D_4_00_CH_G - Channel G
08. McM_ESP32D_4_00_CH_H - Channel H
09. McM_ESP32D_4_00_CH_I - Channel I
10. McM_ESP32D_4_00_CH_J - Channel J
11. McM_ESP32D_4_00_CH_K - Channel K
12. McM_ESP32D_4_00_CH_L - Channel L
13. McM_ESP32D_4_00_CH_M - Channel M
14. McM_ESP32D_4_00_CH_N - Channel N
15. McM_ESP32D_4_00_CH_O - Channel O
16. McM_ESP32D_4_00_CH_P - Channel P

## Other definition
01. McM_ESP32D_4_00_CH_ADC_DAC - ADC and DAC definitions
02. McM_4_00_LED  -  On board LED

## Functions
### int MCM_ESP32D_4_00_Setmux(uint8_t) 
- Sets mux to the Input or output of the board. 
Input: McM_ESP32D_4_00_CH_A to McM_ESP32D_4_00_CH_P

