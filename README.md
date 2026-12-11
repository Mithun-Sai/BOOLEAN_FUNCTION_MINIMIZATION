# BOOLEAN_FUNCTION_MINIMIZATION

**AIM:**

To implement the given logic function verify its operation in Quartus using Verilog programming.

F1= A’B’C’D’+AC’D’+B’CD’+A’BCD+BC’D 

F2=xy’z+x’y’z+w’xy+wx’y+wxy

**Equipment Required:**

Hardware – PCs, Cyclone II , USB flasher

**Software – Quartus prime**


**Logic Diagram**
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/8351a335-2736-44b6-a0f9-c3585a8bfd03" />

**Procedure**

1.	Type the program in Quartus software.

2.	Compile and run the program.

3.	Generate the RTL schematic and save the logic diagram.

4.	Create nodes for inputs and outputs to generate the timing diagram.

5.	For different input combinations generate the timing diagram.


## Program:
Program to implement the given logic function and to verify its operations in quartus using Verilog programming. 

Developed by: Mithun Sai P

RegisterNumber: 212225100026
```verilog
module exp2(a,b,c,d,f1,w,x,y,z,f2);

input a,b,c,d,w,x,y,z;
output f1,f2;

assign f1 = ((~b & ~d) | (~a & b & d) | (a & b & ~c));

assign f2 = ((~y & z) | (x & y) | (w & y));

endmodule

```

**Output:**

**RTL realization**
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/e32c676c-8f67-4fa4-a439-194e5dbef4ea" />


**RTL**
<img width="1366" height="728" alt="image" src="https://github.com/user-attachments/assets/1035dbc2-8ecc-4848-b2b2-3fea91aefd59" />


**Result:**

Thus the given logic functions are implemented using and their operations are verified using Verilog programming.

