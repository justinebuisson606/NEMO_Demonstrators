# Sequential flux calculations for multi-dimensional advection¶

## Problem

We showed that in many of the advection schemes the behavior in multiple dimensions is not necessarily as good as the one dimensional behavior. For many schemes this results in shape distortion.
This problem is likely related to the two components of horizontal fluxes being treated independently. 

To try to solve this problem we used the flux splitting methods that follows : 

We introduce : 

$$
T^{n + 1/2}  = T^n - \frac{\Delta t}{\Delta x} (\delta_i(uT^n) - T^n\delta_i u )
$$

This value is a guess of the tracer value using the flux along the x axis that will help us better estimate the flux along the y axis  : 

$$
T^{n+1}  = T^{n + 1/2} - \frac{\Delta t}{\Delta x} (\delta_j(vT^{n+1/2}) - T^{n+1/2}\delta_j v )
$$

We have adopted a variant on the standard splitting method  alternating order each time step to preserve symmetry. 

Therefore for a uniform current the algorithm (ie $\delta_i u = \delta_j v = 0$)follows this structure : 

## Algorithm

if $n = 2p$ : 

$\quad T^{n + 1/2}  = T^n - \frac{\Delta t}{\Delta x} \delta_i(uT^n)$

$\quad T^{n+1}  = T^{n + 1/2} - \frac{\Delta t}{\Delta x} \delta_j(vT^{n+1/2})$

elif $n = 2p + 1$: 


$\quad T^{n + 1/2}  = T^n - \frac{\Delta t}{\Delta x} \delta_j(vT^n)$

$\quad T^{n+1}  = T^{n + 1/2} - \frac{\Delta t}{\Delta x} \delta_i(uT^{n+1/2})$

The expression of each term and operator depends on the spatial scheme.
