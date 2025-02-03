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
