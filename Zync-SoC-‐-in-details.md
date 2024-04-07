In a Zynq SoC (System on Chip), PS (Processing System) and PL (Programmable Logic) are two main components that make up the device. Here's the difference between them:

### Processing System (PS):

The Processing System in a Zynq SoC typically consists of an ARM Cortex-A9 or Cortex-A53 processor (in older and newer Zynq devices, respectively), along with various peripherals such as memory controllers, I/O interfaces (like UART, SPI, I2C), timers, DMA controllers, etc.
The PS is designed to handle tasks that are better suited for a traditional processor, such as running an operating system (like Linux) and handling higher-level application processing.
It provides the necessary infrastructure for running software applications and interacting with external devices.


### Programmable Logic (PL):

The Programmable Logic is the FPGA (Field-Programmable Gate Array) fabric within the Zynq SoC. This fabric consists of configurable logic cells, interconnect resources, and specialized hardware blocks (like DSP slices, BRAM, etc.).
Unlike the fixed-functionality of the PS, the PL is highly configurable and can be programmed to implement custom digital logic circuits and hardware accelerators tailored to specific applications.
The PL is typically used for tasks that require high parallelism, low-latency, or specialized processing that cannot be efficiently implemented using traditional software algorithms running on the PS.
It allows for hardware customization and optimization, making it suitable for applications such as real-time signal processing, image/video processing, encryption/decryption, and high-speed I/O interfaces.
In summary, the PS in a Zynq SoC provides a traditional processing environment with a processor and peripherals, while the PL offers a highly configurable hardware fabric for implementing custom logic and specialized hardware accelerators. These two components work together to provide a flexible and powerful platform for a wide range of embedded system applications.


### For our application:
For our problem statement, we will be majorly using the PL part to perform the heavy lifting - the image processing. The PS part would be used to fetch the image data and transfer back the processed data.



