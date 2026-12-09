# EXPT 2a: LINEAR CONVOLUTION-USING-DFT
## AIM
  To perform and verify linear convolution operation of two given sequences using SCILAB.

## APPARATUS REQUIRED
  PC installed with SCILAB

## PROGRAM:
### LINEAR CONVOLUTION
  
    clc;
    clear;
    x = [1 2 3 4];
    h = [2 4 8 6];
    m = length(x);
    n = length(h);
    a=0:1:m-1;
    b=0:1:n-1;
    subplot(3,1,1);
    plot2d3(a,x);
    xlabel('Time');
    ylabel('Amplitude');
    title('Graphical Representation of Input Signal X');
    subplot(3,1,2);
    plot2d3(b,h);
    xlabel('Time');
    ylabel('Amplitude');
    title('Graphical Representation of Impulse Signal h');
    for i = 1: n+m-1
    conv_sum = 0;
    for j = 1:i
    if (((i-j+1) <= n)&(j <=m))
    conv_sum = conv_sum + x(j)*h(i-j+1);
    end;
    y(i) = conv_sum;
    end;
    end;
    disp(y,'Convolution Sum using Direct Formula Method = ')
    subplot(3,1,3);
    plot2d3(y)
    title('Graphical Representation of output Signal y');

## CALCULATIONS:

<img width="561" height="1280" alt="WhatsApp Image 2026-12-08 at 9 33 04 PM" src="https://github.com/user-attachments/assets/464aa9cf-69ae-48cb-830c-d1212c52b0d1" />

<img width="561" height="1280" alt="WhatsApp Image 2026-12-08 at 9 33 04 PM (1)" src="https://github.com/user-attachments/assets/dc3c2d09-e55d-4623-beda-1084ed4d2cce" />

<img width="561" height="1280" alt="WhatsApp Image 2026-12-08 at 9 33 05 PM" src="https://github.com/user-attachments/assets/3efbd0eb-b6b8-45d3-add6-448d08685811" />

## SAMPLE OUTPUT:

  <img width="1600" height="1261" alt="WhatsApp Image 2026-11-10 at 2 05 45 PM" src="https://github.com/user-attachments/assets/89e628b7-1c34-4581-a003-049dd3573ab6" />

## RESULT:
  Thus, the linear convolution of the two given sequences were performed and its result was verified.
