*Boltzmann sampling* is a technique to obtain *efficient uniform random generators* for a large variety of classes. Efficient generally means that 

### Combinatorial classes and the Boltzmann distribution

Consider a set 𝓒 of any kind of objects. We will call 𝓒 a *combinatorial class* if we can define for each object γ ∈ 𝓒 a *size* |γ| ∈ ℕ, such that the number of objects in 𝓒 that have the same size n is finite.

For example, the class 𝓖 of undirected simple graphs (no self-loops and no multiple edges) where the nodes are labelled with consecutive integers starting from 1 is a combinatorial class if we set |g| = number of nodes in g. Clearly, the number of graphs in 𝓖 that have n nodes is finite. Another possible choice for |g| would be the number of edges of g. Other definitions of |g|, like for example the number of connected components  do not lead to proper combinatorial classes.

Combinatorial classes may be infinite but are always countable. A bijection between two combinatorial classes that preserves sizes is called a *combinatorial isomorphism*. The concept of a combinatorial class is a very broad one.

Now let 𝓒 be a combinatorial class and n ∈ ℕ be any given size. Let's consider the problem of constructing a random generator that draws each object γ of size n in 𝓒 with equal probability - in other words, that samples from the *uniform* distribution on the elements in 𝓒 restricted to objects of size size n. If we are able to construct a sampler on the whole class 𝓒 such that 

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=Pr(\gamma)\sim%20f(|\gamma|)

that is, the probability of any object γ ∈ 𝓒 of being drawn is *proportional* to some function f that only depends on the size of γ, then we can easily solve the above problem by simply running the sampler until an object of the desired size n is drawn.

What are reasonable choices of f? In order to obtain an actual probability distribution on 𝓒, it must hold that
![](http://chart.apis.google.com/chart?cht=tx&chl=\sum_{\gamma\in\mathcal{C}}f(|\gamma|)<\infty).
The constant of proportionality is then the value of this infinite sum. There are two choices of f that lead to two different sorts of so called *Boltzmann dsitributions*:

* The *ordinary* Boltzmann distribution is obtained by setting
![](http://chart.apis.google.com/chart?cht=tx&chl=f(\gamma)=x^{|\gamma|}).
* For the *exponential* Boltzmann distribution we set
![](http://chart.apis.google.com/chart?cht=tx&chl=f(\gamma)=\frac{1}{|\gamma|!}x^{|\gamma|}).

In both cases, the parameter x is from some real interval (0,ρ), see below.

