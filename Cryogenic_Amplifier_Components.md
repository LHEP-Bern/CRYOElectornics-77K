# Cryogenic Amplifiers Components
When choosing Off-shelComponents for Cryogenic coniditions there are many things to consider.
### Considerations:
1) Look for CMOS components. Due to their architecture and function, MOSFETs are the Cryo-friendliest component you can find. If a CMOS IC is not working at cryogenic temperatures, it ist most likely due to the Supply Voltage. When the transistors are cooled, the thershold voltage $V_{th}$ increases, thus the operating Voltages need to be increased. One can therefore always try to increase the supply Voltage. You have to be aware of your Powermanagement though, since you wouldn't want the liquid to boil.
2) Alternatively look for RF components. At lower temperatures, the number of carriers present in the conduction channel of any semiconductor device decreases, following Maxwell-Boltzmann statistics. One way to increase the number of charge carriers in the conduction channel, is by highly doping the substrate. At around 100K most non-field effect transistors will start failing, putting liquid Argon and liquid Nitrogen at an edge region, where some components will still work but badly. High Doping is therefore a strong indicator that the component can still be used at these temperatures. High doping equals higher amount of charge carriers which equals faster reaction, thus usually High frequency components survive the Cryogenic environment very well.

### A few Amplifiers we have succesfully used at 77K
1) LMH6624: This is a more generic amplifier, can be used with small signals.
2) LMP7721: This amplifier has incredibly high input impedance with around 3fA parasitic input current. It can be used for any kind of sensitive current measurment
3) LMP7715: This amplifier is usually used to drive the guard ring around the LMP7721, but is also a very high precision Amplifier, and can also be used in cryogenic temperatures
