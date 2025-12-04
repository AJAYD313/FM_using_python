# FM-using-Python
# Aim

To implement and analyze frequency modulation (FM) using Python's NumPy and Matplotlib libraries.

# Apparatus Required

Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer
Theory

Frequency Modulation (FM) is a method of transmitting information over a carrier wave by varying its frequency in accordance with the amplitude of the input signal (message signal). The frequency of the carrier wave is varied according to the instantaneous amplitude of the message signal. The general form of an FM signal is:

# Algorithm

Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
Generate Time Axis: Create a time vector for the signal duration.
Generate Message Signal: Define the message signal as a cosine wave.
Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
Generate FM Signal: Apply the FM modulation formula to obtain the modulated signal.
Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.
# Program
import numpy as np
import matplotlib.pyplot as plt

fm=10
fc=100
Am=1
Ac=1
kf=20
t=np.linspace(0,1,5000)

m=Am*np.sin(2*np.pi*fm*t)
fm_sig=Ac*np.sin(2*np.pi*fc*t + kf*m)

plt.plot(t,fm_sig)
plt.title("FM Signal")
plt.show()


# Output Waveform
<img width="690" height="522" alt="fmusing" src="https://github.com/user-attachments/assets/6121d8a2-de97-44d7-9421-bc4a8e3a7971" />

# Tabular Column
![WhatsApp Image 2025-12-04 at 11 51 34_c07f586f](https://github.com/user-attachments/assets/f384971a-6196-42d2-9062-f690ee914ec1)
# Result

The message signal, carrier signal, and frequency modulated (FM) signal will be displayed in separate plots. The modulated signal will show frequency variations corresponding to the amplitude of the message signal.
