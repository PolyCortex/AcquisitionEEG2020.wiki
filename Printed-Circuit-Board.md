The plan for this year was to include a microcontroller and a power circuit which draws power from the USB on the board. The goal was to create a stand-alone PCB which could be powered and comunicate through a USB port, without reliying on off-board lab equipment, such as a lab power supply and a microcontroller development board.

However, due to pandemic constraints, we were not able to integrate key components of the processing pipeline onto the board yet. This means the stand-alone board, which we call the production board, is not yet ready for a competition submission and we plan to submit it in April 2021. In the mean time, we submit a prototype board to the 2020 edition of the Fixed Challenge.

The prototype board is a 4-channel acquisition circuit which chains analog signal processing elements to test them. This board was not intended to make the signal adequate for digitization and so some elements described bellow are not integrated on it yet but have been tested with simulations. The intended production board’s signal processing chain is shown on figure 2 and the prototype board’s signal chain is shown on figure 1. The input for both boards is five electrodes connected to the patient’s head. Four of those electrodes are connected to the channel inputs and the fifth one acts as a reference against which the signal of the channel electrodes is measured.

The electrode voltages have amplitudes in the µV range from single digits to triple digits. This means that with an analog pipeline of gain 1000, the signal should not exceed a 1V amplitude. This is good for digitalization because it means that the signal fits into the 0 – 3.3V range of microcontroller ADCs and that it won’t saturate the signal chain’s op amps, which are powered with ±5V for the prototype board and which will be powered with ±3.3V for the production board.

![schema-prototype-board](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/schema-prototype-board.png)
Figure 1: Circuit for the Prototype Board


![schema-production-board](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/schema-complete-board.png)
Figure 2: Planned Circuit for the Production Board