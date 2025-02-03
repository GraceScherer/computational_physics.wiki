# Goals:
 - Practice our plotting skills by creating a variety of plots, including:

 -> Histograms   
 -> Polar Plots  
 -> standard scatter plots  
 -> Images  
 -> line-fitting plots  
 -> 3D plots!

# Overview:
## Scatter Plots:
* varying color based on the temp values
* Inverting Axes
``` Python
plt.plot(temp, mag, alpha = 0.5, c = temp, cmap = 'hot')
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
```
![image](https://github.com/user-attachments/assets/292f50a3-9a3a-4545-addc-a85592384a63)

## Polar Plots:
* How to call various projections (such as polar)
``` Python
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
```
![image](https://github.com/user-attachments/assets/f1cd9cbf-d5f2-435e-b48d-1163611eeea5)

## Calling images:
* Used wget and linux command to pull the image from the internet
* Then used plt to display the image

```Python
!wget http://www.envisionarchitects.com/files/9615/5017/1251/Siena_Obs_3.jpg
# Outputted that the image was saved as 'Siena_Obs_3.jpg'

myimage = image.imread("Siena_Obs_3.jpg")
plt.imshow(myimage)
```
![image](https://github.com/user-attachments/assets/0e1c3810-1cd8-4e74-811a-49f189b49c44)

## Fitting a Line:
* used np.polytfit to calculate slope and intercept of my data (was a first power function so that is why polyfit is -> np.polyfit(x, y, 1)

``` Python
plt.scatter(frequency, voltage)
plt.xlabel('Frequency (hertz)')
plt.ylabel('Voltage (volts)')

slope, intercept = np.polyfit(frequency, voltage, 1)

x_fit = np.linspace(np.min(frequency), np.max(frequency), 100)
y_fit = slope * x_fit + intercept

plt.plot(x_fit, y_fit, color = 'r')
```
![image](https://github.com/user-attachments/assets/ecd6c859-a99f-4f64-a5c2-1446fa16318e)

## Histograms:
* used vertical lines to mark the mean (red line) and +/- 1 std (black dashed lines)

``` Python
gauss_values = np.random.normal(size=1000)
plt.hist(gauss_values)
gauss_mean = np.mean(gauss_values)
gauss_std = np.std(gauss_values)

plt.axvline(gauss_mean, color = 'red')

plt.axvline((gauss_mean - gauss_std), linestyle = '--', color = 'black')
plt.axvline((gauss_mean + gauss_std), linestyle = '--', color = 'black')
```
![image](https://github.com/user-attachments/assets/8a5950ca-bec9-43e1-ab8a-78d4f68bd66e)

## 3D Plots:
* not much editing here, I just ran the code
* This is good code to have though in case we do 3D plots in the future!!!!
``` Python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

plt.title('A bead of water flowing down a spring')
```
![image](https://github.com/user-attachments/assets/9ee890f3-5bad-4247-99cd-e81d948a259d)
