# _*This stuff is still under construction*_

The following documents how to build the mscomplex-tri software modules for windows. 

### Fetch the code

The code is hosted [[here|https://github.com/nithins/mscomplex-tri]].  The following are the sequence of instructions for properly cloning the project in using the [[Git-bash|https://git-scm.com/download/win]] tool. 

```bash
$ git clone https://github.com/nithins/mscomplex-tri.git
```

### Obtain and build dependencies

Follow [[Code-Yarns'|https://codeyarns.com/2014/06/06/how-to-build-boost-using-visual-studio/]] guide to build boost on visual studio. However, the last command in this guide will cause boost to be installed in *C:\Boost*. Usually prefer to omit the *install* statement so that the built libs are available within the ```stage\libs``` directory (relative to the extracted source tree). 

For reference the last command will now read as 

```bash
> b2 toolset=msvc-14.0 --build-type=complete --abbreviate-paths architecture=x86 address-model=64 -j4
```
 

Download and install [[cmake|http://www.cmake.org/]] for windows. Download and extract [[Eigen3|http://eigen.tuxfamily.org/]]. 


### Build the code

The main tool needs [[Boost 1.65|http://www.boost.org/doc/libs/1_65_0/]] , [[cmake|http://www.cmake.org/]] and [[Eigen3|http://eigen.tuxfamily.org/]] . 
To build the code carry out the following in a bash shell

```bash
$ mkdir build install
$ cd build
$ cmake ../mscomplex-tri/ -DMSCOMPLEX_INSTALL_DIR=./install
$ make install
```
If all goes well, you should find a binary named **mscomplex-tri-cl-tool** in the install directory. 

# Building the Python Module
 
The python module only requires the dev libraries of [[Python|http://www.python.org]] to be installed. 

The module needs to be enabled in the build directory using cmake and the rebuilt (and installed).
```bash
$ cmake -DBUILD_PYMSTRI=1 ../mscomplex-tri
$ make install
```
If all goes well, you should find a binary named **pymstri** in the install directory. 

The source code also contains example scripts that may be optionally installed. Again enable it in the build directory and install as follows. 

```bash
$ cmake -DINSTALL_PYMSTRI_SCRIPTS=1 ../mscomplex-tri
$ make install
```