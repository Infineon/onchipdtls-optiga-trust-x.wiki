# XMC4500 Relax Kit

![XMC4500 Relax Kit V1](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_evalkit_xmc4500.jpg)

| No.  | Item | Description |
| ------------- | ------------- | ------------- |
| 1  | DC Supply  | Power supply (5V) provided by connecting to Micro USB connector |
| 2  | Pin Header X1 and X2  | External Interface – [For E.g. To connect OPTIGA™ Trust X1 Security Chip] |
| 3  | Ethernet RJ45 and Phy Plug  | Used for UDP Communication with the PC |

Two 40 pin headers X1 and X2 can be used as GPIOs or signal interface. XMC4500 provides a flexible mapping of functions like UART, I2C, SPI and CAN to different GPIO Pins.

For more information about pin details of pin header X1 and X2 refer section 2.2 in [Board User Manual for XMC4500 Relax Kit v1](https://www.infineon.com/dgdl/Board_Users_Manual_XMC4500_Relax_Kit-V1_R1.2_released%5B1%5D.pdf).

For more information about the Specification, Architecture and Design/Schematic of the XMC4500 Relax Kit board refer section 3 in [Board User Manual for XMC4500 Relax Kit v1](https://www.infineon.com/dgdl/Board_Users_Manual_XMC4500_Relax_Kit-V1_R1.2_released%5B1%5D.pdf). 

# Extension Board with OPTIGA™ Trust X1 Security Chip

This section explains the key features and different components of Extension Board for OPTIGA™ Trust X1.The Extension Board for OPTIGA™ Trust X1 is as shown in below figure

![Extension Board with OPTIGA™ Trust X1 Security Chip](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_evalkit_extension.jpg)

| No.  | Item | Description |
| ------------- | ------------- | ------------- |
| 1  | ISO7816 connector  | Used to flash the on-board controller Security Chip. Since Security Chip is preloaded with software, this is not required for customer. |
| 2  | Pin Header X1 and X2  | The pins from XMC4500 Relax kit are extended on extension board to provide the flexibility for connecting other sensor devices if required |
| 3  | Analyzer Connector  | External Interface – [For E.g. To connect I2C Beagle Analyzer from Totalphase for I2C logs] |
| 4  | Jumpers(JP1, JP2, JP3,  RST,  IO, CLK)  | Different Jumper setting; e.g. to connect XMC4500 Relax Kit to the OPTIGA™ Trust X1 Security Chip |

![Extension Board  with XMC4500 Relax Kit](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_evalkit_xmc4500_and_extension.jpg)

![Evaluation Kit Jumper Selection](https://github.com/Infineon/Assets/raw/master/Pictures/optiga_trust_x_evalkit_jumpers.jpg)

Below is the table for Jumper Settings

| No.  | Item | Description |
| ------------- | ------------- | ------------- |
| 1  | To connect XMC4500 Relax Kit to Extension board and to connect the I2C analyzer  |<ul><li>Short Relax and 2 (Vcc) pin of JP1.</li><li>Short 1(Relax) and 2 pin of RST</li><li>Short 1 and 2 pins of JP2, JP3, IO and CLK.</li></ul> |