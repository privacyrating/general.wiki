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

# The right clustering algorithm

We take a look at many [algorithms](http://scikit-learn.org/stable/modules/clustering.html) to solve our problem. Some of them needed the knowlege of the amount of clusters in the given dataset. Since we doesn't realy know the amount, we can not use these algorithms. By virtue of the bad implementation of algorithms in SciKit some others blew up the memory or did not terminate.

Some algorithms:
* K-Means - need knowlege about amount of clusters
* Affinity propagation - doesn't terminate
* Mean-Shift - doesn't terminate
* Ward hierarchical clustering - blows up memory
* DBSCAN - makes noise

At the end, we decided to use [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN) to cluster the apps.

# Metric

DBSCAN uses the distance between each sample to decide if a sample belongs to a cluster or not. There are many metrics for calculating the distance between points in an n-dimensional universe.

[Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance):   
![Euclidean distance](https://github.com/privacyrating/general/blob/master/presentation/img/1_euclidian.png)

[L2](https://en.wikipedia.org/wiki/L2_space):   
![L2](https://github.com/privacyrating/general/blob/master/presentation/img/3_l2.png)

[Minkowski](https://en.wikipedia.org/wiki/Minkowski_space):   
![Minkowski](https://github.com/privacyrating/general/blob/master/presentation/img/4_minkowski_p_2_0.png)

[Cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity):   
![Cosine similarity](https://github.com/privacyrating/general/blob/master/presentation/img/2_cosine_brute.png)

and some more...

As you can see, the cosine similarity is a good metric for clustering text documents and often used by the community.

# Find good parameters
While TF-IDF needs min-df and max-df, DBSCAN also needs a good value for the epsilon (the maximal distance between points). To find these values and maybe discover some connections between them, we combined always two different dimensions and take a look at the results.

In the beginning we tried to cluster a [dataset](http://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_20newsgroups.html) for testing. We combined the dimensions min-df (absolute) and max-df (relative) and looked at the loss of documents and the amount of discovered clusters.   
![df_3_cosin](https://github.com/privacyrating/general/blob/master/presentation/img/df_3_cosin.png)
![df_3_cosin_nofc](https://github.com/privacyrating/general/blob/master/presentation/img/df_3_cosin_nofc.png)

As you can see, we have a strange behavior between document loss and number of cluster. We expected to see, that if the document loss lows down, the number of clusters would rise up. In real the opposite happened.

In fact, that max-df doesn't result big deviation, we taked a good looking value for it and combined min-df and epsilon in the next step.   
![df_eps_1_cosin](https://github.com/privacyrating/general/blob/master/presentation/img/df_eps_1_cosin.png)
![df_eps_1_cosin_nofc](https://github.com/privacyrating/general/blob/master/presentation/img/df_eps_1_cosin_nofc.png)

Now in fact that we know more about how to work with text documents we tried to analyze the android apps. At beginning olny a few, later with an amount of 20,000 apps.   
![gp_2_cosin](https://github.com/privacyrating/general/blob/master/presentation/img/gp_2_cosin.png)
![gp_2_cosin_nofc](https://github.com/privacyrating/general/blob/master/presentation/img/gp_2_cosin_nofc.png)

We noticed quickly that we need to use a relative value for min-df. Finding a good relative value wasn't easy. We thought we have a good amount of clusters with less noise, but noticed that one or two clusters containing nearly all apps. We simply forgot to monitor the quality of the TF-IDF feature extraction. It contained only 5-10 words because we snipped all others off with our values for min-df and max-df.

After discovering this, we monitored the quality of TF-IDF at every following step. We also wanted to know how many features are needed to get good results and at which point the result got overfeeded. So we combined the amount of apps and the amount of features.
![features_3](https://github.com/privacyrating/general/blob/master/presentation/img/features_3.png)
![features_3_nofc](https://github.com/privacyrating/general/blob/master/presentation/img/features_3_nofc.png)

# Our values

At the end we decided to use this values for our clustering:
* max-df: 0.01
* min-df: 0.005
* eps: 0.45
* min-samples: 30
* features: 1500

We now have 42 clusters but a document lost of more than 50% and a too big cluster.

# Combining algorithms

We tried three different ways to get away this loss.

* Combinding the clusters from DBSCAN with a classifier (Clustering_id: 0)
* Combinding number of clusters from DBSCAN with K-MEANS  (Clustering_id: 1)
* Using the number of categories from GooglePlay for K-MEANS  (Clustering_id: 2)

Due to the fact that the number of clusters from DBSCAN and the number of categories from GooglePlay are nearly the same, we got similar results, but not satisfactory.

As a classifier to assign the noise from DBSCAN to the resulted clusters wie tried:
* [DecisionTree](http://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)
* [BernoulliNB](http://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.BernoulliNB.html)
* [MLP](http://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html)
* [AdaBoost](http://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostClassifier.html)
* [KNeighbors](http://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html)

Only KNeighbors provided satisfactory results, but the big cluster got bigger.

You can find our implementation in these files:
* [db_kama.py](https://github.com/privacyrating/general/blob/master/clustering/db_kama.py) - used for research
* [db_kama_features.py](https://github.com/privacyrating/general/blob/master/clustering/db_kama_features.py) - used for research (features)
* [db_kmeans.py](https://github.com/privacyrating/general/blob/master/clustering/db_kmeans.py) - used for generating clusters (Clustering_id: 0-2)
* [db_sample.py](https://github.com/privacyrating/general/blob/master/clustering/db_sample.py) - old script, used for research

kama: (German) Kombiniere alles mit allem, (English) Combine everything with everything

# Hierarchical DBSCAN

To split up too large clusters we tried to use the [hierarchical extension](https://pypi.python.org/pypi/hdbscan/) from DBSCAN but it blew up the memory.

We wrote our own algorithm similar to the idea behind HDBSCAN, combining DBSCAN and KNeighbors and called it **D**ensity- and **C**lassified-**B**ased **S**patial **C**lustering of **A**pplications. We used DBSCAN again on big cluster with a smaller epsilon and added the new clusters back to the others. The new noise got assigned by KNeighbors back to all clusters.

We was not satisfied with the results, because at every iteration we splattered the noise (we call it garbage) all over the clusters.

You can find our implementation in these files:
* [dcbsca.py](https://github.com/privacyrating/general/blob/master/clustering/dcbsca.py) (Clustering_id: 6)
* [dcbsca2.py](https://github.com/privacyrating/general/blob/master/clustering/dcbsca2.py) (Clustering_id: 7)
* [dcbsca3.py](https://github.com/privacyrating/general/blob/master/clustering/dcbsca3.py) (Clustering_id: 8)

(Yes, these three files only differenciate in function `reduce_clusters(X, app_ids, labels)` and could be merged into one file)

# Proofing quality of clusters

We developed a small [webpage](http://privacyranking.cs.hs-rm.de/score/) for collecting user based informations of matching apps. The user gets one app and below a combination of three apps that are in the same category as the app on the top and three from random categories. Then the user decides if each app is matching the app above or not.

These values are stored in our [database](Database) but currently not used.

You can find our implementation in these files:
* [index.php](https://github.com/privacyrating/general/blob/master/clustering/webpage/index.php)
* [style.css](https://github.com/privacyrating/general/blob/master/clustering/webpage/style.css)