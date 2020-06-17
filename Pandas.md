## Stuff in Pandas I don't use often enough

### np.where

`df['category'] = np.where(df.length < 50, 'short', 'long')`

[source](https://stackoverflow.com/a/51101534/5056689).


### melt

[Docs](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.melt.html)

***

You can use `pd.to_datetime('1999-06-01')` to get a date in a datetime format, no need to import datetime.

***

### nlargest, nsmallest
[link](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.nsmallest.html)

show the records with the n highest / lowest values for a column.

```
df.nsmallest(n, column_with_values_to_sort)
```


###  filter on groupby
(search for Filtration [here](https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html))

e.g. ` df.groupby('B').filter(lambda x: len(x) > 2)`