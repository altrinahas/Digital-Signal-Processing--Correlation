# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 
```
%Name : Altrin Ahas A 
%Register Number : 212223050004
clc;
clear all;
close all;

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');
n=a:1:length(x)+a-1;

figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')

% INPUT SIGNAL-2
b=input('enter the starting y(n)');
y=input('Enter the y(n) sequence');
m=input('enter the ending y(n)');
nl=b:1:length(y)+b-1;

figure(2)
stem(nl,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')

% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x);
n2=-(length(x)-1):length(x)-1;

figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
Out2=xcorr(x,y);
n3=a-m:1:length(Out2)+a-m-1;

figure(4)
stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')
```
## OUTPUT:
<img width="1365" height="719" alt="dsp_exp_2" src="https://github.com/user-attachments/assets/e1f66b52-b4fe-4c51-b46a-096658b28d2c" />

## RESULT:
Thus, the auto-correlation and cross-correlation of the given discrete-time sequences x1[n] and x2[n] were performed using MATLAB. The output waveforms were obtained and verified successfully.

Auto-Correlation Output:

Rxx = [16.83, 26.70, -14.28, 7.52, 63.35, 7.52, -14.28, 26.70, 16.83].

Cross-Correlation Output:

Rxy = [19.80, 40.05, 13.14, 4.83, 35.63, 56.03, 19.53, -5.02, 19.65, 17.22, 6.12, 0, 0].
