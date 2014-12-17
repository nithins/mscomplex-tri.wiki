The instructions for building the viewer are [[here|home]].

The basic gui is pretty easy to use. Launch the **mscomplex-tri-viewer** tool. From the file menu, you open a tri file and an mscomplex file (the **mscomplex.bin** file generated from the command line tool from the given **.tri** file. See [[here|Using-the-Main-tool]]).

Shown below is a screenshot of the application. 

[[images/mscomplex-tri-viewer-screenshot.png]]


The central window is a render window. At the bottom are 3 panes. The first (leftmost) is a table where the lines are a list of Open Mscomplexes. You can enable/disable different things such as showing the critical cells, maxima etc via a  context menu that pops up on right-clicking a particular mscomplex. 

For the active Ms complex the middle pane shows the per critical cell info in the form of a table where. Again via a context menu that pops up on right clicking a row of the table you can control rendering  the ascending/descending manifolds, assigning their color etc. 

The really cool stuff is what can be done using the third pane (rightmost). This allows you to script the gui interaction process. Often you'll need to load specific data such as certain critical cells of a dataset or some descending manifolds etc. The whole loading process and critical cell selection, setting of colors, and even taking screen shots can be scripted. 

Script commands may be keyed in on the third pane or loaded via the file menu or loaded via command line.  Since all of this is mostly on a per need basis, I don't think I'm ever going to document this part and would hope that if you are using this, you would figure out how to use it yourself. So here's the script.  

The following is a basic script to load the mscomplex and enable visualization of the des manifold of maxima and asc manifold of saddles in the interior of the mscomplex.

```python
from PythonQt import *

ms_mw.load_mscomplex('wgauss.off','wgauss.off.mscomplex.bin')

sz = ms_mw.msc_conf_dim()
W,H = sz.width(),sz.height()

ncps = H

htoi = dict( [ (s,i) for i,s in enumerate(ms_mw.msc_conf_headers())])

for c in range(ncps):
  if ms_mw.msc_conf_get_data(htoi["index"],c) == 2 :
    ms_mw.msc_conf_set_data(htoi["des mfold"],c,1)
    ms_mw.msc_conf_set_data(htoi["rand des mflod color"],c,1)
  
  if ms_mw.msc_conf_get_data(htoi["index"],c) == 1:
    asc = ms_mw.get_asc_cps(c)
    if len(asc) == 2:
      ms_mw.msc_conf_set_data(htoi["asc mfold"],c,1)

```

**Note:** The ms_mw is the main object that represents the application. So if you wanna do anything you'll have to call its methods. 


The following is a script I've used for loading the MS-complex of all time-steps of the Hurricane Isabel dataset and taking snapshots after setting up some aspects.

```python
from PythonQt import *

for i in range(1,49):
  
  mf   = 'SPEEDf%02d.tri.mscomplex.bin'%i
  pngf = 'SPEEDf%02d.png'%i
  
  ms_mw.load_mscomplex('HGTdata.tri',mf)

  sz = ms_mw.msc_conf_dim()

  W,H = sz.width(),sz.height()

  htoi = dict( [ (s,i) for i,s in enumerate(ms_mw.msc_conf_headers())])
  
  colors = [
    QtGui.QColor(170,170,255),    
    QtGui.QColor(131,131,131),    
    QtGui.QColor(255,170,170),
    QtGui.QColor(170,255,170),  
  ]
  
  minids = []
      
  for h in range(0,H):    
    if ms_mw.msc_conf_get_data(htoi["index"],h) == 0 :
      minids.append(h)
      
  if ms_mw.get_asc_mfold_size(minids[0]) > ms_mw.get_asc_mfold_size(minids[1]):
    minids = list(reversed(minids))
    
  minno = 0
  
  for h in minids:
    ms_mw.msc_conf_set_data(htoi["asc mfold"],h,1)
    ms_mw.msc_conf_set_data(htoi["asc mfold color"],h,colors[minno%4])    
    minno += 1
    
  ms_mw.render_cp(minids[0])
   
  sad_cps = ms_mw.get_asc_cps(minids[0])
    
  for cp in sad_cps:
    ms_mw.msc_conf_set_data(asc_mfold_col,int(cp),1) 
    ms_mw.render_cp(cp)
    
    max_cps = ms_mw.get_asc_cps(cp)
    
    #for mcp in max_cps:
      #ms_mw.render_cp(mcp)      
      
  print i,"num minima",minno

  ms_mw.save_snapshot(pngf,4)
  ms_mw.close_mscomplex()

```

**Note 1** The critical cells in the list in the middle table are only the ones that have survived. So, in the script the indexing is to this list. In the handler code, this is translated back to the index of the actual critical cell in the list of all critical cells (as in the **mscomplex.bin/txt** file).  

**Note 2** For keeping a particular orientation, I load the files and setup a view and then kill the application by pressing esc after clicking on the render window. This causes a state save of the qgl-viewer object, which among other things, saves the OpenGL modelview matrix in a file called **.qglviewer.xml**. This is then loaded when the app comes up the next time. This is how I was able to automate the taking of screen shots in the same view via the above script. 