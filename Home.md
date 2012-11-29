This code is developed to compute the Morse-Smale complex of 2D triangle meshes based on [[this|http://vgl.serc.iisc.ernet.in/pub/paper.php?pid=024]] paper. Please contact the author and cite if you are using this code for research purposes. This code may be used freely for research and non-commercial purposes only.

##Obtaining the Code

The code is hosted [[here|https://github.com/nithins/mscomplex-tri]]. The project also depends on a sub-project called [[utls|https://github.com/nithins/utls]]. Obtaining the code via git is recommended as the project often depends on a specific version of utls which may/may not be up-to date. The following are the sequence of instructions for properly cloning the project in bash

```bash
$ git clone https://github.com/nithins/mscomplex-tri.git
$ cd mscomplex-tri
```

You'll have to edit the file **.gitmodules** so that the line ``` url = git@github.com:nithins/utls.git``` reads ``` url = https://github.com/nithins/utls.git``` and then run 

```bash
$ git submodule update --init
```

Another way is to take the code from the zip file button, do the same for the utls project by following the link from the sources page of the mscomplex-tri project (that way you should get to the right version of the utls project), and unzip the utls project into the mscomplex-tri projects folder. 

**Note 1** The **.gitmodules** file edit is required since the original url that present refers to an ssh authenticated copy so that developers can check back via this copy, so long as they have authorized keys. The modified link points to a read-only copy. 

**Note 2** The second approach to obtain the code has not been attempted. Its only a possibility and is there in case you cannot use git for some reason. So, I'm not sure if the right version of utls will be checked out. 

## Building the code 

The code was developed in linux (ubuntu 12.04). It was compiled with gcc 4.6.3. 

### Building the main tool 

The main tool needs [[Boost 1.48|http://www.boost.org/doc/libs/1_48_0/]] , [[cmake|http://www.cmake.org/]] and [[Eigen3|http://eigen.tuxfamily.org/]] . 
To build the code carry out the following in a bash shell

```bash
$ cd mscomplex-tri
$ mkdir build
$ cd build
$ cmake ..
$ make
```

The code now includes a viewer. In case you don't want to build it you can disable it via cmake-gui.

```bash
$ cd mscomplex-tet/build
$ cmake-gui .
```

Disable the BUILD_VIEWER option if you don't need it and then run make. 

```bash
$ make
```

### Building the viewer

For the viewer you'll need [[Qt4|http://qt-project.org/downloads]],  [[QGLviewer|http://www.libqglviewer.com]], [[PythonQt|http://pythonqt.sourceforge.net/index.html]], [[glew|http://glew.sourceforge.net/]] and [[glut|http://www.opengl.org/resources/libraries/glut/]].

As of writing this, except PythonQt, which has to be installed from source, the other libraries were available in most linux package managers.

Carry out the same steps as before with the BUILD_VIEWER option enabled with cmake. 

**Note 1** The cmake script to find QGLViewer does not seem to locate the QGLViewer library in ubuntu linux 12.04. In that case, you may have to explicitly set the the QGLVIEWER_LIBRARY variable (with full path) with cmake-gui.  

**Note 2** There is also a build option to enable VIEWER_RENDER_AWESOME where critical cells are drawn using spheres and one manifolds are drawn using cylinders. This requires OpenGL Shader support. 

##Running the code

The main executable is command line tool named **mscomplex-tri**. It accepts a 2-manifold domain (with or without boundary) expressed as a collection of triangles with a scalar function specified at the vertices. The input can be specified as a **.tri-.bin** file pair (see  [[here|Tri-Bin-Format]] for details) or a slightly amended variant of the popular **[[OFF|http://people.sc.fsu.edu/~jburkardt/data/off/off.html]]** format. In the off format, specifying per vertex functions other than x,y,z coordinates is accepted.

The tool is launched as follows

```bash
$ mscomplex-tri -t <tri-file> -b <bin-file> |-o <off-file> [-s <simplification threshold>] [-c <scalar func to use>]
```

Typically two versions of the Morse-Smale complex produced as output. The outputs are a binary and ascii file for each version. The name **.mscomplex.bin** / **.mscomplex.txt** is appended to the file name. 

The first is with **epsilon-persistent** simplification contains the suffix **full** added to it. This should be regarded as the MS complex with no simplification since only pairs that have arbitrarily small persistence are removed. This is done because the gradient algorithm may often generate more critical points than necessary to track the evolution of level sets. 

The second version is simplified upto the user specified threshold using persistence or using area weighted persistence (selected by --simp-method=AWP). The threshold is normalized and thus ranges from 0-1. 

In the case of persistence you can instead specify how many minima or maxima you want to remain by setting the **-s** value to **m**, the negative of the number of minima you want retained, or as **M**, the number of maxima you want retained. The same convention for AWP will be implemented when possible. 

This binary files contain the mscomplex and can be loaded by the mscomplex_t class in trimesh_mscomplex.cpp file. The viewer is an independent program that loads the **mscomplex.bin** files that were generated by the earlier tool. 

The ascii file ( **mscomplex.txt** ) has 5 major portions. 

The first lists the no of critical cells. 

The second lists the per critical cell info such as ,the index, the function value, the maximal vertex of a critical cell (indexed into the tri-file) the list index of the critical point it is paired with if it has been simplified (-1 otherwise). 

The third lists combinatorial connections per critical cell, separately as descending and ascending connections.

The fourth lists cellids that comprise of the ascending and descending manifolds. This is a bit internal but more details on what these cellids will be made based on requests. 

The fifth lists the sequence of cancellations. 

##Using the viewer
See [[here|The-Viewer]] for more details.
