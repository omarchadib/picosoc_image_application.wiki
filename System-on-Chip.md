## Peripherals

PicoSoc includes an interface for SPI flash memory, Block ram , UART and GPIO. In this project we used `picosoc_mem` module that simulates RAM behaviour and which we load with compiled firmware. The output is transmitted via UART through the `ser_tx ` pin of `simpleuart.v` in order to monitor the result later with VGA. 


![image](https://github.com/omarchadib/picosoc_image_application/assets/171576890/fcde6e97-9feb-4434-977a-a233ce3f22a9)

<sup> Fig. picosoc.v I/O

This SoC architecture allows to :

- Store firmware and configuration data.
- Boot from non-volatile memory, providing persistent 
- storage for the system's code and data.
- Serial communication capability, allowing for easy debugging, logging, and interaction with the SoC.
- A simple and efficient means of data exchange with other devices, such as computers or other microcontrollers.

### picosoc_mem

Same behaviour described in the first wiki page

### UART

`simpleuart.v`

Ports

    clk: The system clock input signal.

    resetn: Active-low reset signal to initialize or reset the module.

    ser_tx: Serial transmit line for sending data.

    ser_rx: Serial receive line for receiving data.

    reg_div_we: Write enable for the baud rate divisor register. It allows configuration of the baud rate for serial communication.

    reg_div_di: Data input for the baud rate divisor register.

    reg_div_do: Data output from the baud rate divisor register, used for reading back the current divisor value.

    reg_dat_we: Write enable for the data register, used to indicate when data is being written to be transmitted.

    reg_dat_re: Read enable for the data register, used to indicate when data is being read from the received data buffer.

    reg_dat_di: Data input for the data register, containing the data to be transmitted.

    reg_dat_do: Data output from the data register, containing the received data.

    reg_dat_wait: Signal indicating if the data register is waiting (busy) and not ready for a new operation.

Usage:

To use the SimpleUART module, ensure proper clock and reset signals are connected. Configure the desired baud rate by writing to the divisor register. Use the data register signals to send and receive data through the ser_tx and ser_rx lines.

Also, `simpleuart_reg_div_sel` and `simpleuart_reg_data_sel`  must be configured to track the dividor and the uart (respectively) registers already set in the firmware.

in firmware :

    #define reg_uart_data (*(volatile uint32_t*)0x02000008) // set Uart write reg

    (*(volatile uint32_t*)0x02000004) = 104; // Set UART clock rate   

in picosoc.v:

    wire        simpleuart_reg_div_sel = mem_valid && (mem_addr == 32'h 0200_0004);
	

	wire        simpleuart_reg_dat_sel = mem_valid && (mem_addr == 32'h 0200_0008);
