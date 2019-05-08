
#### Legend(ary!)
+ [Remove the legend on a matplotlib figure](https://stackoverflow.com/questions/5735208/remove-the-legend-on-a-matplotlib-figure):<br>
     `ax.legend().set_visible(False)`


+ [Change legend's labels in matplotlib](https://stackoverflow.com/a/35388083)<br>
     `ax.legend(labels=mylabels)`



#### Misc
+ Display cleanly in Jupyter:
  + Add a semicolon `;` at the end of the last statement ([example](https://stackoverflow.com/a/38970138/5056689))
  + write `plt.show()` at the end of your drawing code.
  + bind a variable to the plot: `_ = plt.plot(a)`. (see more [here](https://stackoverflow.com/a/25790871/5056689))