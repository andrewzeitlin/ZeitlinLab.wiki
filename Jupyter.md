Jupyter notebooks provide a nice 'literate programming' format for mixing code and descriptive text. 

We will not use these often: our default approach will be to write downstream LaTeX documents that take stata outputs (tables, figures) as inputs.  But they are occassionally useful for producing descriptive documents or proofs of concept at the end of the production code pipeline, particularly for cases when we expect these to be frequently reproduced and where we do not expect the output of these to be incorporated directly into any other larger piece of work.

#  Stata kernel

Installing the Stata kernel allows your code to call Stata commands natively, allows interactive sessions in both mac and PC environments, etc.

1. If using windows, register Stata for automation.  You may have done this successfully previously for use with IPyStata.  The steps listed [on this page](https://kylebarron.github.io/stata_kernel/getting_started/) (see the box re. windows users) correspond to what works for me.
2. Download and install Anaconda [from here](https://www.anaconda.com/download/). This includes Python + Jupyter and more.
3. Open the Anaconda prompt and install the Stata kernel using 
	~~~
	pip install stata_kernel
	python -m stata_kernel.install
	~~~

For Mac users, some tips from my excellent TAs on getting this to work [here](https://github.com/andrewzeitlin/ZeitlinLab/raw/master/assets/pdf/Getting%20stata_kernel%20to%20Work%20on%20MacOS.pdf)

On Windows, the magic 
~~~
%show_gui
~~~
opens the live instance of Stata, allowing users to use Jupyter just as they would the do-file editor.  (More detail on magics [here](https://kylebarron.dev/stata_kernel/using_stata_kernel/magics/)).

#  nbextensions

In addition, you may find it helpful to be able to work with Jupyter's nbextensions, which add some additional functionality to your notebooks. If so, then after following the steps above, you would follow instructions here to: 
- from the command (or Anaconda) prompt, 
	~~~
	pip install jupyter_contrib_nbextensions
	jupyter contrib nbextension install --user
	~~~

- then go get the jupyter_nbextensions_configurator server extension, which acts as a GUI for turning these extensions on and off. Directions here. Simply, at the anaconda prompt, type
	~~~
	conda install -c conda-forge jupyter_nbextensions_configurator
	~~~
- Restart Jupyter, and you should be off and running!
