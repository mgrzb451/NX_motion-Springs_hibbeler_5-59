# NX Motion Simulation - Springs - Hibbeler 5-59
This time we're going to use Dynamic Simulation and compare with analytical solution

<img src="https://github.com/mgrzb451/NX_motion-Springs_hibbeler_5-59/blob/main/assets/hand_calc.jpg" />

## Analytical Solution Plot
Huh, I learned how to create plots in Google Sheets as a bonus 😀

It's honestly easier with <code>matplotlib</code> and <code>seaborn</code>, but this works too

<img src="https://github.com/mgrzb451/NX_motion-Springs_hibbeler_5-59/blob/main/assets/theta_plot.jpg" />

# Results
We perform a Dynamic Simulation going through the entire span of 0<sup>o</sup> - 90<sup>o</sup> and we're looking for angles where the Moment on support A equals 0 Nm
<img src="https://github.com/mgrzb451/NX_motion-Springs_hibbeler_5-59/blob/main/assets/result.gif" />

I think the differences in results between analytical and simulation solutions are most likely due to adaptaions in the system I had to include to translate the 2D textbook problem into a 3D model 🤔

<img src="https://github.com/mgrzb451/NX_motion-Springs_hibbeler_5-59/blob/main/assets/result_data.jpg" />

# I learned
- Creating Vector Forces with constant absolute direction
- Plotting results in a Split Viewport during animation
- Creating plots with a custom x-axis
- Simulation results are not the end-all answear
