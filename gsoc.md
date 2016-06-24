GSOC NOTES:
===========

Use the unit framework to convert the data into categorical numbers
Enhance the unit framework to be more dynamic?

Plan

TASK 1
=======
1) get working formatters and tickers for strings

2) have it work with https://github.com/matplotlib/matplotlib/blob/master/lib/matplotlib/tests/test_ticker.py#L215

3) pie in the sky: have it working with bar 

Task 2 : Pandas
===============
1) Support for series catagory (should be thin wrapper where column name is extracted...maybe)

Test
=====
* ax.plot(['a','b','c'],[1,2,3])
* ax.plot(['a', 'b',c'],['good','bad','indifferent'])
* ax.bar(['a','b',c'], [)
* ax.plot(catagorical_series, [1,2,3])

Next
====
plt.plot(df['cat'], df['v'])
should just work with the unit frame

https://github.com/pydata/pandas/blob/master/pandas/tseries/converter.py
pandas/core/categorical.py

pandas units to convert to floating point positional
write ticker, formatter, locator

conversion: artist.py, axis.py
shouldn't touch the code that calls convertors, just get convertor working

misc notes: 
==============
build: export MPLLOCALFREETYPE=1 (& update docs)
pythonw -m "nose" test_categorical.py