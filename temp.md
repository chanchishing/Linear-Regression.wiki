## Violation of Linearity Assumption

### Fitted Vs Observed Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/FittedvsObservedValuesPlot.png"  width="700" />

If linearity is followed, the fitted and observed value will approx. equal and will scatter around a straight line of fitted value=observed value in the fitted and observed value plot as show on the left above.  The right diagram that the fitted and observed value does not follow a general pattern of a straight line of fitted value=observed value.  

### Residual Vs Predicted Value Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsPredictedValuePlot.png"  width="700" />

If linearity is followed, the mean of the residue predicted value will be zero therefore the Residual Vs Predicted Value Plot will scatter evenly above and below zero for all different predicted values as the left chart above.  The right chart is based on a data set not following linearity indicates that some regions (predicted value smaller than 0 and greater than 2) the residual is above zero and some region (0 < predicted value < 2)is below zero. 


## Violation of Independence Assumption

Special attention needed the to be pay on below methods, these method could only detect correlation of of adjacent data point and therefore depending on the ordering of data, in real situation the correlation may not be on adjacent index (e.g. the data point are parodically correlated)

### Residual Vs Index Plot
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/ResidualsvsIndexPlot.png"  width="700" />

Detect ordering of data that reveal a correlation structure (spatially or temporally) by plotting the residual against the index/time (ordering) of data.    For example the above plot show some periodic structure (increase then decrease and then increase again) of the residual as we move along the index/time of data point.  This indicates a violation of the assumption the independence assumption.

### Successive Residual Plot.png
<img src="https://github.com/chanchishing/Linear-Regression/blob/main/image/SuccessiveResidualPlot.png"  width="700" />
