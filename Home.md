# The pycurves python module 

This is a Jupyter Notebook to present pycurves and its functionnalities. pycurves is a python librairies aiming at simplifying curves data processing and exporting directly high quality pgfplot (latex) graphs.



```python
import sys
sys.path.append("Z:\Softs\Python\Global\\")
print(sys.path)
```

    ['Z:\\Softs\\Python\\Global\\Jupyter Notebook', 'C:\\Anaconda3\\envs\\candy_env\\python38.zip', 'C:\\Anaconda3\\envs\\candy_env\\DLLs', 'C:\\Anaconda3\\envs\\candy_env\\lib', 'C:\\Anaconda3\\envs\\candy_env', '', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages\\locket-0.2.1-py3.8.egg', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages\\win32', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages\\win32\\lib', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages\\Pythonwin', 'C:\\Anaconda3\\envs\\candy_env\\lib\\site-packages\\IPython\\extensions', 'D:\\tfourest\\.ipython', 'Z:\\Softs\\Python\\Global\\']
    

## First steps with pycurves


*pycurves* is a python module that aim at make processing curves (typically quantities in function of time) more easy and straitforward. 
It also aim at automating high quality output for publications and technical reports by enabling direct python and latex (pgfplot) outputs.

There is several ways to generate curves, this documentation section of the documentation will cover the basic ways of generating a curve and of ploting a curve or several curves.


## First exemple of use

The following code shows how to generate a curve (Courbe object) using a two columns text file and to plot it to visualise it.


```python
import pycurves as pyc


# Load the file as Courbe instance
c = pyc.Courbe('.//data//C00_V3_03_Force.asc')
# plot the curve so it can be visualised
c.plot()
```

