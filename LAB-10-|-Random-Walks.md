# Background:

 * Random Walks - these take the form of a marker making the same length of stride however the direction that the move in is completely random. Their path therefore is completely random and can take an entirely new form each time the program is run!

 * Mean Square Distance ($<x^2>$) - for this lab we calculated the mean square distance of a set of 500 walkers to see how far the walkers made it from the starting point on average.

# Lab: 

## Rolling Die:

 * To begin our investigation we need to understand how Numpy's random integer programs work. We created a die rolling function and then created a histogram comparing 10, 100, and 1000 values of this role.

![image](https://github.com/user-attachments/assets/6dc96d73-2f99-40a3-b346-53998bc9859f)

 * As can be seen, as we increase the total number of die rolls the overall distribution of values becomes fairly uniform.

## 1-D Random Walker:

 * Our random walker works in three steps: a random number between 0 and 1 is generated, if the value is greater than 0.5 the waker moves up one step or vice versa, and lastly the step is added to the total walker position.

 * Below is a plot of two walkers position for 100 steps

![image](https://github.com/user-attachments/assets/7bab93ab-90ae-422c-812b-ce82f3ee820e)

``` python 
# 1-D randomwalker function
def randomwalker(Nsteps = 100, stepsize = 1):
  xarr = np.zeros(Nsteps)
  i = 0
  while i < Nsteps - 1:
    rand = np.random.random()
    if rand < 0.5:
      xarr[i+1] = xarr[i] - stepsize
    else:
      xarr[i+1] = xarr[i] + stepsize
    i += 1
  return xarr
```

 * How does the mean distance square value look for 1-D random walkers?
When run o a step size of 1 the following plot is created (the blue line is a best fit estimation using numpy polyfit)

``` python
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
i = 0
while i < Nwalkers - 1:
# after each call, square the x values that are returned and add them to xsum
  vals = (randomwalker())**2
  xsq_sum = xsq_sum + vals
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
  xsq_ave = xsq_sum/500
  i += 1

## Plotting
plt.figure()
plt.plot(np.arange(0,100), xsq_ave, marker = '^', color = 'red', label = 'Data')\

# fitting a polynomial to my data
x_arr = np.linspace(1,100, 100)
slope, intercept = np.polyfit(x_arr, xsq_ave, deg = 1)
y_arr = slope*x_arr + intercept
plt.plot(x_arr, y_arr, label = f'Best Fit: m = {slope:.3f}, i = {intercept:.3f}')
plt.xlabel('Number of Steps')
plt.ylabel(f'<$x^2$>')
plt.legend()
```

![image](https://github.com/user-attachments/assets/c18ab0f9-966a-40f3-944a-891a13b518e1)

 * However at this point we don't know what variables in the random walkers motion that could be dictating the shape of this line. So we ran the above code for a walker with a step size of 2, 3, and 4.

![image](https://github.com/user-attachments/assets/cd893f20-bcaa-46a0-97e7-f68da91524b4)

![image](https://github.com/user-attachments/assets/02382cce-9404-4b7c-8625-efbdbbea4b7a)

![image](https://github.com/user-attachments/assets/e874ac9b-8e79-4102-ad3e-55c828e94c5a)

 * From these plots we can see that the slope for the mean squared distance is squared step size.

## 2-D Walker: 

 * This stage is similar to the previous 1-D section, however we are now accounting for both the x and y direction. In order to do this we switched our random integer to be between 0 and 2 $\pi$ and let this be the angle of direction, then we calculated the x and y components from this angle.

``` python
def randomwalker_2d(Nsteps = 100, stepsize = 1):
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)
  for i in np.arange(0, Nsteps-1):
    rand = np.random.randint(0, 2*np.pi)
    x = np.cos(rand)*stepsize
    y = np.sin(rand)*stepsize
    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y
  return xarr, yarr

testx, testy = randomwalker_2d()
plt.figure()
plt.plot(testx, testy)
plt.xlabel('X Position')
plt.ylabel('Y Position')
```

![image](https://github.com/user-attachments/assets/632c07ea-4be4-41c3-93bd-148716e67d19)

 * The mean square distance is also found to be proportional to the step size as it was in the 1-D stepper

``` python
Nwalkers = 500
xysq_sum = np.zeros(Nsteps)
i = 0
while i < Nwalkers - 1:
# after each call, square the x values that are returned and add them to xsum
  x_vals, y_vals = randomwalker(stepsize = 1)
  vals = (x_vals)**2 + (y_vals)**2
  xysq_sum = xysq_sum + vals
# once the loop is over, divide xsum by the number of walkers to get xsq_ave
  xysq_ave = xysq_sum/Nwalkers
  i += 1

plt.figure()
plt.plot(np.arange(0,100), xysq_ave, marker = '^', color = 'red', label = '2D Walker')
x_arr = np.linspace(1,100, 100)
slope, intercept = np.polyfit(x_arr, xysq_ave, deg = 1)
y_arr = slope*x_arr + intercept
plt.plot(x_arr, y_arr, label = f'Best Fit: m = {slope:.3f}, i = {intercept:.3f}')
plt.xlabel('Number of Steps')
plt.ylabel(f'<$r^2$>')
plt.legend()
```

![image](https://github.com/user-attachments/assets/d4edb19f-b218-4924-bbbf-0f4581ca58d1)

## Brownian Motion:

 * The brownian model is nearly identical to the 2-D randomwalker, however the particle is now said to be contained in a box, meaning that we needed to include a conditional that looped the program until the particle is back in the box should it try to exit.

``` python
def brownian_2d(Nsteps = 100, stepsize = 1):
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)
  for i in np.arange(0, Nsteps-1):
    rand = np.random.randint(0, 2*np.pi)
    x = np.cos(rand)*stepsize
    y = np.sin(rand)*stepsize
    xnew = xarr[i] + x
    ynew = yarr[i] + y
    while (xnew < -10) | (xnew > 10) | (ynew < -10) | (ynew > 10):
      rand = np.random.randint(0, 2*np.pi)
      x = np.cos(rand)*stepsize
      y = np.sin(rand)*stepsize
      xnew = xarr[i] + x
      ynew = yarr[i] + y
    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y
  return xarr, yarr

brownx, browny = brownian_2d(Nsteps = 1000)
plt.figure()
plt.plot(brownx, browny)
plt.xlabel('X Position')
plt.ylabel('Y Position')
```

![image](https://github.com/user-attachments/assets/4e780bdd-3b54-4c90-aafe-d34ff1d94ef1)