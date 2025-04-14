# Background:
 * In 1985 a devastating earthquake shook Mexico City, leading to vast damage and destruction in the metropolis. One particular consequence of this earthquake was the destruction of buildings between 6-15 stories, while other structures below and above that range remained standing.
 * The goal of this lab is to investigate the specific wave frequencies of this earthquake using a fourier transform, and then we will see if these wave frequencies match the resonance frequencies of buildings between 6-15 stories. 

## Key Equations:

The equation below describes the resonant frequencies of buildings based in the height of the structure (in stories)

$f_0 = \frac{10}{N_{stories}}$

# LAB:
## Where do earthquakes occur?
 * To begin our assessment we first wanted to visualize the location of earthquakes around the world in terms of severity. Using location data on over 19000 earthquakes, we created a world plot that marks the epicenter of the earthquake and colors the point in terms of severity.

![image](https://github.com/user-attachments/assets/d9f26e82-5e9e-4847-8172-5061848f7ddc)

 * As can be seen nearly all earthquakes fall along a set of lines around the world. These correspond tectonic fault lines where two tectonic plates are interacting, either pulling apart, subducting, or sliding against one another.

 * When looking at these earthquakes it is also important to note that smaller earthquakes (magnitude < 5) are much more likely to occur than those on the stronger side. This is visualized in the histogram below.

![image](https://github.com/user-attachments/assets/5bce4608-3dbd-409a-8a5a-1fd701c9c5b8)

## Analyzing the 1985 Mexico City Earthquake
 * The data for the earthquake measures three things: the acceleration, velocity, and displacement of the seismograph. This information is visualized below.

![image](https://github.com/user-attachments/assets/98442f42-d44d-47fa-920d-b715ed38ef2d)

 * We used numpy's fast fourier transform program to run our fourier analysis on all three waves measured during the earthquake. 

![image](https://github.com/user-attachments/assets/f88c7875-d88e-44ff-a4e5-d4601f8dd233)

 * As can be seen in the blown up plot below, the main frequency detected was ~0.49 Hz with many smaller residual frequencies detected between 0.25 - 0.55 Hz.

![image](https://github.com/user-attachments/assets/f3fac811-aa51-443a-8194-5d7e157d832b)

 * When entered into our equation for buildings that would have the same resonant frequency as these earthquakes, we see that they would need a height between ~18-20 stories, which is slightly greater than the range for the buildings in Mexico, but not too far off. This could give some weight to the idea that the reason these buildings fell is because they had a resonant frequency that matched that of the earthquake.

## Avoiding this in the future

 * My recommendation to Mexico City building code workers would be to consider adding more stringent reinforcement requirements for buildings between 6-15 stories because these are the buildings that are the most at risk should another earthquake strike. Specifically, these building codes should require cross bracing for lower floors and stronger internal reinforcements to ensure building stability.

## References:
 * The seismic data come from [https://www.strongmotioncenter.org/vdc/scripts/event.plx?evt=125](https://www.google.com/url?q=https%3A%2F%2Fwww.strongmotioncenter.org%2Fvdc%2Fscripts%2Fevent.plx%3Fevt%3D125)

 * Symans, M. 2009, Homework 2, Problem 2, CIVL 6490

 * Wikipedia, [https://en.wikipedia.org/wiki/1985_Mexico_City_earthquake](https://www.google.com/url?q=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2F1985_Mexico_City_earthquake)
