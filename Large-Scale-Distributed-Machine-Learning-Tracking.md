## Tracking

Include:

> 1. Python基础
> 2. Numpy
> 3. Scipy
> 4. Pandas
> 5. Scikit-learn
> 6. 特征工程
> 7. 模型调优

### Python 基础

- [multiple dispatch](https://github.com/mrocklin/multipledispatch/)

A relatively sane approach to multiple dispatch in Python.一个比较好玩的库，用来做python下的方法多态；[这里](http://www.artima.com/weblogs/viewpost.jsp?thread=101605)有对multiple dispatch的说明；

- [python-3-patterns-idioms-test](http://python-3-patterns-idioms-test.readthedocs.io/en/latest/Part1.html)

- [函数式编程简介](http://kachayev.github.io/talks/uapycon2012/index.html#/1)

python函数式编程的入门ppt，讲的很清楚，包括python下函数式编程如何做，filter，map，reduce，便函数，柯里化，itertools里的函数等
Functional style = apply transformation and actions and compositions

- [python的好资源-fullstaskpython](https://www.fullstackpython.com/)

- python中的并行处理

[python 官网关于并行处理的库](https://docs.python.org/3.5/library/concurrent.futures.html)

[Scalable COncurrent Operations in Python - SCOOP](http://scoop.readthedocs.io/en/0.7/)

[A simplified parallel computing model for Python. DECO automatically parallelizes Python programs, and requires minimal modifications to existing serial programs](https://github.com/alex-sherman/deco)

[Magic decorator syntax for asynchronous code in Python 2.7](https://github.com/madisonmay/Tomorrow)

[Lightweight in-process concurrent programming](https://github.com/python-greenlet/greenlet)

### Numpy

- [From python to numpy](http://www.labri.fr/perso/nrougier/from-python-to-numpy/)

一本介绍numpy的书，非常值得去读; This book is about vectorization, be it at the code or problem level. We'll see this difference is important before looking at custom vectorization.

剖析了Numpy比较深的东西

- [100 numpy exercises](http://www.labri.fr/perso/nrougier/teaching/numpy.100/)

100道numpy的练习题

- [Numpy 简要教程](http://www.jianshu.com/p/57e3c0a92f3a)

对Numpy比较浅显的介绍，更多是关于API的使用，不讲原理

### DataShape

可以看作是Numpy的扩展

- [DataShape](http://datashape.readthedocs.io/en/latest/overview.html)

### Dask

Dask: Parallel Computing in Python

* [Dask的全面介绍](http://matthewrocklin.com/slides/strata-london-2017.html#/)
* [Dask learn blog](http://jcrist.github.io/blog.html)
    * Dask and Scikit-Learn -- Putting it all together
    * Introducing Dask-SearchCV
    * Dask and Scikit-Learn -- Data Parallelism
    * Dask and Scikit-Learn -- Model Parallelism
* [Talks about dask](http://jcrist.github.io/pages/talks.html)
* [Functional Standard Library](http://matthewrocklin.com/slides/baypiggies-dec-2014/slides.slides.html#/)
* [Functional Performance with Core Data Structures](http://matthewrocklin.com/slides/baypiggies-dec-2014/performance.slides.html#/)
* [Streaming Analytics with toolz](http://matthewrocklin.com/slides/baypiggies-dec-2014/streaming.slides.html#/)
* [dask Parallel Computing with Dask](https://github.com/shniu/dask-pydata-dc-2016/blob/master/Parallel%20Computing%20with%20Dask.ipynb)
* [pytoolz](https://toolz.readthedocs.io/en/latest/)
* [cytoolz](https://github.com/pytoolz/cytoolz)
* [talks about dask Flexible Parallelism](http://jcrist.github.io/talks/harvard_cs207_talk/slides.html#/4/7)

### 特征工程

* [Using pandas and scikit-learn together can be a bit clunky. For complex preprocessing, the scikit-learn Pipeline conveniently chains together transformers. But, it will convert your DataFrame to a numpy array. In this talk, we will walk through pandas DataFrames, scikit-learn preprocessing and Pipelines, and how to use custom transformers to stay in pandas land.](https://www.youtube.com/watch?v=BFaadIqWlAg)

* [pandas-pipelines-custom-transformers](https://github.com/jem1031/pandas-pipelines-custom-transformers/blob/master/slides.pdf)

