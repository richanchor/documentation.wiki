Black hole is so heavy, it pulls matter (including light) which passed its event horizon. This natural fact inspires us very much in scores clustering problem.

Suppose we have an array of N scores, which needs to be divided into K groups whose values are similar. It's easy if the scores are uniform, we split the array into K groups of 20%.
```
# N = 10, K = 5
1 2 3 4 5 6 7 8 9 10 => {1, 2}, {3, 4}, {5, 6}, {7, 8}, {9, 10}
```

But, real world values often laid on gaussian/normal distribution or some complicated one, the equal-method won't works.

```
# bad group division
1 3 3 5 5 6 6 8 8 10 => {1, 3}, {3, 5}, {5, 6}, {6, 8}, {8, 10}
```

Result need to be more reasonable like
```
1 3 3 5 5 6 6 8 8 10 => {1}, {3, 3}, {5, 5, 6, 6}, {8, 8}, {10}
```

This post introduces a natural-based method, which is inspired by [black hole](https://en.wikipedia.org/wiki/Black_hole)'s [gravitational force](https://en.wikipedia.org/wiki/Gravity), [Kmeans](https://en.wikipedia.org/wiki/K-means_clustering) and [K-nearest neighbors](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm) algorithms to perform the result above.

## Algorithms

### Step by step

#### Step 1. Sort the array by decrease order (increase order is ok, too).

#### Step 2. Define a gravitational force function between two scores

#### Step 3. Grouping

##### 3.0.
 - If array is empty
   - If group count = K, exit.
   - Else go to step 2. and tuning parameters **F** and **e**
 - If array is not empty, go to step **3.1.**
##### 3.1. Create a new group G, increase group count. Poll (pick and remove from array) X as first value of arrays, put X to new group. Go to step **3.2.**

##### 3.2. Pick Y as first value of arrays
 - if f(X, Y) > F, remove Y out of array and add to group G. go to step **3.2.**
 - if f(X, Y) < F, go to step **3.0.**

### Simulation for algorithms

```
# * * * * * * * * * (new group)
# # # * * * * * * * (add values)
# # # @ * * * * * * (new group)
# # # @ @ @ @ * * * (add values)
# # # @ @ @ @ & * * (new group)
# # # @ @ @ @ & & & (add values)
Groups: {# # #}, {@ @ @ @}, {& & &}
```

### Tuning (F, e) parameters and algorithms' complexity

Let's look again into the gravitational force function

We can see:
 - The higher **F**, the less group can be divided. (strong force pull more matter, so less chance to create many of groups)
 - The higher **e**, the more group can be divided. (less force pull less matter, more chance to create many of groups)

So we have three ways of tuning **(F, e)**, and so perform different algorithms' complexity

#### Fix F and find e
We search for value of **e** until the algorithms can divide array into K groups.  

Complexity: Nlog

#### Fix e and find F

#### Find both F and e

The result in the example from this post's introduction came from assigning fixed parameter **e = 4.0**


## Application

We can use this algorithms rank our website/app/game by visits, downloads, purchases... (1 to 5 stars)

Or, like google normalizes all websites' [pagerank](https://en.wikipedia.org/wiki/PageRank) into 0 to 9. Our algorithms was also applied to site ranking at [Coccoc search](http://coccoc.com/search#!), too.

In [RFM model](https://blog.richanchor.com/2016/06/09/using-rfm-model-to-evaluate-customers-database/), we use this algorithms to divide array values into 5 groups of similar scores. It performs a better RFM model than the usual.


P/S: This is our in-garage algorithms, it's great if it could help your work. All ideas of improvement or generalization for the algorithms are welcome. ;)