## Stuff in Pandas I don't use often enough

### np.where

`df['category'] = np.where(df.length < 50, 'short', 'long')`

[source](https://stackoverflow.com/a/51101534/5056689).


### melt

[Docs](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.melt.html)

***

You can use `pd.to_datetime('1999-06-01')` to get a date in a datetime format, no need to import datetime.