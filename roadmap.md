Roadmap
=========

Version 1.0
--------------
Features
~~~~~~~~~~~~~~~

In this first version, we want the same features as in the R package + a standalone application + HTML reports

- [x] 15 Oct 2015 : Regression + ANOVA analysis available
- [x] simple HTML output 
- [x] figure
- [x] include genomic data set.
- [x] standalone
- [x] Javascript: We could use either mpl3d or bokeh (http://bokeh.pydata.org/en/latest/docs/user_guide/tools.html) the latter being more powerful and better maintained, the former being closely linked to matplotlib. We decided to use for mpl3d. Light weight and works with just a few lines for what we want to do. Bokeh may be use in a future version.

speed
~~~~~~~~~

- 12Nov2015: on v17 data set, analysis takes about 16 minutes on a mac or a dell 6520 (265 drugs, 677 features).
- Using multicore analysis (4 cores) takes about 9-10 minutes (10 Nov). Surprinsingly only a factor 2 improvmenents. We know that 4 cores does not mean 4x faster. However, note that this a fraction is due to the usage of the low_memory option (set to False), which means the analysis is slower by 20% for sure.  
- 24Oct2015 on v17 data set, analysis takes about 18-20 minutes on 265 drugs, 677 features 
- 12Oct2015 on v17 data set, analysis takes about 22-25 minutes on 265 drugs, 677 features 


Version 2
------------

- [ ] Elastic Net

