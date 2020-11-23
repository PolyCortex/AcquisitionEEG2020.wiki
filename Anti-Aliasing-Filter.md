Since we intend to sample the signal at a frequency of 200 Hz, the bandwidth of the signal needs to be limited at 100 Hz. To do so, we use two second-order active lowpass filters to get a fourth-order filter with a cut-off frequency of 100 Hz, as shown on figure 9. 


![equation-lowpass](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/equation-lowpass.jpg)


![schema-lowpass](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/schema-lowpass.jpg)

Figure 8: Low-Pass Filter Schematic


![response-lowpass](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/response-lowpass.jpg)

Figure 9: Low-Pass Filter Response