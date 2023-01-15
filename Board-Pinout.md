# FOR HIL BOARD CONFIGURATION: ADAPTER BOARD SIGNALS

| SIGNAL NAME         | CONNECTOR | PIN NUMBER | F7 PIN  | CONFIGURATION  |
|---------------------|-----------|------------|---------|----------------|
| HiL_SW5             | CN12      | 25         | PB10    | OPEN_DRAIN_OUT |
| HiL_SW6             | CN12      | 26         | PB15    | OPEN_DRAIN_OUT |
| HiL_SW7             | CN12      | 27         | PB4     | OPEN_DRAIN_OUT |
| HiL_SW8             | CN12      | 28         | PB14    | OPEN_DRAIN_OUT |
|                     |           |            |         |                |
| HiL_button3_A       | CN11      | 44         | PG3     | OPEN_DRAIN_OUT |
| HiL_button3_B       | CN11      | 42         | PG2     | OPEN_DRAIN_OUT |
| HiL_button3_C       | CN11      | 39         | PD4     | OPEN_DRAIN_OUT |
| HiL_button3_D       | CN11      | 41         | PD5     | OPEN_DRAIN_OUT |
| HiL_button3_center  | CN11      | 43         | PD6     | OPEN_DRAIN_OUT |
|                     |           |            |         |                |
| HiL_TL1_Car         | CN11      | 3          | PC12    | PUSH PULL      |
| HiL_TL2_Car         | CN11      | 11         | PF7     | PUSH PULL      |
| HiL_TL3_Car         | CN11      | 17         | PA15    | PUSH PULL      |
| HiL_TL4_Car         | CN11      | 4          | PD2     | PUSH PULL      |
|                     |           |            |         |                |
| HiL_Poti            | CN11      | 32         | PA4     | DAC_OUT1       |
|                     |           |            |         |                |    
| HiL_595_DS          | CN11      | 45         | PD7     | SPI1_MOSI      |
| HiL_595_Enable      | CN12      | 52         | PE9     | INPUT CAPTURE  |
| HiL_595_STCP        | CN11      | 35         | PC2     | GENERIC INPUT  |
| HiL_595_SHCP        | CN12      | 31         | PB3     | SPI1_SCK       |
| HiL_595_Reset       | CN11      | 27         | PC15    | GENERIC INPUT  |
|                     |           |            |         |                |
| HiL_USR_LED1        | CN11      | 28         | PA0     | INPUT          |
| HiL_USR_LED2        | CN11      | 34         | PB0     | INPUT          |
|                     |           |            |         |                |
| HiL_LIS2DW12TR_Int1 | CN12      | 33         | PA10    | PUSH PULL      |
| HiL_LIS2DW12TR_Int2 | CN12      | 29         | PB5     | PUSH PULL      |
|                     |           |            |         |                |
| HiL_Disp_Data-Instr | CN11      | 47         | PE3     | INPUT          |
| HiL_Disp_CS         | CN12      | 49         | PE12    | INPUT          |
| HiL_Disp_Reset      | CN11      | 38         | PC0     | INPUT          |
|                     |           |            |         |                |
| HiL_UART7_RX        | CN12      | 44         | PE7     | UART7_RX       |
| HiL_UART7_TX        | CN12      | 40         | PE8     | UART7_TX       |
|                     |           |            |         |                |
| HiL_I2C1_SDA        | CN12      | 05         | PB9     | I2C1_SDA       |
| HiL_I2C1_SCL        | CN12      | 03         | PB8     | I2C1_SCL       |
|                     |           |            |         |                |
| HiL_CAN1_TX         | CN11      | 55         | PD1     | CAN1_TX        |
| HiL_CAN1_RX         | CN11      | 57         | PD0     | CAN1_RX        |
|                     |           |            |         |                |
| HiL_SPI3_MOSI       | CN12      | 22         | PB2     | SPI3_MOSI      |
| HiL_SPI3_SCK        | CN11      | 01         | PC10    | SPI3_SCK       |

# FOR HIL BOARD CONFIGURATION: ETHERNET SIGNALS

| SIGNAL NAME         | CONNECTOR | PIN NUMBER | F7 PIN  | CONFIGURATION  |
|---------------------|-----------|------------|---------|----------------|
| RMII_REF_CLK        | CN11      | 30         | PA1     | RMII_REF_CLK   |
| RMII_MDC            | CN11      | 36         | PC1     | RMII_MDC       |
| RMII_TXD0           | CN11      | 68         | PG13    | RMII_TXD0      |
| RMII_TX_EN          | CN11      | 70         | PG11    | RMII_TX_EN     |
| RMII_RXD1           | CN12      | 6          | PC5     | RMII_RXD1      |
| RMII_CRS_DV         | CN12      | 15         | PA7     | RMII_CRS_DV    |
| RMII_TXD1           | CN12      | 30         | PB13    | RMII_TXD1      |
| RMII_RXD0           | CN12      | 34         | PC4     | RMII_RXD0      |
| RMII_MDIO           | CN12      | 35         | PA2     | RMII_MDIO      |


# FOR HIL BOARD CONFIGURATION: USB PORT SIGNALS

| SIGNAL NAME         | CONNECTOR | PIN NUMBER | F7 PIN  | CONFIGURATION  |
|---------------------|-----------|------------|---------|----------------|
| USB_OTH_FS_DM       |CN12       | 14         | PA11    | USB_OTH_FS_DM  |
| USB_OTH_FS_DP       |CN12       | 12         | PA12    | USB_OTH_FS_DP  |


# FOR HIL BOARD CONFIGURATION: DEBUGGING AID
| SIGNAL NAME         | CONNECTOR | PIN NUMBER | F7 PIN  | CONFIGURATION  |
|---------------------|-----------|------------|---------|----------------|
| TMS                 |CN11       | 13         | PA13    | SYS_JMTS-SWDIO |