![output_3_0](https://user-images.githubusercontent.com/68946959/214613579-049aec0b-8da5-4198-9fe7-201792442919.png)

    
    


Basic mathematical operations (such as mutiplications, division, adition, substrations, power, ...) can directilly be done on curves. It works between curves that have the same x attribute. 
The method *plotXcourbes()* provide an easy way to visualise several curves at the same time. 
When ploating several curves at the same time it clearer to give them some labels


```python
c1 = 2*c

# plot the curves so it can be visualised
c.label = 'original curve'
c1.label = '2*original curve'
pyc.plotXcourbes([c,c1])
```


    
![output_5_0](https://user-images.githubusercontent.com/68946959/214613848-c4811919-e5a8-43c3-9244-aba7eff392ee.png)
    


Once the processing is done it is generally useful to same the modified curves. The curves can be saved as text file or as numpy file.


```python
# saving it to a two columns text file
c1.save_txt('.//data//my_text_file.asc')
# saving it to a two columns numpy file
c1.save('.//data//my_numpy_file.npy')
```

The curves saved that way can be restaured at any time using the following commands :


```python
# loading from a two columns text file
c1.load_txt('.//data//my_text_file.asc')
# loading from a two columns numpy file
c.load('.//data//my_numpy_file.npy') 



```

### Some alternatives to generate curves

Alternativelly, curves can be created in different ways. First, numpy files can be used instead of text files.



```python
c1 = pyc.Courbe('.//data//my_numpy_file.npy') 
```

Also sometime, one may want to make computations using analytical curves. In this case the following procedures can be used :


```python
start = 0
dx = 1
nb_steps = 100
c1 = pyc.create_courbe(start,dx,nb_steps,lambda x : 3*x**2+2*x+1)
c1.plot()
```

 

![output_13_1](https://user-images.githubusercontent.com/68946959/214613946-8c4e168f-ca1e-4212-ba2c-9ab7ab6bf05f.png)

    
    


More advanced ways of generating curves will be shown in the section concerning the *pycurves.essai.py* module. 


## Customizing pyplot graphs


In the previous section, basic ways of opening graphics an ploting a single curve or two curves have been shown. 
In this section, we will see how to customise graphical outputs

*pycurves* is a python module that aim at make processing curves (typically quantities in function of time) more easy and straitforward. 
It also aim at automating high quality output for publications and technical reports by enabling direct python and latex (pgfplot) outputs.

## Customizing a single curve graphical output 
The following code shows how to generate a curve (Courbe object) using a two columns text file and to plot it to visualise it.




```python
import pycurves as pyc
import numpy as np

# generate an analytical curve
start = 0
dx = 1
nb_steps = 100
c1 = pyc.create_courbe(start,dx,nb_steps,lambda x : 2*np.pi*np.cos(x/4))	

# adding some options 	
c1.label = 'my cosinus curve'
c1.xlabel = 'Time (s)'
c1.ylabel = 'Some sinusoidal quantity'	
c1.title = 'My very important graph'
c1.plot('or') # here it a matplotlib.pyplot key
```


   
    
![output_16_0](https://user-images.githubusercontent.com/68946959/214613994-6da9918e-b076-4e47-b26d-35705568ed76.png)



### Customizing a multiple curves graphical output 

When processing curves, whether they are experimental, numerical or analytical, one always has to compare curves. 
The *plotXcourbes* function provide a simple way to do it. Its main goal is to facillitate visualisation while processing, 
but it can still be used to save pyplot graphs. The following exemple shows how to customise it. 


```python
import pycurves as pyc
  
import numpy as np
 
# generate a second analytical curve
c2 = pyc.create_courbe(start,dx,nb_steps,lambda x : 3*np.pi*np.cos(x/4+2))	

# adding some options 	
c2.label = 'my second cosinus curve'
 
list_of_pyplot_keys = ['g--','r-.']
list_of_curves_2_plot = [c1,c2] 
xlabel = 'x'
ylabel = 'y'
bounds = {'xmin' : 10, 'xmax' : 75 } #defines the bounds of the graph

pyc.plotXcourbes(list_of_curves_2_plot,list_of_pyplot_keys,bounds,xlabel,ylabel)
```


    
![output_18_0](https://user-images.githubusercontent.com/68946959/214614059-bc1bf6a1-7bf2-4943-b17d-2909748c195e.png)



There is also another function to quickly plot curves with very different amplitude on a single graphe. It is the function **plotXcourbesN**.

This fonction work in the same way that **plotXcourbes** but normalize the curve at +1 or -1. 
This is particularlly usefull when trying to look at the same time at all quantities measured in a test or in a simulation, e.g., stress, strain , device displacement, ...


```python
pyc.plotXcourbesN(list_of_curves_2_plot,list_of_pyplot_keys,bounds,xlabel,ylabel)
```

    
![output_20_0](https://user-images.githubusercontent.com/68946959/214614113-72170e83-91a4-4a6a-8de1-eff1b8663297.png)



## Generating latex graphics

In the previous section, we saw ways to customize pyplot outputs. Another option is to generate latex (pgfplot) graphs from pycurves.Courbe instance. 
So it will provide a direct pipeline from python to latex. This is especially interesting to generate high quality graphs for publications or technical reports. 

### First latex graph 

The following code shows how to generate a curve (Courbe object) using a two columns text file and to plot it to write it on the disk. 
Here the **Tom_standart_BW_curves** predefined style is used. 



```python
from pycurves.latex_tools.pgf_styles import Tom_standart_BW_curves
from pycurves.latex_tools import writeXcourbesPGF
import numpy as np

# generate an analytical curve
start = 0
dx = 1
nb_steps = 100
c1 = pyc.create_courbe(start,dx,nb_steps,lambda x : 2*np.pi*np.cos(x/4))	

# adding some options 	
c1.label = 'my cosinus curve'

list2plot = [c1]
writeXcourbesPGF(list2plot,directory='./data/' ,name= 'my_first_pgf_curve',\
style=Tom_standart_BW_curves, bound=None,ylabel=r"my y label",xlabel=r"my x label",compil=True ) 
```


```python
from IPython.display import IFrame
plot_fn = './data/my_first_pgf_curve_.pdf'
IFrame(plot_fn, width=600, height=400)
```

</div><div class="jp-Cell jp-CodeCell jp-Notebook-cell   ">
<div class="jp-Cell-inputWrapper">
<div class="jp-InputArea jp-Cell-inputArea">
<div class="jp-InputPrompt jp-InputArea-prompt">In&nbsp;[25]:</div>
<div class="jp-CodeMirrorEditor jp-Editor jp-InputArea-editor" data-type="inline">
     <div class="CodeMirror cm-s-jupyter">
<div class=" highlight hl-ipython3"><pre><span></span><span class="kn">from</span> <span class="nn">IPython.display</span> <span class="kn">import</span> <span class="n">IFrame</span>
<span class="n">plot_fn</span> <span class="o">=</span> <span class="s1">&#39;https://github.com/tfourest/pycurves/files/10501213/my_first_pgf_curve_.pdf&#39;</span>
<span class="n">IFrame</span><span class="p">(</span><span class="n">plot_fn</span><span class="p">,</span> <span class="n">width</span><span class="o">=</span><span class="mi">600</span><span class="p">,</span> <span class="n">height</span><span class="o">=</span><span class="mi">400</span><span class="p">)</span>
</pre></div>

     </div>
</div>
</div>
</div>



[my_first_pgf_curve_.pdf](https://github.com/tfourest/pycurves/files/10501213/my_first_pgf_curve_.pdf)


<iframe
    width="600"
    height="400"
    src="https://github.com/tfourest/pycurves/files/10501213/my_first_pgf_curve_.pdf"
    frameborder="0"
    allowfullscreen
></iframe>




 <!-- <iframe src="./data/my_first_pgf_curve_.pdf" width="100%" height="100px"> -->

<object data="./data/my_first_pgf_curve_.pdf" 
                width="800" 
                height="500"> 
        </object>


<p>Click to open the PDF file "./data/my_first_pgf_curve_.pdf" <a href="./data/my_first_pgf_curve_.pdf">example</a>.</p>


### Customizing a multiple curves latex graph 

The pgfplot outputs are designed to be versatile, so it can be heavily customised. In this section rather than using a predifined style, we will define a new one.


```python
from pycurves.latex_tools.pgf_styles import pgf_style

my_style = pgf_style()
```

We will consider an exemple in which we have four curves. So a new style should be defined as follow. The **plotcyclelist** argument must be defined. It give the order of the curve style to use.


```python
my_style.plotcyclelist = """\pgfplotscreateplotcyclelist{mycolorlist}{%
blue,every mark/.append style={fill=.!75!white},mark=*\\\\%
blue!60,every mark/.append style={fill=.!75!white},mark=square*\\\\%
blue!20!black,every mark/.append style={fill=.!75!white},mark=triangle*\\\\%
blue!40,every mark/.append style={fill=.!75!white},mark=star\\\\%
}
"""

```

Some plot option are more easily given in the **\addplot** pgfplot command. If no such option are to be passed it should be an empty string.



```python
my_style.addplot = ''
```

Then the pgfplot options used in axis may be defined in an **axis** argument as in the following:



```python
my_style.axis = """grid = none,
x axis line style={-|},
 axis line style={-|},
legend columns=2, 
width=0.40*2.2\\textwidth,
height=0.2472*2.2\\textwidth,
legend style={at={(0.97,0.03)},anchor= south east,draw=none},
legend cell align={left},
cycle list name=mycolorlist,
compat=1.3,
scaled x ticks={base 10:0},
scaled y ticks={base 10:0},
"""   
```

Finally, the **writeXcourbesPGF** function can be called with the new style


```python
list2plot = [c1,c2]
writeXcourbesPGF(list2plot,directory='./data/' ,name= 'my_second_pgf_curve',\
style=my_style, bound=None,ylabel=r"my y label",xlabel=r"my x label",compil=True ) 

```


```python

plot_fn = './data/my_second_pgf_curve_.pdf'
IFrame(plot_fn, width=600, height=400)

```





<iframe
    width="600"
    height="400"
    src="./data/my_second_pgf_curve_.pdf"
    frameborder="0"
    allowfullscreen
></iframe>




### Some usefull options 

If one wants to only plot the marks with no line for all curves the following command can be used. 


```python
my_style.addplot = 'only marks,'
my_style.repeat = False
writeXcourbesPGF(list2plot,directory='./data/' ,name= 'my_third_pgf_curve',\
style=my_style, bound=None,ylabel=r"my y label",xlabel=r"my x label",compil=True ) 

```


```python
plot_fn = './data/my_third_pgf_curve_.pdf'
IFrame(plot_fn, width=600, height=400)
```





<iframe
    width="600"
    height="400"
    src="./data/my_third_pgf_curve_.pdf"
    frameborder="0"
    allowfullscreen
></iframe>




**_NOTE:_** By default there is a repeat option (automatic_repeat attribute is True) for marks in the **\addplot** options to make the plot readable. However, if only marks should be plotted this option should generally be dissabled.

**_NOTE:_** If one does not want only marks for all curves it is possible to pass a list in the **addplot** attribute.

When the pgfplot **mark repeat** command is used it is generally more good looking and readable if the marks are not aligned. This can be customise as follow:



```python
my_style.addplot = ['mark phase = 2 ,','mark phase = 4 ,','mark phase = 6 ,','mark phase = 8 ,']
my_style.automatic_repeat = True
writeXcourbesPGF(list2plot,directory='./data/' ,name= 'my_fourth_pgf_curve',\
style=my_style, bound=None,ylabel=r"my y label",xlabel=r"my x label",compil=True ) 

```


```python
plot_fn = './data/my_fourth_pgf_curve_.pdf'
IFrame(plot_fn, width=600, height=400)
```





<iframe
    width="600"
    height="400"
    src="./data/my_fourth_pgf_curve_.pdf"
    frameborder="0"
    allowfullscreen
></iframe>




**_NOTE:_** If one want to customise the repeat frequency, the **automatic_repeat** should be put to False and the pgfplot **mark repeat** command shoud be use in the **addplot** attribute.

### More advanced pgfplot graphs 

There is some possibility of doing graphs with several Y axes. If you want to use it you can ask me, I will document it. The following is an exemple of such plot.





```python
TBD
```

## Dealing with test results

Generally when processing test results one deal with several curves. The pycurves.essai module provide a class to simplify some operation.

### Creating an Essai instance

This module rely mainly on the use of the **pycurves.essai.Essai** object, which is bassically a dictionary with added methods. This dictionnary is designed to contain mainly **pycurves.Courbe** instances, but it can also contain anything. 

It can be generated by opening each curve seperately, however it can also be generated by opening directly a text file such as the one bellow that was generated by a Dewetron aquisition system.


Data info
File name: My_file.dxd
Start time: 09/09/2022 17:20:04.596
Number of channels: 6
Sample rate: 20000
Store type: toujours rapide


Data1

Time (s)	Force (N)	Dep_Verin (mm)	Dep (mm)	J_Utile (um/m)	J_Talon (um/m)	Trig_Cam (V)
8.14245000	1.71893167495728	-72.1370697021484	0.00349203101359308	3.51184821128845	-1.2092273235321	4.96459245681763
8.14250000	4.31050729751587	-71.9180068969727	0.00349203101359308	3.51184821128845	-0.711127579212189	4.96459245681763
8.14255000	3.01471948623657	-71.9423446655273	0.00316765625029802	3.51184821128845	-1.2092273235321	4.96361923217773
8.14260000	2.36682558059692	-71.9261169433594	0.00316765625029802	3.51184821128845	-1.70732700824738	4.96361923217773
8.14265000	3.6626136302948	-71.9261169433594	0.00316765625029802	4.13443422317505	-1.4582771062851	4.96491670608521
8.14270000	1.07103765010834	-72.1614074707031	0.00332984351553023	3.51184821128845	-1.2092273235321	4.96426820755005
8.14275000	1.71893167495728	-72.1532974243164	0.00300546875223517	4.13443422317505	-1.2092273235321	4.96491670608521
8.14280000	3.6626136302948	-72.1695175170898	0.00332984351553023	4.13443422317505	-0.960177421569824	4.96329498291016
8.14285000	1.07103765010834	-72.1532974243164	0.00316765625029802	3.51184821128845	-1.2092273235321	4.96491670608521
8.14290000	2.36682558059692	-71.9423446655273	0.00365421851165593	3.51184821128845	-1.2092273235321	4.96329498291016
8.14295000	3.01471948623657	-71.9261169433594	0.00316765625029802	4.13443422317505	-1.2092273235321	4.96491670608521
8.14300000	1.07103765010834	-71.9342346191406	0.00381640600971878	3.51184821128845	-1.4582771062851	4.96459245681763
8.14305000	2.36682558059692	-71.9504623413086	0.00365421851165593	4.13443422317505	-1.2092273235321	4.96426820755005
8.14310000	3.6626136302948	-72.1451797485352	0.00332984351553023	4.13443422317505	-1.4582771062851	4.96297073364258
8.14315000	3.6626136302948	-72.1451797485352	0.00316765625029802	4.13443422317505	-1.4582771062851	4.96394395828247
8.14320000	1.71893167495728	-72.1532974243164	0.00316765625029802	4.13443422317505	-1.4582771062851	4.96394395828247
8.14325000	1.71893167495728	-72.1289520263672	0.00381640600971878	3.51184821128845	-0.960177421569824	4.96426820755005
	....

```python
E01 = pyc.essai.Essai('.//data//E01.txt',formatf = 'mine',skiprows =10,delimiter = '\t')


#keeping only three quantities 
del E01['Dep_Verin (mm)']
del E01['J_Talon (um/m)']
del E01["Trig_Cam (V)"]

E01.plot()

```
 
![output_46_1](https://user-images.githubusercontent.com/68946959/214614467-9e2d42f6-faaa-4f29-9432-8fb67545e0a3.png)


    


### Using the Essai instance

The Essai object enables to cut all curves at the same time on the same criterion and to resample all curves at the same time.



```python
key = 'Force (N)'
method = {'inf' : 'x', 'x1':8.5,'sup':'x','x2':12.3}

#cutting all the curves 
E01.cut(key,method)
 
# resampling all curves	
print(E01[key].size)  
E01.resample(100)

print(E01[key].size)  # returns 1820		
list2plot = [E01['Force (N)'],E01['J_Utile (um/m)'],E01['Dep (mm)']]
pyc.plotXcourbesN(list2plot)

```

    76000
    760
    

![output_48_1](https://user-images.githubusercontent.com/68946959/214614522-70547499-26ef-4c46-bff3-38c7fe3b55a8.png)

    


Another interesting feature is that you can save other data than **pycurves.courbe.Courbe**  in the Essai instance. There is an iterator that is define to iterate only on the curves. In this exemple, it returns all curves label and ignored the 'section_[mm^2]' key since it is not a *pycurves.courbe.Courbe**.




```python
E01['section_[mm^2]'] = 10
for courbe in E01.courbes():
    print(E01[courbe].label)

```

    Force (N)
    Dep (mm)
    J_Utile (um/m)
    

### When there is more than one test

When there is more than one tests, the object pycurves.campagne.Campagne can be used. It is also a dictionnary added methods. 
For instance the following exemple shows how to open two test, automatically generate labels and plotting the two load signals recorded during the tests.


```python
C = pyc.Campagne()

liste_essais = ['E01','E02']
dir_in = './/data//'

for essai in liste_essais :
    C[essai] = pyc.Essai(dir_in+essai+'.txt',formatf = 'mine',skiprows =10,delimiter = '\t')
   
C.generate_labels()
pyc.plotXcourbes([C['E01']['Force (N)'],C['E02']['Force (N)']])

```


    
![output_52_0](https://user-images.githubusercontent.com/68946959/214614573-d1f11d2c-7e57-4036-aed2-51dd2b588262.png)



## Using Frequency filters

In this section we will look at how to use frequency filters on pycurves.Courbe instance.

### How to visualise a fft

First, the next code shows how to compute the Fast Fourrier Transfer (FFT) of a curve and to plot it for viualisation.



```python
import pycurves as pyc
from pycurves.frequency_tools import fft_courbe

c = pyc.Courbe('.//data/C00_V3_03_Force.asc')

magnitude, phase = fft_courbe.fft(c)
magnitude.label = 'magnitude'
phase.label = 'phase'

magnitude.plot()

phase.plot()
```

    
![output_54_0](https://user-images.githubusercontent.com/68946959/214614638-d185e280-3668-469d-b01c-53ecf5179c1b.png)

![output_54_1](https://user-images.githubusercontent.com/68946959/214614658-7a9861ef-e2d5-4ca5-b3c8-328b0f31c5e5.png)


    


If one want to increase the frequency resolution of the FFT, one can use zero padding, i.e., adding lots of zeros to the curve.	
The following exemple shows how. Here it does not make a large difference but it sometime does.


```python
from pycurves.frequency_tools.useful_tools import zeros_padding
c_zp = zeros_padding(c,1000000)
magnitude_zp, phase_zp = fft_courbe.fft(c_zp)
magnitude_zp.label = 'magnitude_zp'
pyc.plotXcourbes([magnitude,magnitude_zp],['b','g--'])

```


    
![output_56_0](https://user-images.githubusercontent.com/68946959/214614713-aff8315c-3ded-4c48-a601-fc9871710802.png)


    


### Applying a filter

The following exemple shows how to apply a frequency filter to a curve.



```python
from pycurves.frequency_tools.filters import LP_butterworth,LPZ_butterworth

c.cut({'inf':'x','x1':0.001})
c.label = 'raw'

c_filt = LP_butterworth(c,freq_cut=5000,order=2)
c_filt.label = 'filtered forth'

c_filt2 = LPZ_butterworth(c,freq_cut=5000,order=2)
c_filt2.label = 'filtered curve back & forth'
pyc.plotXcourbes([c,c_filt,c_filt2],['b--','g-.','r:'])

```

    
![output_58_0](https://user-images.githubusercontent.com/68946959/214614761-fbe84e5b-51bc-4d1f-b2fd-0c641b5b287c.png)



## Smoothing curves and differentiation


In this section we will look at how to smooth curves and differentiate curves using convolutions or splines. 

### Using convolutions

First, we will generate a reference data and its exact derivative as follow.


```python
import pycurves as pyc

#creating a reference curve
start = 0
dx = 0.1
nb_steps = 500
ref = pyc.create_courbe(start,dx,nb_steps,lambda x : 0.1*x**2+2*x+1)
ref.label = 'ref'

diff_ref = pyc.create_courbe(start,dx,nb_steps,lambda x : 0.2*x+2)
diff_ref.label = 'ref'Then we add some noise to the reference signal	

```

Then we add some noise to the reference signal	



```python
# adding some noize
import numpy as np
import copy
np.random.rand(ref.size)
signal = copy.deepcopy(ref)
signal.y +=   (np.random.rand(ref.y.size)-0.5)*25
signal.label = 'signal'

```

Here three types of smoothing are demonstrated. First a smoothing based on holoborodko approch, it is somewhat similar to Savitzky-Golay filters. 
Then a mobile mean and a gaussian filters are applied. All are compared in the figure. 
It should be notted that all these functions calls pyc.convolve_curve which itself call pycurves.extend_curve with the extend_method = 'point_mirror' by default. 
This enable the conservation of the sides of the curves.


```python
#smoothing
signal_H_10 = pyc.smoothing_holoborodko(signal,21)
signal_H_10.label = 'signal_H_10'

signal_MM_10 = pyc.mobile_mean(signal,21) 
signal_MM_10.label = 'signal_MM_10'

signal_G_10 = pyc.gaussian_smoothing(signal,10,nb_sigma = 3)
signal_G_10.label = 'signal_G_10'

pyc.plotXcourbes([ref,signal,signal_H_10,signal_MM_10,signal_G_10],['b','g-','b-.','r:','c--'])

```

![output_64_0](https://user-images.githubusercontent.com/68946959/214614860-ecd5fea6-82d2-4277-90b3-6b5224e8ab9c.png)

    

    


Then we will take a look at two methods for the differentiation of the curve, a method based on numpy gradient and a method that uses more points. 
Obviously the one that use the numpy gradient amplify largely the noise, the other one gives a reasonable estimation of the derivative in this case since the noise is quite high.



```python
diff_gradient = pyc.grad(signal)
diff_gradient.label = 'diff_gradient'

diff_holoborodko = pyc.differentiate_holoborodko(signal,201)
diff_holoborodko.label = 'diff_holoborodko'

pyc.plotXcourbes([diff_ref,diff_gradient,diff_holoborodko],['b','g-','k-.'])
```


    
![output_66_0](https://user-images.githubusercontent.com/68946959/214614888-b4e527c5-2666-4c33-8f03-a069d7805ef2.png)
    
### Fitting splines

There is also a wrapper to fit spline onto curves. The following exemple shows how to do it for several values of the smoothing factor **N**. 
The higher the value of N the higher the smoothing.


```python
import pycurves.curves_regression as cr
signal_spline_10 = cr.spline_fitting(signal,N=10)
signal_spline_10.label = 'signal_spline_10'


signal_spline_20 = cr.spline_fitting(signal,N=20)
signal_spline_20.label = 'signal_spline_20'

signal_spline_50 = cr.spline_fitting(signal,N=50)
signal_spline_50.label = 'signal_spline_50'

pyc.plotXcourbes([ref,signal,signal_spline_10,signal_spline_20 ,signal_spline_50],['b','g-','k-.','r:','c--'])

```

![output_68_0](https://user-images.githubusercontent.com/68946959/214614931-cbf4e2bb-ee15-44f8-a60e-995fe6a93d00.png)

    


It is also possible to directly differentiate using splines, however in this case the smoothing factor is particularly difficult to chose. 
For now it is probably best to differentiate a curve smoothed by fitting a spline using a convolution based method.


```python
diff_spline = cr.spline_derivative(signal,SF=1e5)
diff_spline.label = 'diff_spline_SF_1e5'

pyc.plotXcourbes([diff_ref,diff_spline],['b','g-'])

```

    
![output_70_0](https://user-images.githubusercontent.com/68946959/214614973-1c22d400-8df2-4c67-9e6b-8fff31e52ebf.png)



## Some other functions

In this section we will look at some other useful fuctions contained in the pycurves package.

### Generating a time for camera data

In the following exemple we imagine that we want to compare something that has been measured by a camera, the average strain on an area for instance with other quantites that have been measured using an acquisition system such as the load.
To compare them, we will need the time at which all images have been taken. The following exemple shows how to generate such time.  


```python
import pycurves as pyc

from pycurves.synchronisation_camera import temps_Camera
import numpy as np

#we need some camera informations
cam = {}
cam['freq'] = 50
cam['im_ini'] = 1
cam['nb_images'] = 10
cam['skip'] = 20
cam['start'] = 0
cam['t_trig'] = 16.82 

A = pyc.Courbe()
A.x = temps_Camera(cam)
A.y = np.zeros_like(A.x)
A.plot('o')
```
    
![output_72_1](https://user-images.githubusercontent.com/68946959/214615042-273f387f-de08-497e-8586-bb7cca7fab72.png)



### What to do when the x of the curves are not the same

Sometime one would like to perform operation on quantities that have not been measured at the same times or at the same frequency. Typically DIC results and load measurement.







```python
import pycurves as pyc
import numpy as np
A = pyc.Courbe()
A.x = np.linspace(0,1,1000)
A.y = A.x**2
A.label = 'A'

B = pyc.Courbe()
B.x = np.linspace(0,1,100)
B.y = B.x**3 
B.label = 'B'

pyc.plotXcourbes([A,B])
```


    

    
![output_74_0](https://user-images.githubusercontent.com/68946959/214615096-fc635dc3-a0f1-4b5e-9e9f-880f1fd457d9.png)



```python
C = A + B

```


    ---------------------------------------------------------------------------

    Exception                                 Traceback (most recent call last)

    <ipython-input-5-49c8b7dac430> in <module>
    ----> 1 C = A + B
    

    Z:\Softs\Python\Global\pycurves\courbe.py in __add__(self, A)
        772                 return C_temp
        773             else:
    --> 774                 raise Exception("Sorry, no numbers below zero")
        775 
        776                 # C_temp = Courbe()
    

    Exception: Sorry, no numbers below zero


The previous exemple returns an error because mathematical operation work only between curves that have the same '.x'.
Luckily, there is a method that enable to interpolate a curve on the '.x' of another. 


```python
B = B.project(A)

C = A+B
C.plot()
```

    No handles with labels found to put in legend.
    

   
![output_77_1](https://user-images.githubusercontent.com/68946959/214615143-ede8ad39-7eab-490e-a735-516c3c0c32e0.png)
 


### Detecting peaks

Here is an exemple of how to detect peaks in a signal. First we build a signal with some peaks in it:



```python
import pycurves as pyc
import numpy as np

start = 0
dx = 0.01
nb_steps = 10000
signal = pyc.create_courbe(start,dx,nb_steps,lambda x : +0.2*x+1+np.cos(x))
signal.label = 'signal'

```

Then we detect the peaks :



```python
from scipy.signal import find_peaks
import copy
peaks = copy.deepcopy(signal)
approximate_number_of_peaks = 20
distance =  signal.x.size / approximate_number_of_peaks
A , _ = find_peaks(signal.y, prominence=(1,None ),distance = distance)  
peaks.y = signal.y[A]
peaks.x = signal.x[A]
peaks.label = 'peaks'

pyc.plotXcourbes([signal,peaks],['b','or'])

```

![output_81_0](https://user-images.githubusercontent.com/68946959/214615198-af2fe8fe-c873-4a38-9bbc-e303142763e1.png)

    


### Extending curves
   
Here is an exemple of how to extend a curve, that can be usefull in certain situations, for instance before differentiation, or smoothing.


```python
import pycurves as pyc
import numpy as np

start = 0
dx = 0.01
nb_steps = 10000
signal = pyc.create_courbe(start,dx,nb_steps,lambda x : +0.2*x+10*np.cos(x/10))
signal.label = 'signal'

nb_points = 2000
s_flat = pyc.extend_curve(signal,nb_points,method = 'flat'  )
s_flat.label = 's_flat'

s_gradient = pyc.extend_curve(signal,nb_points,method = 'gradient'  )
s_gradient.label = 's_gradient'

s_line_mirror = pyc.extend_curve(signal,nb_points,method = 'line_mirror'  )
s_line_mirror.label = 's_line_mirror'

s_point_mirror = pyc.extend_curve(signal,nb_points,method = 'point_mirror'  )
s_point_mirror.label = 's_point_mirror'

pyc.plotXcourbes([signal,s_flat,s_gradient,s_line_mirror,s_point_mirror],['b','g-','k-.','r:','c--'])

```


    
![output_83_0](https://user-images.githubusercontent.com/68946959/214615248-b3fbb6f2-0da9-4fea-b533-fe20bd7e967c.png)



### Detect non-linear threshold
   
Here is an exemple of how to detect the non-linear threshold of a curve using the method described in :

> M. Castres, J. Berthe, E. Deletombe, M. Brieu.
    Experimental evaluation of the elastic limit of carbon-fibre reinforced epoxy 
    composites under a large range of strain rate and temperature conditions
    Strain. 2017; 53:e12248.   
 
First, we generate some synthetic data:


```python
import copy
import pycurves as pyc

def my_funtion(x):
    new_x = copy.deepcopy(x)
    new_x[x<100] = 2*x[x<100]
    new_x[x>= 100] =2*x[x>=100] - 0.01*(x[x>=100]-100)**2
    return new_x

c2 = pyc.create_courbe(0,1,200,lambda x : 2*x)
c2.label = '2x'
c1 = pyc.create_courbe(0,1,200,lambda x : my_funtion(x) )
c1.label = 'function'
Then we detect the threshold and plot it:

```

Then we detect the threshold and plot it:


```python
# we search a 2% deviation and exclude the 70 first points of the curve.
limite = pyc.compute_non_linearity_threshold(c1,2,70) 

lim = pyc.Courbe()
lim.x = limite[0]
lim.y = limite[1]

pyc.plotXcourbes([c1,c2,lim],['b','g','ro'])

```

![output_87_0](https://user-images.githubusercontent.com/68946959/214615279-51122865-40bf-41a9-9d78-d7e5dcca64ec.png)

    


### Synchronising curves

Sometime for physical reason a curves has some delay with respect to another one. Here is an exemple of automatic computation of the delay between two curves. 
It would only work if the curves have similar shapes.

First, we generate some synthetic data:



```python
import pycurves as pyc
import numpy as np
import copy

start = 0
dx = 0.01
nb_steps = 10000
signal = pyc.create_courbe(start,dx,nb_steps,lambda x : +0.2*x+10*np.cos(x/10))
signal.label = 'signal'

delayed_s = 0.95*signal
delayed_s.offset_x(12.25)
delayed_s.label = 'delayed_s'

pyc.plotXcourbes([signal,delayed_s])
```



    
![output_89_0](https://user-images.githubusercontent.com/68946959/214615324-cd2a0b6c-3883-41e7-8b43-314fa445c6e7.png)



Then we can compute the delay:



```python
delay = pyc.synchronize(signal,delayed_s,over_sampling=100)
print(delay)
```

    12.250087120087116
    
