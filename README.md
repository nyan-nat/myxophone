# myxophone

This repo contains data collected from the Myxophone instrument for a few purposes.
  
## To compare Myxophone data with controls 
There are 3 trials of recorded data, each with a different connection type between the three electrodes. In all trials, pin 1 is sending 3.3V continuously. The first control trial records output from pins 2 and 3 with nothing connecting them. The second control trial has a piece of insulated lamp wire (silver wire) connect pin 1 to pin 2, and pin 1 to pin 3. The test trial has a living <i>Physarum polycephalum</i> plasmodium connecting all three pins. Comparisons of these data can be viewed in the folder Plots. This comparison confirmed that the slime mold has a measurable effect on the nature of electrical signal transfer between the pins. 

## To use as a stand-in for the live <i>P. polycephalum</i> specimen during development of the PureData patch
Trial 3's data set is also being used in my PureData patch running on loop at the same audio rate with which it was recorded, and allows me to focus fully on developing the patch without needing to maintain a live plasmodium specimen.
