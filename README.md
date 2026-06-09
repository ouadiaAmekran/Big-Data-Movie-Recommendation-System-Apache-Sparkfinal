# Big Data Movie Recommendation System — Apache Spark

## Overview

This project builds a large-scale movie recommendation system using the Apache Spark ecosystem, designed to handle datasets too large to process on a single machine. It demonstrates the application of distributed computing principles to a classic collaborative filtering problem, and represents a practical engagement with the Big Data engineering stack that powers recommendation engines at companies like Netflix, Amazon, and Spotify.

Recommendation systems are among the highest-impact applications of machine learning in the consumer internet — they directly drive user engagement, content discovery, and platform retention. Building one at scale, with proper distributed infrastructure, requires a very different set of skills than building a proof-of-concept on a laptop.

## What Was Built

The data processing pipeline used Apache Spark with PySpark as the primary computing framework. Raw movie rating data was ingested into HDFS (Hadoop Distributed File System), the distributed storage layer that allows large datasets to be stored and accessed across multiple nodes. Hive was used to query and transform this data using SQL-like syntax, enabling efficient aggregation and feature extraction at scale before the data entered the ML pipeline.

The recommendation engine was built using collaborative filtering — specifically the Alternating Least Squares (ALS) algorithm available in Spark MLlib. ALS factorizes the user-item interaction matrix into low-dimensional latent factor representations of users and items, capturing hidden preference patterns that drive recommendations. The distributed implementation in Spark allows this factorization to run across hundreds of millions of user-item interactions that would be computationally infeasible on a single machine.

Model evaluation used standard recommendation metrics — RMSE for rating prediction accuracy, and precision/recall at K for top-N recommendation quality — computed in a distributed fashion to maintain scalability.

## Why This Project Matters

Distributed computing is a fundamental skill for any data engineer or data scientist working with production-scale data. Understanding how Spark distributes computation across a cluster, how HDFS manages data locality to minimize network transfer, and how to write PySpark code that avoids common performance pitfalls (such as excessive shuffling or collecting large datasets to the driver) requires hands-on experience that classroom instruction alone cannot provide.

This project demonstrates exactly that — a complete, working Big Data pipeline built on the same foundational stack used in industry.

## Technologies Used

Apache Spark, PySpark, Hive, HDFS, collaborative filtering (ALS), Spark MLlib.
