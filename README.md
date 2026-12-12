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
clc; %clear screen
clear all; %clear screen
close all; %close all figure windows
%INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('enter the x(n) sequence');
n=a:1:length(x)+a-1;
figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')
%INPUT SIGNAL-2
b=input('enter the starting y(n)');
y=input('enter the y(n) sequence');
m=input('enter the ending y(n)');
n1=b:1:length(y)+b-1;
figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')
%DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x);
n2=a-m:1:length(out1)+a-m-1;
figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')
%DISCRETE CROSS CORRELATED SIGNAL
out2=xcorr(x,y);
n3=a-m:1:length(out2)+a-m-1;
figure(4)
stem(n3,out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')
```
## OUTPUT:
<img width="1848" height="893" alt="Screenshot 2026-11-24 213033" src="https://github.com/user-attachments/assets/a9b4e00d-0c62-4fa5-8e5d-3dcc47f9c76f" />
<img width="1701" height="881" alt="Screenshot 2026-11-24 213057" src="https://github.com/user-attachments/assets/d3744adc-c95e-4a01-82b6-c8c71870069c" />
<img width="1656" height="875" alt="Screenshot 2026-11-24 213136" src="https://github.com/user-attachments/assets/da6c0416-c7cc-41fd-90dc-48a320aec76a" />

## RESULT:
<img width="1105" height="404" alt="image" src="https://github.com/user-attachments/assets/722b07e2-032d-45fe-85ca-2a4f3a1cff7d" />

