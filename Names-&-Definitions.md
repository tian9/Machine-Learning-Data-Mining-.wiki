# Clustering
most from
    http://scikit-learn.org/stable/modules/clustering.html#overview-of-clustering-methods

![](https://photos.google.com/photo/AF1QipNEqdIBRV9KlwP-P4c07VmVcDYal6l6V6Ic9b8u)

### K-means
The KMeans algorithm clusters data by trying to separate samples in n groups of equal variance, minimizing a criterion known as the inertia or within-cluster sum-of-squares. This algorithm requires the number of clusters to be specified. It scales well to large number of samples.
---basic K-means Algorithms, 3 steps. 
1. randomly choose k centroids (from the data set) 
2. (inner forloop) assign each sample to the nearest centroids.
3. (inner) re-choose centroids within each cluster.
go to step 2 until max-steps or converge

local minimum? -- try several times of initialization of centroids.
#### Mini Batch K-Means
For each sample in the mini-batch, the assigned centroid is updated by taking the streaming average of the sample.

### Affinity Propagation
creates clusters by sending messages between pairs of samples until convergence. A dataset is then described using a small number of exemplars, which are identified as those most representative of other samples. 
Affinity Propagation can be interesting as it chooses the number of clusters based on the data provided. 
The main drawback of Affinity Propagation is its complexity. 

### Mean Shift


### DBSCAN
 - Density-Based Spatial Clustering of Applications with Noise. Finds core samples of high density and expands clusters from them. Good for data which contains clusters of similar density.

    http://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html#sklearn.cluster.DBSCAN

### Birch clustering 
Implements the Birch clustering algorithm.
Every new sample is inserted into the root of the Clustering Feature Tree. It is then clubbed together with the subcluster that has the centroid closest to the new sample. This is done recursively till it ends up at the subcluster of the leaf of the tree has the closest centroid.

### Isotonic Regression 
The class IsotonicRegression fits a non-decreasing function to data. It solves the following problem:

    minimize \sum_i w_i (y_i - \hat{y}_i)^2

    subject to \hat{y}_{min} = \hat{y}_1 \le \hat{y}_2 ... \le \hat{y}_n = \hat{y}_{max}

where each w_i is strictly positive and each y_i is an arbitrary real number. It yields the vector which is composed of non-decreasing elements the closest in terms of mean squared error. In practice this list of elements forms a function that is piecewise linear.

    http://scikit-learn.org/stable/modules/isotonic.html


# curse of dimensionality [wiki]

There are multiple phenomena referred to by this name in domains such as numerical analysis, sampling, combinatorics, machine learning, data mining, and databases. The common theme of these problems is that when the dimensionality increases, the volume of the space increases so fast that the available data become sparse. This sparsity is problematic for any method that requires statistical significance. In order to obtain a statistically sound and reliable result, the amount of data needed to support the result often grows exponentially with the dimensionality. Also, organizing and searching data often relies on detecting areas where objects form groups with similar properties; in high dimensional data, however, all objects appear to be sparse and dissimilar in many ways, which prevents common data organization strategies from being efficient.
