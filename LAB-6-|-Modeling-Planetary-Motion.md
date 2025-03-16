# Overview:
- The main goal of this lab is to model the motion of a star and planet system (specifically a planet orbiting the Sun)

- We are using a Euler-Cromer system to calculate our planetary velocity and position

- Lastly, we modeled a more eccentric orbit by altering the planets initial conditions

- Acceleration Equation used: $\frac{4\pi^2(x|y)}{radius^3}$
# Lab:
- In order to model the motion of the planet-star system we needed three main functions:
* Initialize function:
``` python
def initialize(x0, y0, v0x, v0y, tmax, dt):
  nsteps = int(tmax/dt)
  t_arr = np.zeros(nsteps)
  x_arr = np.zeros(nsteps)
  x_arr[0] = x0
  y_arr = np.zeros(nsteps)
  y_arr[0] = y0
  vx_arr = np.zeros(nsteps)
  vx_arr[0] = v0x
  vy_arr = np.zeros(nsteps)
  vy_arr[0] = v0y
  return t_arr, x_arr, y_arr, vx_arr, vy_arr
```
\
Initialize preps all the arrays that will store our data values that we will later calculate as well as placing in the system's initial values as the first entry in the necessary arrays.
* Distance Function:
```Python
def distance(x, y):
  r = np.sqrt(x**2 + y**2)
  return r
```
\
While small in length and simple in theory, this function is incredibly important in the overall success of our model because we require accurate distance measurements between the planet and its host star to calculate gravitational acceleration and the changes to the planets position and velocity.
* Calculate Function:
```python
def calculate(t_arr, x_arr, y_arr, vx_arr, vy_arr, dt, cromer = True):
  for i in range(len(t_arr) - 1):
    t_arr[i+1] = t_arr[i] + dt
    radius = distance(x_arr[i], y_arr[i])
    vx_arr[i+1] = vx_arr[i] - (4*np.pi**2*x_arr[i])/(radius**3) * dt
    vy_arr[i+1] = vy_arr[i] - (4*np.pi**2*y_arr[i])/(radius**3) * dt
    if cromer:
      x_arr[i+1] = x_arr[i] + vx_arr[i+1]*dt
      y_arr[i+1] = y_arr[i] + vy_arr[i+1]*dt
    else:
      x_arr[i+1] = x_arr[i] + vx_arr[i]*dt
      y_arr[i+1] = y_arr[i] + vy_arr[i]*dt
  return t_arr, x_arr, y_arr, vx_arr, vy_arr
```
\
This function is the bread and butter of our program, because it handle all of our calculations for acceleration, velocity, and position. It also contains an if statement that will allow for us to compare the Euler-Cromer Solution to the plain Euler solution later.
# Results Pt. 1:
Given the following initial conditions:
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years
```
The planetary motion model outputs the following solution:

![image](https://github.com/user-attachments/assets/69bc8b43-85a4-400c-b1a5-3cc9241238fc)
\
This solution shows that the Earth has a nearly circular orbit with only slight variations over time (because it's actually an ellipse). The magnitude of the velocity stays fairly consistent but the X and Y velocity components change with time!
# Results pt.2:
Next, we altered the initial condition so the Earth orbit specifically by increasing its velocity by 1 AU/yr radian and decreasing its velocity by 1 AU/yr
* Minus 1 AU/yr velocity:
![image](https://github.com/user-attachments/assets/0125560e-a85e-43fa-8a36-2488d94ca4b1)
\
* Plus 1 AU/yr velocity:
![image](https://github.com/user-attachments/assets/d6ac6e97-0d6d-44d4-806f-d61b82193b99)
\
When the initial velocity is increased the Earth is push into a more elliptical orbit, with the sun located in the focus closest to the starting location. When the initial velocity is decreased the Earth is again push into a more elliptical orbit, however one with the sun located in the focus furthest to the starting location.
# Stability of our model:
When the time step is increased to 4 years (with our original initial conditions put back in place), the planet does not seem to experience any significant altering in its orbit as seen below
\
![image](https://github.com/user-attachments/assets/340ef628-a132-4d59-a1c0-b1a0d4e03f30)
\
HOWEVER, we you switch off the ```python cromer = True``` variable in our calculate function and instead only use the Euler method, the planets orbit becomes incredibly unstable and the Earth begins to fall in toward the sun.
\
![image](https://github.com/user-attachments/assets/99701451-fa26-49eb-a6d3-a2deb795b13e)
\
This is caused by the fact that the Euler only method does not conserve energy and overtime our planetary system begins to lose its energy and spiral in toward the sun.
\
# Modeling Saturn for Funsies:
New initial conditions for Saturn's orbit using our eccentricity equations!
``` python
a = 9.54
e = 0.056
x0 = a*(1 + e)  # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = np.sqrt(4*np.pi**2)*np.sqrt(((1-e)/(a*(1+e)))*(1+(5.7e26)/(2e33))) # initial y velocity in AU/yr
tmax = 29.5 # time in years
dt = 0.01 # time step in years
```
Plot!
\
![image](https://github.com/user-attachments/assets/a10622d6-195c-4495-9b67-8b723f404061)



