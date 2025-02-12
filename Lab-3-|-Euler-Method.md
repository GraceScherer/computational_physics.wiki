# Background:

-> Differential Equations: represents the rate of change of a function

-> Taylor Expansions: An summation that represents an approximation of a function by analyzing the functions derivatives

-> Euler Method: f(x + ^t) = f(x) + df/dt * ^t
is an approximation technique that allows you to model a first order differential equation as small time steps applied to the slope of the function!

# Lab:

-> We knew that the dN/dt = -N(t)/T where T =  half-life of the nuclei and N0 is the initial number of nuclei

-> plugging this into the euler method we had a resulting function of N(t + ^t) = N(t) - (N(t)/T*)^t

-> We ran both the euler method and the analytical method on a series of 100 nuclei with a T = 1 sec and ^t = 0.05. These plots are seen below:

![image](https://github.com/user-attachments/assets/b95d66b4-d6a1-40e5-bd9a-b5c440b730ae)

-> We then analyzed how the euler method and the approximation method differ from one another with varying ^t values. for small ^t the euler approximation and the analytical approximation were very similar, however as the size of ^t starts to increase the two methods begin to differ.
![image](https://github.com/user-attachments/assets/02dfea59-23f4-4203-ba54-97d98262077c)

# Euler Air Resistance Calculations:
-> Initial calculations only accounted for acceleration from the biker pedallong and neglected air resistance:
``` python
def intialize(v0, tmax, dt):
  nsteps = int(tmax / dt)
  v = np.zeros(nsteps)
  t = np.zeros(nsteps)
  v[0] = v0
  return v, t

def calculate(t, v, dt, P, m):
  for i in np.arange(1, len(v)):
    v[i] = v[i-1] + acceleration(P, m, v[i-1]) * dt
    t[i] = t[i-1] + dt
  return v, t
```
![image](https://github.com/user-attachments/assets/589f0773-5108-4b02-9382-46ec8a37c7c1)

-> Altered the equations to then account for air resistance by adding in a new component to acceleration: a = (P/m*v) - (B2*v^2/m) where B2 is the air resistance coefficient (B2 = 0.5C*p*A where C is a constant (in this case 0.5), rho is air density (1.225) and A is the cross sectional area of the surface (0.33 for the biker)

``` python
def accel_resist(P, m, v, B2):
  a = (P/(m*v))-((B2*v**2)/m)
  return a

def calculate_resist(t, v, dt, P, m, B2):
  for i in np.arange(1, len(v)):
    v[i] = v[i-1] + accel_resist(P, m, v[i-1], B2) * dt
    t[i] = t[i-1] + dt
  return v, t
```
![image](https://github.com/user-attachments/assets/56e379fa-af9a-4428-891f-bfff99832964)
