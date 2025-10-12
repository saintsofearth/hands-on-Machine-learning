# What is machine learning?
- A less technical sound definition would be "A way of programming computer such that they can learn from data"
- Or it is a way of programming a system such that once done with the training of the system, the system will acquire the ability to make decision 
- The copy pasted bookish definition is as follows: "A computer is said to learn from **experience E** with respect to some **task T** and some **performance measure P**, if its performance on T, as measured by P, improves with experience E."  

A classical example to understand machine learning is mail spam filteration system. In this the user is asked to label mail as spam or ham, later based on the labeling and enough labelled mails the system(mail application) starts recognizing inbounds emails as spam or ham without any user manual intervention.

Now if we observe the definition we can see few terms repeating like: **Training**, **Learning**. One question that comes into mind is how these terminologies linked with machine learning.

To understand above terms, let's by heart a few of machine learning terminologies and explore their meaning & context incrementally.
- Training set: The examples that the system uses to learn.
- Training instance: The training example.
- Model: The part of machine learning system that learns and makes predictions(Neural networks, random forests). A term which is at the tip of the tongue of every software developer.

# Why use machine learning and how does it benefits us over conventional programming?


# Types of Machine learning system
With the availability of so many machine learning system it is better to categories these on the basis of these 3 board criteria:
- Trainig Supervision: How the system is being supervised during the learning phase. This brings in **supervised**, **unsupervised**, **semi-supervised**, **self-supervised** and others.
- When the system learns: Can the system learn on the fly or does the system has to  i.e. **online** vs **batch** learning.
- How the system is making predictions: By comparing new data points with the known ones or by detecting the pattern. **instance based** vs **model based** learning.

Above mentioned criteria are not individual entities or to be used as individual entities. Different types of machine learning system can be combined to fulfill the user requirement. For example a spam filter can be designed to learn on the fly using a deep neural network model, under human supervision with provided examples of ham & spam; this makes it an online, model-based, supervised learning system.

# Training Supervision
How it is determined that whether a ML system is **Supervised**, **Unsupervised**, **Semi-supervised** & **Self-supervised**? It is classified according to the amount and the type of supervision the system get during training.

  - **Supervised Learning**: The training data that a supervised ML system gets has predictions available against each data point. In textbook terminology these predictions wrt training data is known as labels. For example in the case of spam filteration for an inbound email the user is marking it as spam or ham i.e. the user is labeling that particular email. Later the ML sys. based on this info. mark new incoming email as spam or ham. One can feel that this is sort of classifying task and indeed a typical supervised learning task is *classification*. Another popular task wrt supervised ML sys. is *regression*. Regression is when the sys. needs to predict a target(label in case of classification) numeric value, such as the price of a car, given a set of features( mileage, age, brand) etc.

  - **Unsupervised Learning**: Unlike supervised learning, here the training data doesn't consists of prediction/label/target. Basically the system is tries to learn on its own. For example if you want to design a system that predict what sorts of content different age groups consume maximum on Youtube. Now when designing the system at no point you're syst. has the info on which age group is actually consuming what content. It is system that finds the connection without our help. Its more like you are trying to *cluster* different age groups based on their viewership. *Clustering* algorithm is one of the task of unsupervised learning. *Visualization* & *Anomaly detection* are also important tasks of unsupervised learning.

  Visualization is when you feed a lot of complex and unlabeled data and the output is a 2D or 3D representation of the input data for easier data plotting.
  Anomaly detection is like detecting unusual credit card transaction, catching manufacturing defects etc.

  With unsupervised learning an additional task has to be carried out almost max number of times and that is *dimensionality reduction*. The goal of dimensionality reduction is to simplify the data without losing too much of information.
    - Novelty detection
    - association rule learing

  - **Semi-supervised learning**: In semi-supervised learning we have few unlabeled data instances & a few labeled instances. This is generally done because labeling data is usually time-consuming and costly. For example google photos; The system clusters a group of family photos with same set of people(unsupervised learning) and once the clusters are formed all you need to do is to label each member in photo(supervised learning). Based on this the system then automatically start recognizing the family member and start clubbing the photos accordingly. Most semi-supervised learning algorithms are combinations of unsupervised & supervised learning.

  - **Self-supervised learning**: Here we generate a fully labeled dataset from a fully unlabeled one.

  - **Reinforcement learning**: Here the learning system is called an agent. The agent observes the environment, select and perform an action. Based on its action it gets reward, which can be either +ve or -ve. If its a -ve reward then the agent learn itself and considers the next best strategy/policy to get the most +ve rewards over time. *Strategy/Policy* defines what action the agent should choose when it is in a given situation.

# Batch Versus Online Learning




