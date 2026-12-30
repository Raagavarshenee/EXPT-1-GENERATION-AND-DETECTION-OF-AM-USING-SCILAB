# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position 
# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file
CODE:
clc;
clear;
close all;
Em=25;
Fm=500;
Ec=50;
Fc=5000;
Fs=50000;
t=0:1/Fs:3/Fm;
am=Em*sin(2*%pi*Fm*t);
subplot(3,1,1);
plot(t,am);
title("Message Signal");

c=Ec*sin(2*%pi*Fc*t);
subplot(3,1,2);
plot(t,c);
title("carrier signal");

eam=(Ec+am) .* cos(2*%pi*Fc*t);
subplot(3,1,3);
plot(t,eam);
title("AM wave");
# TABULATION
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-29 at 6 05 47 PM" src="https://github.com/user-attachments/assets/4d4ffa44-e20d-44ed-861b-564ac6ffff81" />
# CALCULATION
<img width="1279" height="1600" alt="WhatsApp Image 2026-12-29 at 6 39 59 PM" src="https://github.com/user-attachments/assets/241d7eb9-7fd2-433f-9293-a7c6963500f5" />
<img width="903" height="1600" alt="WhatsApp Image 2026-12-29 at 6 40 00 PM" src="https://github.com/user-attachments/assets/c0b6d372-9407-466b-8b82-b64fa8c73a70" />


# MODEL GRAPH 
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-29 at 6 05 48 PM (2)" src="https://github.com/user-attachments/assets/9c261b60-c331-4a6d-a2d5-39cc52cc8bee" />

MARK SPLIT-UP:
<img width="1599" height="899" alt="WhatsApp Image 2026-12-30 at 2 28 43 PM" src="https://github.com/user-attachments/assets/898ccb90-a35c-4092-adf2-74774bc426cc" />





# RESULT
Hence, amplitude modulation and demodulation is generated and detected using scilab



