This module is probably offers the most flexibility for those hoping to use this software for data analysis and visualization. Support for python scripting and plugins are very common in large Visualization software packages like [[VTK|http://www.vtk.org/]] , [[paraview|http://www.paraview.org/]], etc. , or even domain specific tools such as [[PyMol|http://www.pymol.org/]] or [[Chimera|https://www.cgl.ucsf.edu/chimera/]]. Thus, adding Morse-Smale complex based analysis capablity to these tools becomes very easy with the python modules.

The following is a very basic python script to compute the Morse-Smale complex to do a bit of homology analysis. The code is commented, so it should be quite easy to follow.
The script and the data is available [[here|https://raw.githubusercontent.com/nithins/mscomplex-tri/master/pymstri/examples/computeMscomplexBasic.py]] and [[here|https://github.com/nithins/mscomplex-tri/raw/master/pymstri/examples/3wde.off]].

```python
#import necessary modules
import pymstri

#create the mscomplex object. Call help(msc) for info. 
msc = pymstri.mscomplex()

# compute the Morse-Smale complex.
# Scalar function is given in the 4th field of the off file.
msc.compute_off("3wde.off")

# simplify maximally using persistence
msc.simplify_pers(1.0,True,0,0)

# get the infinite persistence cps
minima  = [cp for cp in msc.cps() if msc.index(cp) == 0]
saddles = [cp for cp in msc.cps() if msc.index(cp) == 1]
maxima  = [cp for cp in msc.cps() if msc.index(cp) == 2]

# print the homology
print "# components  : ", len(minima)
print "# tunnels     : ", len(saddles)
print "# voids       : ", len(maxima)
```

Place the script and the data in the install dir (the dir containing **pymstri.so**) and execute it.

There are some more sample scripts that can be installed (See [[building the python module|Building-the-Modules#building-the-python-module]] and [[pymstri python scripts|https://github.com/nithins/mscomplex-tri/tree/master/pymstri/examples]] ).