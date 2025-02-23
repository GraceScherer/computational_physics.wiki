## Overview
-> While last week we focused on modeling a 1D projectile motion while assuming an euler approximation for air resistance, this week we worked on 2D projectile motion combined with an euler approximation for air resistance. Specifically we modeled the trajectory of a cannonball launched from a cannon, accounting for the initial velocity as well as the acceleration from gravity and air drag!

## Background:
-> The euler method is an approximation for an ordinary differential equation that used sligh iterations in your independent variable to measure slight changes to your dependent variable.

-> $v(t + \Delta t)  = v(t) + \frac{dv(t)}{dt} \Delta t$

## Lab
-> Solving For Air Resistance Coefficient -  we began by calculating B2, where

$B2 = \frac{1}{2} C \rho A$

-> We then used this Air Resistance Coefficient to created a Y and X acceleration function
 * Y acceleration in the most basic form was g (gravity) - drag
``` Python
def accel_y(v, vy, m, B2):
  accel = -9.81 - (B2/m) * v * vy
  return accel
```
 * X acceleration only consisted of the negative acceleration from drag
``` Python
def accel_x(v, vx, m, B2):
  accel = - (B2/m) * v * vx
  return accel
```

-> Modeling 2D Motion - Given our initial values of: 
``` Python
#mass and radius of the cannonball
m =  10 #kg
r = 0.102 #m

#acceleration due to gravity
g = -9.81 #m/s^2

#initial conditions
theta0_deg = 30 # degrees
v0 = 700. #m/s for a cannon ball
# convert angle to radians - numpy functions need angle in radians!
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

#initial x and y velocities
v0x = v0 * np.cos(theta0_deg *(np.pi/180))
v0y = v0 * np.sin(theta0_deg *(np.pi/180))

#time step dt
dt = 0.5 #seconds
```
We were able to compute the euler approximation of a cannon ball launched into the air by a cannon that experiences drag due to the air. 

-> Code to compute the position and velocity of the cannonball is shown below
``` Python 
def xy_pos_v(dt, m, B2, y0, x0, v0x, v0y):
  y_pos = [y0]
  x_pos = [x0]
  vy = [v0y]
  vx = [v0x]
  t_values = [0]
  i = 1
  while y_pos[i-1] >= 0 :
    x_pos.append(x_pos[i-1] + vx[i-1]*dt)
    y_pos.append(y_pos[i-1] + vy[i-1]*dt)

    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)

    vx.append(vx[i-1] + accel_x(v, vx[i-1], m, B2)*dt)
    vy.append(vy[i-1] + accel_y(v, vy[i-1], m, B2,)*dt)
    t_values.append(t_values [i-1] + dt)
    i = i + 1
  return x_pos, y_pos, vx, vy, t_values
```

-> Our computation function runs on a while loop that requires y_position value to be positive. This allows us to compute the trajectory of the ball without knowing how many distinct time steps we will need to compute!

## Plots from our code!
-> These four plots are x_position, y_position, x_velocity, and y_velocity as they vary with time
![image](https://github.com/user-attachments/assets/6e3fc2f8-cadf-46cc-8d8c-595b70da79b9)

-> A final plot for the X and Y position of our cannon ball given our initial conditions is shown below

![image](https://github.com/user-attachments/assets/524d9687-a25d-40a8-8b31-927957ee08be)

-> Lastly we analyzed how various launch angles would alter the final destination of our cannon ball and found the cannonball traveled the farthest when the angle was ~ 30 degrees

![image](https://github.com/user-attachments/assets/588c70b9-2827-42bc-ab9d-a3b963908fc0)


