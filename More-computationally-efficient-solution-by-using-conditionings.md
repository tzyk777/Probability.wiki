###Problem
Consider n independent trails in which each trail results in one of the outcomes 1,....k, with respective probabilities p1,....pk, ![](http://mathurl.com/hh8g6fc.png). Suppose further that n>k, and that we are interested in determining the probability that each outcome occurs at least once.

###Solution

####Inclusion-exclusion theorem
If we let Ai denote the event that outcome i does not occur in any of the n trails, then the desired probability is ![](http://mathurl.com/jtlfwy6.png), and it can be obtained by using the inclusion-exclusion theorem as follows:

![](http://mathurl.com/hhsj2tb.png)

![](http://mathurl.com/hq8as7r.png)

The computation requires ![](http://mathurl.com/hu3e76e.png) calculations, which is equal to ![](http://mathurl.com/gs8zx4h.png)(Note (1+1)^k), each of which is a quantity raised to the power n. The preceding solution is thus computationally inefficient when k is large, if we regard the time complexity of multiplication is O(c), then in total ![](http://mathurl.com/gs8zx4h.png) number of times multiplication are required, thus the total time complexity of this solution is O(c(![](http://mathurl.com/gs8zx4h.png))) ~ O(![](http://mathurl.com/zsvthn9.png))

####Conditional probability approach

#####Motivation
To begin, note that if we start by conditioning on Nk ( the number of times that outcome k occurs) then when Nk > 0 the resulting conditional probability will equal the probability all of the outcome 1.....k-1 occur at least once when n-Nk trails are performed, where each trail result in one the outcome 1....k-1 with respective probability ![](http://mathurl.com/z9ga9tx.png). 

We can generalize this process. The recursion formula is

![](http://mathurl.com/z2cm4mb.png)

Starting with
p(m, 1) = 1, if m >=1
p(m, 1) = 0, if m = 0

Note outcome r happens at least 1 once and at most m-r+1 times to satisfy the constraint that each of the r outcomes happens at least once when m trails are performed.
We can use the preceding recursion to obtain the quantities P(m, 2), m = 2, 3....n-(k-2) and then the quantities p(m, 3), m = 3, 4, 5, .....n-(k-3) up to P(m, k-1) m = k-1, .....n-1, note P(n, k) is desired.
It is not difficult to check that the amount of computation needed is a polynomial function of k, therefore its time complexity is O(k^2), which is much smaller than the previous solution.

###Implementation
TODO
