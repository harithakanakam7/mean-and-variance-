# Mean-and-variance

EXPT.NO.8	SIMULATION OF MEAN AND VARIANCE USING SCILAB

AIM:
To write a program for mean, variance and cross correlation in SCILAB and verify the output.

EQUIPMENTS Needed

•	Computer with i3 Processor
•	SCI LAB

Algorithm
1.	Define	the	Function:	Specify the	function	you	want	to	simulate.	For	example, f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function.
2.	Generate Sample Points: Decide on the range and the number of sample points. Generate these sample points within the desired range.
3.	Evaluate the Function: Compute the function values at each of these sample points.
4.	Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the mean and variance of the computed function values.
5.	Display Results: Output the computed mean variance and Cross Correlation

   PROCEDURE
•	Refer Algorithms and write code for the experiment.

•	Open SCILAB in System

•	Type your code in New Editor

•	Save the file

•	Execute the code

•	If any Error, correct it in code and execute again

•	Verify the generated results

PROGRAM:
```
clear;
clc;
clear()
function X=f(x)
    z=2*(1-x)^2;
    X=2*x*z
endfunction
 a=0;
 b=1;
 
 EX = intg(a,b,f);
 
 function Y=c(y)
     z=2*(1-y)^2;
     Y=2*y*z
 endfunction
 
 EY=intg(a,b,c);
 
 disp("Mean of X =",EX);
 disp("Mean of Y =",EY);

function X = g(x)
    z =  2 * (1 - x)^2;
    X=2*x*z  
endfunction
a = 0;
b = 1;
EX2 = intg(a, b, g);
function Y=h(y)
    z=2*(1-y)^2,
    Y=2*y*z
endfunction
EY2=intg(a,b,h);
vX2=EX2-(EX)^2;
vY2=EY2-(EY)^2;
disp("Variance of X = ",vX2);
disp("Variance of Y = ",vY2);
x=input("Type in the reference sequence = ");
y=input("Type in the reference sequence = ");
n1=max(size(y))-1;
n2=max(size(x))-1;
r=corr(x,y,n1);
plot2d3('gnn',r);



```
TABULATION
<img width="950" height="1499" alt="image" src="https://github.com/user-attachments/assets/79e67a3a-fc72-4428-90f8-ea36dd5e9fe3" />

<img width="1400" height="1600" alt="image" src="https://github.com/user-attachments/assets/e44d9fb5-2614-4e07-903e-00ef5422b001" />

<img width="886" height="1307" alt="image" src="https://github.com/user-attachments/assets/5202610d-3fce-425a-8e1a-8dd0772479ac" />

CALCULATION

1.Mean of X=0.33
 

2.Variance of x:0.222
  

Cross correlation

Type in the reference sequence =[1 2 3 4 5 6]

Type in the reference sequence = [11 12 13 14 15 16]


OUTPUT 

<img width="1918" height="1198" alt="image" src="https://github.com/user-attachments/assets/a84cc9ec-f627-4390-aa04-5d710385fdf8" />


RESULT: 
Thus, the mean, variance and cross correlation are executed in Scilab and output is verified.



