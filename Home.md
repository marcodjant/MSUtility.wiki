# **Welcome to the MSUtility wiki!**

## **OVERVIEW**
Mid-side (M/S) processing is a special technique for manipulating stereo signals. Originally accredited to EMI engineer Alan Blumlein in the 1930s and then expanded by Danish engineer Holger Lauridsen in the 50’s, M/S is essentially begins as a special microphone technique. The purpose of M/S processing is to decompose a stereo signal into different parts as mean for gaining more detailed control over the signal. 
Among its basic functionalities It allows to apply different processing to the MID (central pan image) and to SIDE (L/R part of the image) individually, most commonly EQ and Compression.

## ** HOW TO USE IT**
Most commonly it can be used for controlling the image width of a track. Additional parameters give you this control over different bands (i.e. Low and High), like in the case of this software. This allows for softer tweaking which is desirable since Mid/Side processing can easily get out of hand, for example making the low end sound too muddy.
Other popular uses of M/S processing allow to make the bass mono, reducing the muddiness of a track, isolate vocals from a track, and generally applying a range of different processing to the individual channels.

## **HOW IT WORKS**
 Mid and Sides channels are obtained by summing and subtracting the original Left and Right channels of the stereo signal respectively, allowing you to isolate and enhance certain characteristics within the original stereo signal. As the Mid channel represent the sum of both signals, only shared information will be enhanced, conversely in the Sides channel only unique information is retained. While in practice, the separation is not absolutely perfect it is still a very powerful tool to use.  

## **PROCESSING **
M/S processing is a two steps process: encoding and decoding. When using MS processing, a conventional stereo signal with a left channel and right channel is separated into a mid channel and a sides channel. 
This way it is possible to equalize or compress the sounds in the center of a mix independently of the sounds on the sides.

Therefore, it takes one stereo signals =
X = left channel
Y = right channel
 
### **Encoding**

xside[n] = 1/2 ∙ (xLeft[n] − xRight[n])  == xside[n] = 0.5f * (xLeft[n] - xRight[n])


xmid[n] = 1/2 ∙ (xLeft[n] + xRight[n])  == xmid[n] = 0.5f * (xLeft[n] + xRight[n])

and 

### **Decoding**
yLeft[n] = (xmid[n] + xside[n]) 
yRight[n] = (xmid[n] − xside[n]) 

  where: xleft is the input signal for the left channel 
xright is the input signal for the right channel
 
xside is the encoded side signal 
xmid is the encoded mid signal 		
n is the sample number 

### **Stereo image widening** is achieved by this formula 
side = (w) ∙ (left − right) 
mid = (2−w)∙(left +right)
 Where w is the stereo width parameter that has a value between 0-2 

## **DEVELOPMENT**
 This project has furthered the basic M/S functionalities by adding a crossover filter that allows widening or narrowing of two different bands (Low and High) independently. The bandwidth of each band is inversely proportional to the other band as they both are controlled by the same cutoff, therefore a wider high band will mean a smaller low band and vice versa. 

  The plugin developed should allow the user to choose wether the incoming signal is a stereo or M/S format. A similar feature has been coded for the output. However, at the current stage it is impossible to change this during runtime as the ComboBoxes provided for the Input and Output types do not respond to user input, therefore by default the plugin will only expect to work with Stereo Input and Output. This can be changed at the code level by changing the values in the IF statements in the ImageWidener.cpp file manually as desired. 


This is obviously an undesirable feature which will be fixed in future revisions.  Other important aspects to consider for future improvements would be to make the code more efficient, for example finding a way of avoiding the repetition of the processing for each input type, as well as developing a more visually pleasing GUI. It would also be interesting to expand upon other features in the future, like for example extending the capabilities of the filters to additional bands as well as adding some individual gain control for each band. An other feature could potentially be to have both stereo and mid/side outputs in parallel.  

## **INSTALLATION**
 Free to download! Requires Juce and any compiler of your choice! Any collaboration is welcome!!
 
## **References **
McAllister, M. (2023). Mid/Side Processing Explained. [online] Produce Like A Pro. Available at: https://producelikeapro.com/blog/mid-side-processing/ [Accessed 28 Apr. 2023].

Hack Audio. (n.d.). MS Encoding. [online] Available at: https://www.hackaudio.com/digital-signal-processing/stereo-audio/mid-side-processing/ms-encoding/ [Accessed 28 Apr. 2023].

Hack Audio. (n.d.). MS Decoding. [online] Available at: https://www.hackaudio.com/digital-signal-processing/stereo-audio/mid-side-processing/ms-decoding/ [Accessed 28 Apr. 2023].

Hack Audio. (n.d.). Stereo Image Widening. [online] Available at: https://www.hackaudio.com/digital-signal-processing/stereo-audio/stereo-image-widening/ [Accessed 28 Apr. 2023].

