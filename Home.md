Welcome to the sv_codes wiki!

**Other registers:**

![segmentation register drawing](https://github.com/Soujanyasalonkar/svv_codes/assets/109354926/4c4a13fb-1bdf-4326-a660-f2194eae10f9)

The segment registers are 16-bit registers used to fully access the memory.

**Segment memory model:**

The aim of the segmented memory model is to divide the address space into separate smaller address spaces. Each address space can be specialized to store a specific type of information such as code or data.

**Need for segmented memory:**

**There are two reasons for using segmentation.**

The first is historical. In the early days different parts of a program were physically saved at different locations. The code was saved on punch cards, and the memory data was stored in DRAM memories. Hence, it was necessary to partition the address space among the devices that stored all the information that a program required.

This reason is not valid anymore. Nowadays, all the information a program requires is typically stored at the same place. However, we still need segmentation for security purposes. Hackers and viruses typically try to change the code of a program and insert their own code. Thus a normal program can exhibit malicious behavior and can corrupt data, or transfer sensitive data to third parties. To ensure added protection, the code region is saved in a code segment. Most systems do not allow normal store instructions to modify the code segment.

**Purpose of segment registers:**

The 6 segment registers store the most significant 16 bits of the starting location of the segment. The remaining bits were assumed to be all zeros. 

* The CS register stores the upper 16 bits of the starting location of the code segment. 

* Similarly, the DS register stores the upper 16 bits of the starting location for the data segment

* The SS register stored the corresponding set of bits for the stack segment. 

* The ES (extra segment), FS, and GS registers could be used to store information for additional user defined segments. 


Therefore, segmentation was a technique which is brought into earlier versions of this architecture to address larger memory than what can be done with a 16-bit address register.

So 16-bit register is limited to 64 k bytes but how do you access larger memory is with the help of a segment register. 

In a segment register you set up a base and starting from that base you can access 64 register sorry 64 k bytes of memory. You want to address another area you can move your base and then address 64 k bytes there.

