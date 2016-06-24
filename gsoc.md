GSOC NOTES:
===========

Use the unit framework to convert the data into categorical numbers
Enhance the unit framework to be more dynamic

ToDo
===============

1) Clean up import so registered automatically and in matplotlib namespace

2) Support for pd.series category (look at support for regular series type)

3) Clean up docs and write examples following [code guide](http://matplotlib.org/devel/coding_guide.html)

Test
=====
* ax.plot(catagorical_series, [1,2,3])

misc notes: 
==============

build: export MPLLOCALFREETYPE=1 (& update docs)

Python Framework Bug: pythonw -m "nose" test_categorical.py

labels only exist after rendering (fig.canvas.draw(), plt.draw(), plt.show())