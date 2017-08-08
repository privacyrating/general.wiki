# Python

To group the google play apps into categories, we used [Python](https://www.python.org/) in combination with datamining algorithm from the [SciKit](http://scikit-learn.org/stable/) library.

Why did we choose python and not any other language? Python is commonly used for datamining with a big community behind.    
If [Julia](https://julialang.org) would be supported by more platforms and the datamining community is growing bigger, I would use Julia instead, because it is easier to use, faster and doesn't create one problem after another.

# TF-IDF
(**T**ext**F**requenzy - **I**nversed **D**ocument**F**requenzy)
Clustering algorithm can only use numeric values, so we had to transform the title and description of each app, which we use for clustering, into an _app x feature_ matrix containing the relative frequenzy of significant features (words).

To achive this we used the [TfidfVectorizer](http://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) from SciKit. TF-IDF needs two values:
* min_df - ignore terms that have a document frequency strictly lower than the given threshold
* max_df - ignore terms that have a document frequency strictly higher than the given threshold (corpus-specific stop words)

# Finding the right clustering algorithm

We take a look at many [algorithms](http://scikit-learn.org/stable/modules/clustering.html) to solve our problem. Some of them needed the knowlege of the amount of clusters in the given dataset. Since we doesn't realy know the amount, we can not use these algorithms. By virtue of the bad implementation of algorithms in SciKit some others blew up the memory or did not terminate.

* K-Means - need knowlege about amount of clusters
* Affinity propagation - doesn't terminate
* Mean-Shift - doesn't terminate
* Ward hierarchical clustering - blows up memory
* DBSCAN - makes noise

At the end, we decided to use [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN) to cluster the apps.
