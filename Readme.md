🎬 Hybrid Collaborative Filtering on MovieLens 100K
📌 Overview

Recommender systems aim to predict how users will rate items they have not yet interacted with.
One of the most widely used approaches for this task is neighbourhood-based collaborative filtering, which relies on similarities between users or items derived from historical rating data.

In this project, three recommender models are implemented and evaluated on the MovieLens 100K dataset:

User–User Collaborative Filtering

Item–Item Collaborative Filtering

Hybrid Collaborative Filtering (User-Based + Item-Based)

The primary objective is to design a hybrid model that outperforms both user-based and item-based baselines, as required by the assignment.
Performance is evaluated using Normalized Mean Absolute Error (NMAE) with 5-fold cross-validation.

📂 Dataset and Experimental Setup
MovieLens 100K Dataset

100,000 ratings

943 users

1682 movies

Ratings range from 1 to 5

The dataset is pre-split into five folds (u1 to u5).

Each fold contains:

uX.base → Training set

uX.test → Testing set

Cross-Validation Procedure

For each fold:

Train the model using uX.base

Generate predictions for uX.test

Compute MAE and NMAE

Report final performance as the average over all 5 folds

📏 Evaluation Metric

The primary evaluation metric is Normalized Mean Absolute Error (NMAE).

👤 User–User Collaborative Filtering
Core Idea

User-based collaborative filtering assumes that:

Users who rated similar movies similarly in the past will also rate unseen movies similarly.

Prediction steps:

Find users similar to the target user

Consider their ratings for the target item

Combine ratings using similarity-weighted averaging

Rating Matrix Construction

A user–item rating matrix R ∈ R ^{943×1682}
 is built from training data

Unobserved ratings are set to zero

Mean-centering per user is applied to remove user bias

Similarity Computation

Cosine similarity is computed on mean-centered ratings

Equivalent to Pearson correlation

Self-similarity is removed by zeroing the diagonal

User-Based Results
Fold	MAE	NMAE
1	0.7529	0.1882
2	0.7401	0.1850
3	0.7348	0.1837
4	0.7355	0.1839
5	0.7420	0.1855
Average	0.7411	0.1853

Limitations

Sparse user overlap

High variance for users with few ratings

🎥 Item–Item Collaborative Filtering
Core Idea

Item-based collaborative filtering assumes that:

Users tend to rate similar items similarly.

Instead of finding similar users:

Find items similar to the target item

Use the user’s ratings on those items

Combine them using similarity-weighted averaging

Item-based methods are generally more stable because item similarities change less frequently.

Adjusted Cosine Similarity

User bias is removed using mean-centering

Adjusted cosine similarity is used to prevent distortion from consistent raters

Top-K Neighbourhood (Sarwar Method)

Only the top K = 30 most similar items rated by the user are considered

Improves robustness and reduces noise

Falls back to user mean if no neighbours exist

Item-Based Results
Fold	MAE	NMAE
1	0.7502	0.1875
2	0.7320	0.1830
3	0.7303	0.1826
4	0.7311	0.1828
5	0.7396	0.1849
Average	0.7366	0.1842
🔀 Hybrid Collaborative Filtering Model
Motivation

User-based and item-based methods have complementary strengths:

User-based → Captures personal taste

Item-based → Captures item structure and stability

The hybrid model combines both signals to reduce:

Sparsity

Variance

Cold-start effects

Bias Modeling

Ratings are decomposed into:

Global mean 
𝜇

User bias 
𝑏_𝑢
	​
Item bias 
𝑏_𝑖

This ensures predictions are centered around realistic baselines.

Advanced User Similarity

User similarity combines:

ATURPJ similarity

Captures rating pattern shape

Penalizes low overlap

Incorporates variance consistency

Koren–Bell shrinkage Pearson similarity

Reduces overfitting for small overlaps

Blended Item Similarity

Item similarity is computed as a blend of:

Cosine similarity on bias-centered ratings

Adjusted cosine similarity on user-mean-centered ratings

Hybrid Prediction

For a given user 𝑢 and item 𝑖 :

Compute user-based prediction  𝑝_𝑢
	
Compute item-based prediction 𝑝_𝑖
	​
Combine them using a weighted average

Hybrid Results
Fold	MAE	NMAE
1	0.7193	0.1798
2	0.7059	0.1765
3	0.7081	0.1770
4	0.7062	0.1766
5	0.7133	0.1783
Average	0.7106	0.1776
📊 Final Comparison
Model	Avg MAE	Avg NMAE
User-Based	0.7411	0.1853
Item-Based	0.7366	0.1842
Hybrid	0.7106	0.1776
✅ Conclusion

This project demonstrates that combining multiple neighbourhood-based approaches leads to significant performance improvements.

The hybrid model consistently outperforms both user-based and item-based baselines across all folds, satisfying the competition-oriented requirement of the assignment.

Key factors behind the improvement:

Bias-aware modeling

Robust similarity computation

Balanced integration of user and item signals

All results are fully reproducible using the provided Python implementation and strictly follow neighbourhood-based collaborative filtering principles.