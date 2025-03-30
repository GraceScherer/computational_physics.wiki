# Overview:
The lab goes over numerical integration through two main methods: Riemann Area summations and Monte Carlo approximation
# Background:
 * Trapezoid Integration -> Integration, in the simplest of terms, is solving for the area under a function. Instead of computing this area through more complex integrating methods we instead manually calculated the area of a set of trapezoids taken from under the function.
 * Monte Carlo -> Calculated by creating a set of random points (random x and y coordinates) and checking to see if these points fall above or below the curve. If we calculate the proportion of points below the curve we would also be calculating the proportion of the total area that is taken up by the function.
# LAB!
## Trapezoidal Integration
 * Below is the function we created to calculate the area of a set of trapezoids taken out from under a function. It works by taking the input x and y values and creating a trapezoid using x(i) and x(i+1):
``` python
def trap(x_arr, y_arr):
  area = 0
  for i in np.arange(len(x_arr)-1):
    new_area = ((y_arr[i]+y_arr[i+1])/2)*(x_arr[i+1]-x_arr[i])
    area = new_area + area
  return area
```

 * In order to test our function we tried to see if it could accurately calculate the area of a semi circle with radius 2. To do this we created a function called my circle to calculate the y value for an input set of x values and then ran our data points through the trap function:

``` python
def mycircle(x_arr, r=2):
  arr = np.sqrt(r**2-x_arr**2)
  return arr

x_arr = np.linspace(-2,2, 100)
y_arr = mycircle(x_arr)
trap_area = trap(x_arr, y_arr)
print(f'My calculated area value with the trapezoid method was: {trap_area:.5f}')
```
 * Our calculated area of 6.27644 was accurate with a % error of only 0.107% (actual value is 6.2832)

 * We then ran our trapezoidal function to see if it could accurately calculate the area under a Gaussian curve for 1 $\sigma$, 2 $\sigma$, and 3 $\sigma$. Below is our code to calculate with our percent errors.

```python
### Gaussian Function ###

def mygauss(x_arr, mean, sigma):
  const = 1/(np.sqrt(2*np.pi)*sigma)
  exp = np.exp(-0.5*((x_arr - mean)/sigma)**2)
  func_out = const*exp
  return func_out

### 1 Sigma ###
sigma = 1
mean = 0
x_arr = np.linspace(-sigma, sigma, 100)
y_arr = mygauss(x_arr, mean, sigma)
trap_area = trap(x_arr, y_arr)
trap_area

# My percent error was:-0.00241092591015921%

### 2 Sigma ###
sigma = 1
mean = 0
x_arr_2 = np.linspace(-2*sigma, 2*sigma, 100)
y_arr_2 = mygauss(x_arr_2, mean, sigma)
trap_area_2 = trap(x_arr_2, y_arr_2)
trap_area_2

# My percent error was:-0.0030779518603359%


### 3 Sigma ###
sigma = 1
mean = 0
x_arr_3 = np.linspace(-3*sigma, 3*sigma, 100)
y_arr_3 = mygauss(x_arr_3, mean, sigma)
trap_area_3 = trap(x_arr_3, y_arr_3)
trap_area_3

# My percent error was:-0.000815833591876236%

```
## Monte-Carlo Integration:
 * Below is our function that creates our array of random points, then checks to see if they are above or below the input function (in this case it is again our semi-circle with radius 2), and then calculates the proportion of below the line points. 

```Python
def mcintegrate(x_min, x_max, y_min, y_max, num_points, visualize = False):
  x_arr = np.random.uniform(low = x_min, high = x_max, size=num_points)
  y_arr = np.random.uniform(low = y_min, high = y_max, size=num_points)
  index_above = []
  index_below = []
  for i in np.arange(len(x_arr)-1):
    if mycircle(x_arr[i]) < y_arr[i]:
      index_above.append(i)
    else:
      index_below.append(i)
  area_tot = (y_max-y_min)*(x_max-x_min)
  prop = len(index_below)/(len(index_above)+len(index_below))
  area_circle = area_tot * prop
  if visualize:
    plt.figure(figsize = (18,9))
    plt.scatter(x_arr[index_above], y_arr[index_above], label = 'Above', c = 'skyblue')
    plt.scatter(x_arr[index_below], y_arr[index_below], label = 'Below', c = 'darkorange')
    plt.plot(x_arr_circle, y_arr_circle, c = 'black')
  print(f'Area of the circle is {area_circle:.4f}')

```

 * Running this on 2 million random points (which is quite overkill) we calculated an area of 6.2867. This computation is visualized in the plot below with orange dots representing below the curve points and blue dots representing above the curve points.

![image](https://github.com/user-attachments/assets/01b31eb4-cea1-4e10-ba3f-f81e20c9f966)
