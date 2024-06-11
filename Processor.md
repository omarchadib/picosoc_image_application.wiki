
# picorv32
## Native memory interface overview

The PicoRV32 core communicates with memory using a handshake protocol, which ensures synchronized data transfer. The primary signals involved in this handshake are:

    - mem_valid: Indicates that the CPU has issued a memory request (either read or write).
    - mem_instr: Differentiates between instruction fetch and data access.
    - mem_addr: The address for the memory operation.
    - mem_wdata: Data to be written to memory.
    - mem_wstrb: Byte-enable signals for writing.
    - mem_rdata: Data read from memory.
    - mem_ready: Indicates that the memory request is complete.

Below is the architecture of picorv32 with all i/o :

![image](https://github.com/omarchadib/picosoc_image_application/assets/171576890/cc8938c9-2075-49e5-90a2-00ec48b75dd7)

`mem_ready` and `mem_valid` are handshakes signals, `mem_rdata` and `mem_wdata` are read/write signals. The core reads the binary generated from the firmware, execute instructions and then writeback to the memory, the compilation process to get the firmware which is loaded in memory is detailed after this part.
Pico cpu uses also a look-ahead interface : `mem_la`

## Compilation 
picorv32 support riscv instruction set (ISA), that's why we need the riscv-gnu toolchain in order to compile firmware. The following diagram shows how things get connected in the process of producing the final binary.

![image](https://github.com/omarchadib/picosoc_image_application/assets/171576890/996d43f3-dcd1-47d1-b919-460551ac2ee9)

<sup> Fig3. Compilation toolfolow


Firmware is usually written with c and assembly. Additionally, a program needs to have a memory map so that it can map the firmware to the correct places to start the boot process properly. The following diagram shows how things get connected in the process of producing the final binary.
The files needed are located in firmware/tools, here is a link to a project to download the toolchain : https://github.com/riscv-collab/riscv-gnu-toolchain