# Overview:
-> The focus of this lab was various ways to model simple harmonic oscillators

-> Our modeling consisted of an analytical solution:
$x(t) = A cos(\omega t - \phi)$

-> The Euler method for approximating velocity and position:
$x(i) = x(i-1) + v(i-1)  \Delta t$

-> And lastly the Euler-Cromer method ( used current velocity instead of the last velocity value:
$x(i) = x(i-1) + v(i)  \Delta t$

# Lab:
-> The main goal of the lab is to make a model that recreates the data of a known SHO

-> The actual data for our oscillator is shown below:
![image](https://github.com/user-attachments/assets/4cc8344d-385d-4d5b-83c3-812284ca3c4a)

## Analytical Solution:
-> We estimated values for T and A by eye (initially we started with T=0.8 sec and A = 0.04 m) and then we did some by-eye fitting to correct the values!

``` python
def fit_SHO(A, omega, phi, t):
  position = A * np.cos(omega * t - phi)
  return position
```

``` python
T = 0.75
A = 0.043
omega = (2*np.pi)/T
phi = -(np.pi)/4
fitted_pos = fit_SHO(A, omega, phi, time)

plt.figure()
plt.plot(time, position, label = 'Data')
plt.plot(time, fitted_pos, label = 'Fit')
plt.ylabel('Position (m from center)')
plt.xlabel('Time (s)')
plt.legend(loc = 'upper right')
```
![image](https://github.com/user-attachments/assets/292ff8ad-7857-4c42-b227-27d5967033bf)

-> Best fit values were
 * A = 0.045 m
 * T = 0.75 sec
 * $\omega = \frac{2 \pi}{T} = 8.378$
 * $\phi = -\frac{\pi}{4}$

## Euler Method
-> Like much of the other euler labs, we created a function for acceleration, initialization of our arrays, and then a compute function. Once these were created we plotted our results.

``` Python
def accel_SHO(k, m, x):
  """
  description:
  This function calculates the acceleration of a mass on a spring using hooke's law
  parameters:
  Spring Constant (k) - float
  mass (m) - float
  displacement from equi (x) - float
  return:

  acceleration of the mass (accel) - float

  """
  accel = -(k * x) / m
  return accel

```
^^^^ Only dealing with the spring force

```Python
def initialize(x0, v0, tmax, dt):
  """
  description:
  creates a set of arrays that will hold our time, position, and velocity values (filled with placeholder zeros)

  parameters:
  initial x val (x0) - float
  inital v val (v0) - float
  maximum time value (tmax) - float
  time steps (dt) - float

  return:
  time array, position array, velocity array
  """
  nsteps = int(tmax / dt)
  v_array = np.zeros(nsteps)
  v_array[0] = v0
  pos_array = np.zeros(nsteps)
  pos_array[0] = x0
  time_array = np.zeros(nsteps)
  return time_array, pos_array, v_array
```
```Python
def calculate(t, pos, vel, k, m, dt):
  """
  description:
  computes the euler solutions for a SHO for position and velocity

  parameters:
  time (t) - array
  position (pos) - array
  velocity (vel) - array
  Spring Constant (k) - float
  mass (m) - float
  time steps (dt) - float

  return:
  time array, position array, velocity array
  """
  for i in np.arange(1, len(t)):
    pos[i] = pos[i-1] + vel[i-1] * dt
    vel[i] = vel[i-1] + accel_SHO(k, m, pos[i-1]) * dt
    t[i] = t[i-1] + dt
  return t,pos, vel 
```
```Python
x0 = position[0]
vx0 = velocity[0]
A = 0.043
m = 0.15
k = omega_sq * m

# set the time step 
dt = T/100

# set tmax
tmax = 5 * T

#initialize
t_0, pos_0, v_0 = initialize(x0, vx0, tmax, dt)

#calculate
t_full, pos_full, v_full = calculate(t_0, pos_0, v_0, k, m, dt)

plt.figure(figsize = (8,6))
plt.plot(t_full, pos_full, label = 'Euler')
plt.plot(time, fitted_pos, label = 'Analytic')
plt.legend()
```
![image](https://github.com/user-attachments/assets/8488fd5f-1502-458b-a15c-82023acf5412)

-> As can been seen in the plot, the euler solution violates conservation of energy laws because the spring keeps increasing in amplitude, which would require a constant supply of energy to make possible. This is confirmed when you plot the energy vs. time of the Euler solution.

$E_{tot} = 0.5 m v_{x}^{2} + 0.5 k x_{pos}^{2}$

![image](https://github.com/user-attachments/assets/d4be2c5c-df50-419c-a612-8fc45eacca4b)

## Euler-Cromer Method:

-> Only a slight change to your calculate function where you use the current velocity instead of the earlier velocity
```python
def euler_cromer_calculate(t, pos, vel, k, m, dt)
for i in np.arange(1, len(t)):
    vel[i] = vel[i-1] + accel_SHO(k, m, pos[i-1]) * dt
    pos[i] = pos[i-1] + vel[i] * dt
    t[i] = t[i-1] + dt
  return t,pos, vel 
```

![image](https://github.com/user-attachments/assets/5dc18a32-d0e2-4d85-b5c7-155c588f5fbd)

-> This is a much more accurate model because our energy level remains relatively constant and the amplitude remains constant!

-> recalculating energy vs time confirms this conclusion!

![image](https://github.com/user-attachments/assets/d286af89-657f-45c9-8a4e-b6ade9f43e98)

-> We finished the lab by creating the position vs. time plots for the euler-cromer solution:

![image](https://github.com/user-attachments/assets/f45d94e2-6648-4da7-9d3e-58d2257d0463)

## Bonus: Dampening

```Python
def accel_SHO_damp(k, m, x, vx, b):
  """
  description:
  This function calculates the acceleration of a mass on a spring using hooke's law
  parameters:
  Spring Constant (k) - float
  mass (m) - float
  displacement from equi (x) - float
  return:

  acceleration of the mass (accel) - float

  """
  accel = -(k * x) / m - (b * vx)/m
  return accel

```
![image](https://github.com/user-attachments/assets/e364fb84-77c2-4ac6-8da8-81bb513cc0ed)
