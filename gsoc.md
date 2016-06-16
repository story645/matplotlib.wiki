GSOC NOTES:
===========

Use the unit framework to convert the data into categorical numbers
Enhance the unit framework to be more dynamic?

Plan

TASK 1
=======
1) get working formatters and tickers for pandas categorical dataframe

2) have it work with https://github.com/matplotlib/matplotlib/blob/master/lib/matplotlib/tests/test_ticker.py#L215

3) pie in the sky: have it working with bar 

1) getting a pandas convertor

https://github.com/pydata/pandas/blob/master/pandas/core/algorithms.py#L145

factor it out of pandas plot code, and make it it's own function/pr

drops into


1-5 pass in the dataframe or series into functions (data kwarg)

if you regsiter a hook into matplotlib

plt.plot(df['cat'], df['v'])
should just work by regestring with the unit frame

https://github.com/pydata/pandas/blob/master/pandas/tseries/converter.py
pandas/core/categorical.py

pandas units to convert to floating point positional
write ticker, formatter, locator


conversion: artist.py, axis.py
shouldn't touch the code that calls convertors, just get convertor working

six = compatibility library for python2 and python3

open as PR on matplotlib
dump into catagorical_units namespace on matplotlib ...


blog post with plan for the week,
once pull request plan for that


2) regestering a unit handler for "strings"

* ax.plot(['a','b','c'],[1,2,3])
* ax.plot(['a', 'b',c'],['good','bad','indifferent'])
* ax.bar(['a','b',c'], [)
* ax.plot(catagorical_series, [1,2,3])


build: export MPLLOCALFREETYPE=1 (& update docs)