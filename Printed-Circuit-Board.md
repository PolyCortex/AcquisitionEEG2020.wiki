The acquisition circuit board is designed to be used with only a USB connection to a computer. The goal for this year was to include a microcontroller and a power circuit which draws power from the USB on the board. However, due to coronavirus constraints, we were not able to integrate the microcontroller yet, and the prototype board uses a different supply circuit powered with batteries. The production board, planned for April 2021, will include the microcontroller circuit and the USB power circuit.

The prototype board is a 4-channel acquisition circuit which chains analog signal processing elements to test them. This board was not intended to make the signal adequate for digitization and so some elements described bellow are not integrated on it yet but have been tested through simulations. The intended production board’s signal processing chain is shown on figure 1 with the prototype board’s signal chain shown on figure 2 The input for both boards is five electrodes connected to the patient’s head. Four of those electrodes are connected to the channel inputs and the fifth one acts as a reference against which the signal of the channel electrodes is measured.

The electrode voltages have amplitudes in the µV range from single digits to triple digits. This means that with an analog pipeline of gain 1000, the signal should not exceed a 1V amplitude. This is good for digitalization because it means that the signal fits into the 0 – 3.3V range of microcontroller ADCs and that it won’t saturate the signal chain’s op amps, which are powered with ±3.3V.

![schema-prototype-board](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/schema-prototype-board.jpg)

Figure 1: Planned Circuit for the Production Board


![schema-production-board](https://raw.githubusercontent.com/wiki/PolyCortex/AcquisitionEEG2020/img/schema-complete-board.jpg)

Figure 2: Circuit for the Prototype Board