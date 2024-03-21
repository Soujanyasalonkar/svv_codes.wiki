## Instruction Memory:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/0f42d357-07ae-449e-899e-b4eb76a552c2)

**It has 2 inputs** 

* 32-bit Program Counter (PC)

* Reset

**Output**
 
* 32-bit instruction code

It also has a Byte addressable memory with 32 locations used to assign to the instruction code

**If reset = 1 => memory is initialized to a 32-bit value**

For each of the operation (like add, sub etc.) we have to set the opcode and function bits

**Setting 32-bit instruction: add t1, s0,s1 => 0x00940333**
           
         
            Memory [3] = 8'h00;
            Memory [2] = 8'h94;
            Memory [1] = 8'h03;
            Memory [0] = 8'h33;   
         


This Memory will hold the 32-bit instruction values of all the operation.
If we decode the above initialization which is in hexadecimal format to binary we will get the corresponding field values 

            Memory [3] = 8'h00    = 8’b0000_0000
            Memory [2] = 8'h94    = 8’b1001_0100
            Memory [1] = 8'h03    = 8’b0000_0011
            Memory [0] = 8'h33    = 8’b0011_0011



**R-format:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/adfdd38a-b4a0-4107-8200-614d7135b0a1)

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/77e4d9b6-63c7-48ad-987e-6965482a62bc)

If reset = 0 => based on PC value, 32-bit instruction code is output


**Register File:**


![image](https://github.com/Soujanyasalonkar/svv_codes/assets/109354926/7f70a0d4-c891-4953-a394-5bf7621e0d05)

It can read 2 registers and write to one register
This register file has total 32 registers each of 32-bit size
5-bits are used to specify the register numbers that needs to be read or written

**Inputs:**

* 5-bit read reg1

* 5-bit read reg2

* 5-bit write reg

* 32-bit write data

* 1 bit regwite

* 1-bit clock

* 1-bit reset


**Output:**

* 32-bit read data1

* 32-bit read data2


In addition, it has 32 memory location each of 32-bit wide

**Register Read:**

* Register file always outputs the contents of the register corresponding to read register numbers specified. 

* Reading a register is not dependent on any other signals.

**Register Write:**

* Register writes are controlled by a control signal RegWrite.  

* Additionally, the register file has a clock signal. 

* The write should happen if RegWrite signal is made 1 and if there is positive edge of clock.

* When reset is triggered reg memory is initialized with some value.
