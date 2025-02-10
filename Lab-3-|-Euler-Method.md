# Background:

-> Differential Equations: represents the rate of change of a function

-> Taylor Expansions: An summation that represents an approximation of a function by analyzing the functions derivatives

-> Euler Method: f(x + ^t) = f(x) + df/dt * ^t
is an approximation function that is based off of the taylor expansion!

# Lab:

-> We knew that the dN/dt = -N(t)/T where T =  half-life of the nuclei and N0 is the initial number of nuclei

-> plugging this into the euler method we had a resulting function of N(t + ^t) = N(t) - (N(t)/T*)^t

-> We ran both the euler method and the analytical method on a series of 100 nuclei with a T = 1 sec and ^t = 0.05. These plots are seen below:

![image](https://github.com/user-attachments/assets/b95d66b4-d6a1-40e5-bd9a-b5c440b730ae)

-> We then analyzed how the euler method and the approximation method differ from one another with varying ^t values. for small ^t the euler approximation and the analytical approximation were very similar, however as the size of ^t starts to increase the two methods begin to differ.
![image](https://github.com/user-attachments/assets/02dfea59-23f4-4203-ba54-97d98262077c)


