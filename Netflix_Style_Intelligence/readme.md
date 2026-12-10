 **Netflix-Style Intelligence: Group Movies Using Unsupervised Learning**
**Part-1**
open Netflix and scroll the home page. Point at the rows: genres, "Because you watched...", kids, stand-up. Ask the room:
"Nobody tagged every film by hand. How could a computer decide which movies belong together?"
"What facts about a movie could it use without watching it?" (length, year, age rating, number of genres)
"Would two people group the same movies the same way?" (No. Keep that thought for Part 5.)
duration = running time · rating = age rating (TV-MA, PG…) · listed_in = genre tags.
paste this into ChatGPT or Claude, with the table above, and read its answer aloud.
Here are 12 movies with running time, release year and age rating. Group them into 3 groups of similar movies. Name each group and say why each movie belongs.
Below is a recorded answer from an AI that saw only this table, so every class sees the same thing.

**Part-3**
The four steps, on the board:
Place two starting centres on two movies (movie 2 and movie 1).
Measure the distance from every movie to each centre.
Assign each movie to its nearest centre.
Move each centre to the average of its group. Repeat until nothing moves.
distance: the straight line between two points = sideways step² + upward step², then the square root.
Movies 2, 3, 5, 6 are short and recent. Movies 1, 4, 7, 8 are long and older. K-Means found what you circled. It never names a group. 


**Clustering** is an unsupervised machine learning technique that groups similar, unlabeled data points together based on their shared characteristics or distance metrics.
Clustering algorithms calculate the similarity between data points using mathematical metrics such as Euclidean distance or cosine similarity.

**K-means clustering** is a popular unsupervised machine learning algorithm that partitions unlabeled data into K distinct, non-overlapping groups (clusters) based on feature similarity

**How the Algorithm Works**
K-means uses an iterative refinement process (a form of expectation-maximization):
1. Choose K. Decide on the target number of clusters (K).
2. Initialize Centroids. Place K initial centroids in the feature space, either randomly or using a smarter method like K-means++ to spread them out.
3. Assignment Step. Measure the distance from every data point to each centroid and assign each point to its closest cluster.
4. Update Step. Recalculate each centroid's position by taking the mean (average) of all data points assigned to that cluster.
5. Repeat. Loop through the assignment and update steps until the centroids stop moving significantly or a maximum number of iterations is reached.

**Choosing the Optimal K**
Because K must be specified beforehand, two common methods help find the right number of clusters:
• The Elbow Method. Plots the Within-Cluster Sum of Squares (WCSS / inertia) against different values of K. The optimal K is usually at the "elbow" point where adding more clusters yields diminishing returns in reducing variance.
• Silhouette Analysis. Measures how similar a data point is to its own cluster compared to other clusters, producing a score between -1 and +1 (higher is better).
**Hierarchical clustering** is an unsupervised machine learning method that groups similar data points into a multi-level tree of nested clusters.

**Main Approaches**
• Agglomerative (bottom-up): Starts with every data point as its own single-point cluster, then repeatedly merges the closest pairs until everything forms one big cluster.
• Divisive (top-down): Starts with all data points in a single cluster and recursively splits them into smaller groups until each point is separate (or a stopping rule is met).

**compare hierarchical clustering and k means clustering**
K-means splits data into a fixed number (K) of non-overlapping clusters around centroids, while hierarchical clustering builds a nested tree of clusters without needing K upfront.

**Key Differences**
• Number of clusters: K-means requires you to pick K beforehand (often via elbow or silhouette methods). Hierarchical clustering lets you inspect a tree diagram (dendrogram) and cut it at any level afterward.
• How they build clusters: K-means iteratively assigns points to the nearest centroid and updates centroids. Hierarchical clustering either merges closest clusters bottom-up (agglomerative) or splits big clusters top-down (divisive).
• Speed and scale: K-means is fast and scales well to large datasets (roughly linear time). Hierarchical clustering is much slower and heavier on memory for big datasets.
• Cluster shapes and distances: K-means favors spherical, evenly sized clusters and typically uses Euclidean distance. Hierarchical clustering supports flexible distance metrics and linkage rules, handling varied cluster shapes better.
• Reproducibility and permanence: K-means results can vary with random starting centroids unless seeded. Hierarchical clustering is deterministic, though once two branches merge or split, that step isn't undone.

**When to Pick Which**
• Choose K-means when you have a large dataset, want fast execution, and expect roughly round, similarly sized groups.
• Choose hierarchical clustering when your dataset is smaller, you don't know how many clusters make sense yet, or you want to see multi-level relationships in a dendrogram.
