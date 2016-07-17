GSOC NOTES:
===========

Use the unit framework to convert the data into categorical numbers
Enhance the unit framework to be more dynamic

Categorical ToDo
================
Close out PR:

 0) ~~remove old str tests: tests_units_string_tests (don't need anymore)~~

 1) ~~change name to StrCategoryConvertor, category.py~~

 2) ~~explicitly register all string types on 2 and 3 and throw from future import up top~~

 2) ~~remove .use('agg') from tests~~

 3) ~~make empty list in axis init~~

 4) ~~uses axis_init dict to convert single value~~

 5) update axis_unit & rerender - can't change original order
 * convert unit_data to an object
 * formatters need references (not copies) to seqs and locs

```python
ax.plot(['a','b'])
ax.plot(['a', 'b', 'c'])
ax.plot(['b', 'c', 'd'])
```
 
6) make image tests

Other
======

0) categorical colors: 
 
 * cmap/norm that does 1-1 mapping (like when plotting satellite missing value codes...)
 * categorical colormap that goes {category=color....} (dictColormap...)
1) sorted categories

2) hierarchical categories

2) mouseover report label by snapping to nearest one

3) Clean up docs and write examples following [code guide](http://matplotlib.org/devel/coding_guide.html), can use blog posts as basis, 

Other 
===============

* ~~scatter plot legend needs background - open issue~~

* Py3.5 dict - matplotlib.cbook - index_of 

  * write  asSequence wrapper over np.asarray in cbook, factor out np.asarray and replace with asSequence
  * hhttps://github.com/matplotlib/matplotlib/pull/6712

* Enum (convertor)

* Support for pd.series category (look at support for regular series type) - this is a PR to Pandas
* kwargs as cycler: https://github.com/pydata/pandas/pull/12547


misc notes: 
==============

build: export MPLLOCALFREETYPE=1 (& update docs)

Python Framework Bug: pythonw -m "nose" test_categorical.py

labels only exist after rendering (fig.canvas.draw(), plt.draw(), plt.show())