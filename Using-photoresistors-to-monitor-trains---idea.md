A photoresistor set into the ballast and between sleepers can be used to detect the movement of wagons or locomotives over a specific position.

In a quick test of this I pasted a photoresistor between the sleepers of a test track. Connected the photoresistor to a fixed 46K Ohm resistor in series and applied a 5.26V supply across this voltage divider.

I measured the voltage over the fixed resistor when wagons and locos passed over.

In moderate room lighting the voltage over the 46K was 4.65V when nothing was above the photoresistor

This fell to between 0.5V and 0.8V when a wagon axle was above.

The value was about 1.2V to 1.7V when the wagon was above the photoresistor

0-6-0 locos varied from 0.6V to 1.2V which is in line with wheel and body values for wagons.

The current was measured and checked with calculations based on voltage and resistance. The current varied from 100 micro Amps in full light down to 20 micro Amps.

It seems to me that with a connection to a microcontroller it should be possible to estimate many things...

### The presence of a wagon/loco
### Whether it is stationary or moving
### Its speed
### How many axles there are
### How many vehicles there are
### and possibly if it is a wagon or a loco

I think that the first task would be to code a data logging system to get a better idea of what the measurements would be like and then to decide if it is practical to analyse them.

The system would need to be calibrated. This means it would need to measure the ambient light and only take notice of changes. Obviousl it would be very susceptible to lighting changes. 
