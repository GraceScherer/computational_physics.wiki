# Background:
## What are Fourier Transforms?
 - Invented by Joseph Fourier, the Fourier Transformation is a mathematical process that can decompose a function into its individual component functions.
 - The transform typically takes the form of:
 $F(f) = \int_{-\infty}^{\infty}f(t)e^{-i2\pi ft}dt$, where f is the frequency and t is the time
 - As we will see in this lab, Fourier Transforms have many use cases such as separating multiple entwined functions, picking out specific notes played in a musical chord, and estimating the frequency from observed data.

![image](https://github.com/user-attachments/assets/e0bb9f29-604b-4c44-924b-daaa1a941635)

(Image acquired from https://isaacscienceblog.com/2017/08/13/fourier-transform/)

# LAB:
## Summed Cosine Functions:
 * Imagine you were given data that you knew came from a set of cosine waves that had interfered, both constructively and destructively, with one another. If you tried to guess what the component waves would have looked like you would be stuck going through a lot of trial and error. For each set of summed waves you would be stuck guessing each waves amplitude, frequency, phase shift, how many wave there are, etc. 
 * For the first part of this lab we began with a problem vary similar to the scenario listed above (however in this case I myself do know the component waves) where I display how a fourier transform can tweeze out the information about the input cosine waves.
 * Below is a plot of the three component waves and the resulting summed cosine wave.

![image](https://github.com/user-attachments/assets/f465e3cd-f035-4922-8328-8123470fe625)

 * When this information is run through numpy's Real (real values only, not complex) Fast Fourier Transform the resulting plot of frequency (these values were calculated using numpy's rfftfreq algorithm) vs power show three major peaks that give us three major pieces of information. 

1) The number of cosine waves
2) The frequency of each cosine wave (note that the plot is in Hz and we made the cosine waves with angular frequency)
3) The amplitude of the cosine wave (this corresponds to the height of the power peak)

![image](https://github.com/user-attachments/assets/d5cad7f8-7eb8-410b-a3bf-01fc6aa7c418)

 * However, another benefit of fourier transformations is that they are (for most cases) reversible! When we feed in our power rfft data into numpy's irfft (inverse real fast fourier transform), the output array of f(x) values matches EXACTLY with our original summed cosine wave!

![image](https://github.com/user-attachments/assets/09346126-baf7-47d7-82ed-2fed6b126f2c)

- > Below is an example of the necessary code:

``` Python
Y = np.fft.rfft(cos_sum)

# set power equal to the absolute value of Y
power = abs(Y)

# set n equal to the length of the time array
n = len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure()
plt.plot(freq, power / 50)
plt.grid()
plt.xlabel('Frequency (Hz)')
plt.ylabel('Power')
```

## Solar Cycle: Analyzing Sunspots

 * Since 1749, astronomers have been counting the number of sunspots on the surface of the Sun and recording their data. When plotted as a function of time it become quite clear that there is a cyclical pattern in the number of sunspots and this led many to believe they could hint at some physically process that the Sun is undergoing.

![image](https://github.com/user-attachments/assets/938c16b2-b6a2-4906-b26b-8fd4715cf077)

 * This data is incredibly variable and while it may be easy to get a rough estimate on the frequency/period of this cycle, narrowing down on an exact value proves to easier said than done. We do not have this issue though, because we are using the power of a fourier transform to estimate the period of this cycle!

![image](https://github.com/user-attachments/assets/6a9b1db9-8307-42be-a1b1-137fc87933c3)

 * The frequency at which there is that massive spike is 136.652 months with is a cycle of 11.38 years. This value matches very close to the current accepted value of 11.1 years!

## Building a Square Wave:

 * Almost any wave can be recreated by combining a set of sine and cosine waves together, and to display the capabilities of this ability, we played around with a set of 50 sine waves in order to build a square wave!

 - > Below is an example of the necessary code:

``` Python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
sum = np.zeros(1000)
plt.figure
for i in range(1,100,2):
  a = a0/(i)
  w = w0*(i)
  # compute a new sine function
  sine = (a)*np.sin((w)*t)
  # plot the sine versus time
  plt.plot(t, sine)
  # add the new function to the sum
  sum = sum + sine
# plot the sumwave vs time
plt.plot(t, sum, c ='r')
plt.xlabel('Time (seconds)')
plt.ylabel('f(t)')
```

![image](https://github.com/user-attachments/assets/69e99eea-1d0e-4e69-97dd-6a20705938d2)

## Analyzing Musical Instruments:

 * For the last part of this lab we wanted to look at the fourier transform of a note played on a piano and trumpet with the goal of guessing what the note was!

 * When we pulled in the audio spectrum file and plotted it against itself the two instruments looked like this:

![image](https://github.com/user-attachments/assets/dff1acfb-1e3d-4f73-85f9-f39811238979)

 * Already its clear that there are distinct difference between these two instruments. The piano seems to start with a loud burst and then it slowly tapers out, which is what you would expect to see if you played a note and then let go of the key. The trumpet however starts quieter, gets louder, and stays consistently at the same volume.

 * When we run the audio data through the fourier transform and plot the freq vs power, the difference become even more apparent.

![image](https://github.com/user-attachments/assets/e350e109-8b1e-447e-be59-afd6bac69494)

 * The piano has a clear peak at ~525 Hz (or a C5) and then several smaller peaks at higher frequencies. The trumpet on the other hand has two big peaks at ~1125 Hz and ~1600 Hz, two mid sized peaks at ~525 Hz (again the C5) and ~2650 Hz, and a smattering of other peaks. 

 * What we are seeing here is the overtone notes that are created when these instruments are played. When both instruments played a C5 there was other frequencies that the instrument itself resonated at. These overtones can be heard and can in some cases, like with the trumpet, overpower the intended note that they attempted to play. 

 * In this case both of these instruments were playing a C5 note, which is located in the audible range for human hearing.

## Side Note:

 * I am writing up this wiki while listening to Alicia Keys' & Chaka Khan's tiny desk concerts and am having an amazing time :)