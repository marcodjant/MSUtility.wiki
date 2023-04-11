Welcome to the MSUtility wiki!

OVERVIEW
Mid-side (MS) processing is a special method of processing stereo signals. 
The purpose of MS processing is to decompose a stereo signal into different parts. 
It allows to apply different processing to the MID (central pan image) and to SIDE (L/R part of the image) individually, most commonly EQ and Compression.

When using MS processing, a conventional stereo signal with a left channel and right channel is separated into a mid channel and a sides channel. This way it is possible to equalize or compress the sounds in the center of a mix independently of the sounds on the sides.

Therefor, it takes 2 mono signals =
x = left channel
Y = right channel
 
MS processing does not actually change the signal. However, it is meant to be used with other processing like equalization or compression.
 

MS processing requires two steps: 
- [encoding](https://www.hackaudio.com/digital-signal-processing/stereo-audio/mid-side-processing/ms-encoding/) 
 


and 



- [decoding](https://www.hackaudio.com/digital-signal-processing/stereo-audio/mid-side-processing/ms-decoding/).

- Encoding 
xside[n] = 1/2 ∙ (xLeft[n] − xRight[n])  = xside[n] = 0.5f * (xLeft[n] - xRight[n])
xmid[n] = 1/2 ∙ (xLeft[n] + xRight[n])  = xmid[n] = 0.5f * (xLeft[n] + xRight[n])

where: xleft is the input signal for the left channel 
xright is the input signal for the right channel
 
xside is the encoded side signal 
xmid is the encoded mid signal 		
n is the sample number 


C++ syntax example 
e.g. auto* channelDataLeft = buffer.getWritePointer(0); // get individual channels auto* channelDataRight = buffer.getWritePointer(1); auto xSide = 0.5f * (channelDataLeft[i] - channelDataRight[i]);  


Decoding 
yLeft[n] = (xmid[n] + xside[n]) 
yRight[n] = (xmid[n] − xside[n]) 
Defined as above 


One simple use of MS processing is to perform [stereo image widening](https://www.hackaudio.com/digital-signal-processing/stereo-audio/stereo-image-widening/). 

Stereo Image Widening 
side = (w) ∙ (left − right) 
mid = (2−w)∙(left +right)
 Where w is the stereo width parameter that has a value between 0-2