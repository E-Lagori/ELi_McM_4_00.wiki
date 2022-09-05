# Welcome to the ELi_McM_4_00 wiki!

# Provides Documentation for Preprocessor directives definition

## Definitions for control bus that can be used for Chip select, clock or any other digital functions
* CtrlBUS_Q  - Input only
* CtrlBUS_R  - Input only
* CtrlBUS_S  - Input/output
* CtrlBUS_T  - Input only
* CtrlBUS_U  - Input only
* CtrlBUS_V  - Input/output
* CtrlBUS_W  - Input/output
* CtrlBUS_X  - Input/output
* CtrlBUS_Y  - Input/output
* CtrlBUS_Z  - Input/output
* CtrlBUS_AA - Input/output
* CtrlBUS_AB - Input/output
* CtrlBUS_AC - Input/output
* CtrlBUS_AD - Input/output
* CtrlBUS_AE - Input/output
* CtrlBUS_AF - Input/output

## Definitions for SPI interface, Just use these words directly in the program
* MISO - Master in Slave Out 
* MOSI - Master out Slave in
* SCLK - SPI Clock

## Definitions for I2C interface, Just use these words directly in the program
* SCL - I2C clock
* SDA - Serial Data

## Definitions for Internal MUX, Use MCM_ESP32D_4_00_Setmux(uint8_t) to set the analog mux
* MUX_S0
* MUX_S1
* MUX_S2
* MUX_S3

## MUX Channel Definitions

* McM_ESP32D_4_00_CH_A - Channel A
* McM_ESP32D_4_00_CH_B - Channel B
* McM_ESP32D_4_00_CH_C - Channel C
* McM_ESP32D_4_00_CH_D - Channel D
* McM_ESP32D_4_00_CH_E - Channel E
* McM_ESP32D_4_00_CH_F - Channel F
* McM_ESP32D_4_00_CH_G - Channel G
* McM_ESP32D_4_00_CH_H - Channel H
* McM_ESP32D_4_00_CH_I - Channel I
* McM_ESP32D_4_00_CH_J - Channel J
* McM_ESP32D_4_00_CH_K - Channel K
* McM_ESP32D_4_00_CH_L - Channel L
* McM_ESP32D_4_00_CH_M - Channel M
* McM_ESP32D_4_00_CH_N - Channel N
* McM_ESP32D_4_00_CH_O - Channel O
* McM_ESP32D_4_00_CH_P - Channel P

## Other definition
* McM_ESP32D_4_00_CH_ADC_DAC - ADC and DAC definitions
* McM_4_00_LED  -  On board LED

## Functions
### int MCM_ESP32D_4_00_Setmux(uint8_t) 
- Sets mux to the Input or output of the board. 
> Input: McM_ESP32D_4_00_CH_A to McM_ESP32D_4_00_CH_P

