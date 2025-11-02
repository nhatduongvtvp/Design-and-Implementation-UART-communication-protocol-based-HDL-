# Design-and-Implementation-UART-communication-protocol-based-HDL
*This HDL-based UART project serves as a practical exercise in simulating and functionally verifying a simple communication protocol. It follows a partial IC workflow, moving from specification to comprehensive RTL verification using UVM and SystemVerilog. Any further detailed information are documented in the README. Thank you for your review.*
## Introduction about Universal Asynchronous Receiver / Transmitter (UART) communication protocol
- UART is a peripheral device for asynchronous serial communication in which data format and transmission speeds are configurable. It sends data bit by bit, from LSB to MSB, framed by start and stop bits so that precise timing is handled by communication channel.
- It can be configured for TX/RX only, half-duplex, full-duplex modes of communications. In this project, we'll design a **full-duplex, asynchronous communication channel**.
- According to many datasheets and specificications documents, the most common default configuration for UART is 8-bit data, no parity and one stop bit (RS232). For wide use cases, UART can be designed to easily configure by choosing the baud rate, parity bit(s), number of data bitss, and number of start bits.
- UART might be used anytime when a compatible asynchronous communications interface is required or create more advanced asynchronous based protocol. Don't use UART in those cases that a specific component has already been created to address the protocol.
## Basic components of UART
- A baud rate generator use input(external) clock to generate UART bit clock. Usually a multiple of the bit rate to allow sampling in the middle of a bit period.
- Hardware flow control 
- UART asynchronous transmitter
- UART asynchronous receiver and IrDA encoder/decoder
## Primary features of UART module
- Full-duplex, 8-bit or 9-bit data transmission
- Parity selects option for 8-bit: NONE, ODD, EVEN
- One or two stop bits
- Support wide range of baud rates
- Seperate receive and transmit FIFO data-buffers
- Error detection
>[!NOTE]
> Bổ sung thêm các specs theo yêu cầu của thầy.
## BAUD RATE GENERATOR SPECIFICATION
The UART contains a programmable baud generator taking an input clock and divides it by a divisor in the range between 1 and $2^{16} - 1$ to produce a baud clock (BCLK). The frequency of BLCK is sixteen times the baud rate (16x) - it means that each received or transmitted bit lasts 16 BLCK cycles. When UART is receiving, the bit is sampled in the 8th BLCK cycles for 16x oversampling.

**Formula to calculate Baud Rate**

$$Divisor = \frac{\text{UART Input Clock Frequency}}{\text{Desired Baud Rate} \times 16}$$

Use two 8-bit register fields to hold this 16-bit division, one holds 8 MSB, another holds 8 LSB left. The registers must be loaded during initialization of UART to ensure desired operation of the baud generator. Writing to the divisor latches results in two wait states being inserted during the write access while the baud rate generator is loaded with the new value. 






  
