Welcome to the IREC-Airbag-Analysis wiki!

# Using the script #
As stated in the README.md file, this script is the solution to a linear second-order differential equation for the motion of a spring system. The important parts of the script are the dampening coefficient, spring coefficient, time to rest, and impact velocity. These inputs determine the overall displacement of the "airbag" (being modeled as a spring). 

### The Equation ###

ma + rv + sx = 0

or

mx" + rx' + sx = 0

## The Inputs ##

The inputs make the script, as the saying goes "Garbage in, garbage out." Thus it is very important to assign the inputs values that are within a reasonable degree of reality. The most important being the time to rest. This must be relatively short. Most impacts with airbags last from 15 ms to 500 ms. 

The dampening coefficient describes the decay of the oscillation amplitude over time. Take the graph below as an example, 

![](https://ds055uzetaobb.cloudfront.net/image_optimizer/ce217c5c1be6aab37ff5f5e266914825adac8cc5.png)

Imagine a line connecting each crest until the decay reaches e^-1 (a common cutoff for oscillations since theoretically it would decay forever). This line is the degree to which the dampening coefficient causes the system to relax. 

The spring coefficient (sometimes referred to as stiffness) is the "fight" that the spring has. Imagine a very strong spring, one that cannot be compressed easily. That spring has a large spring coefficient. A spring that can be compressed easily has a small spring coefficient. 

The time to rest indicates how long it takes the system from the initial contact to come to rest, the moment before the "spring" rebounds (expansion). This is a difficult number to accurately determine, but the overall solution is not sensitive to this value. Thus, an approximation based on empirical data is sufficient. 

The impact velocity is very important. The solution to this system is heavily dependent on that. Therefore, it is a good idea to lockdown the desired impact velocity because if one must change it after a design has been completed, it could require a full design change. 

## Relating Inputs to Mechanical Properties ##

The spring and dampening coefficients are determined by the mechanical properties of the airbags. The spring coefficient is directly related to the amount of layers and toughness of the fabric. The dampening coefficient is related to those in addition to how they react over time. Unfortunately, these coefficients must either be found through through finite element analysis or testing. These coefficients are a function of geometry, thus empirical data will not be very accurate if the system is odd. 

