# Goals:
 - The main focus of this lab was to knock off the dust and rust from my python skills!
 - Some of the main points of interest were:
   * Print Statements
   * Conditionals
   * Functions
   * if and while loops
   * plotting with matplotlib
# Overview:

## Print Statements:
 - We began by working with f-strings and string formatting within if statements
``` python
myration = 10/3
print(f"my ratio = {myratio}")
print(f"my ratio = {myratio:.2f}")
```

## Lists:
 - We practiced appending new values to lists, placing lists in f strings, and list indexing
``` Python
words = ['Once upon a ','midnight dreary ','while I pondered ','weak and weary']
print(f'There are {len(words)} words in words')
print(words[2])
words.append('Grace is Amazing')
```

## Loops:
-for loops and a variety of while loops were used as well!!!!!!! :)

-While loops ->
``` Python
# Use a while loop to add up the multiples of 3 (starting at 0), while the total is less than 100.
mult = 0
vals = 0
while (mult + vals) < 100:
  if (vals % 3 == 0):
      mult = mult + vals
  vals += 1
mult
```

- for loops ->

``` python
# Use a for loop to add up the multiples of 3 that are less than 100.
multiples = 0

for i in range(0,100):
  if i % 3 == 0:
    multiples = multiples + i
print(multiples)
```

## Conditionals:
- running multiple comparison tests using conditionals as well as using them in for loops
``` Python
# Test whether or not 18/2 is the same as 36/4
18/2 == 36/4
```

``` Python
if 25*32 > 17*49:
  print(25*32)
else:
  print(17*49)
```

## Functions:
- We created a feet to miles conversion function
``` Python
def feet2miles(feet):
  mil = feet/5280
  return mil
```

## Plotting:
- We made a series of plots that mapped the acceleration, velocity, and position of a ball as it was thrown from a cliff
- For my code I calculated both the X and Y components and plotted them separately

``` Python
#### Im assinging this scenario a random angle of 78 degrees from the ground
degrees = 78 #degrees
theta = degrees * (np.pi)/180 #radians
time = np.linspace(0,2.5,100)
v_0 = 15 #m/s
accel = -9.81 #m/s^2

a_y = accel + 0 * time
a_x = 0 * time  ### Acceleration in the x direction is zero!

v_x = (v_0 * np.cos(theta)) + 0 * time
v_y = (v_0 * np.sin(theta)) + accel * time

x_pos = v_x * time
y_pos = v_y * time + 0.5* accel * time**2 + 50
```

 - Below is a sample of how we used subplots to actually create the plots

``` Python
plt.figure(figsize = (8,8))
plt.subplot(3, 2, 1)
plt.plot(time, y_pos)
plt.xlabel('Time (seconds)')
plt.ylabel('y (m)')

plt.subplot(3, 2, 2)
plt.plot(time, x_pos)
plt.xlabel('Time (seconds)')
plt.ylabel('x (m)')

plt.subplot(3, 2, 3)
plt.plot(time, v_y)
plt.xlabel('Time (seconds)')
plt.ylabel('v_y(t)')

### Not all of the code block ####
```

![image](https://github.com/user-attachments/assets/3d089d1e-6ba3-49f0-936c-f04366b2e9ea)
