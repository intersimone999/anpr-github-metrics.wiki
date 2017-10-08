The number of choices on the Internet is overwhelming, there is need to filter, prioritise, and efficiently deliver relevant information in order to alleviate the problem of information overloading, which has created a potential problem for many Internet users. Recommender systems address this problem by searching through large volumes of dynamically generated data to provide users with personalised content and services. 

This section exposes in more detail the "Assignees Recommendation Engine" (AREs), a decision support system in the process of issues assignment on GitHub.

<br>
AREs aims at providing recommendations for ticket assignees. Given an open ticket, the engine finds the most similar ticket, already fixed, given by a similarity measure based on Vector Space Model. Let sim(oi, fi) be the similarity between an open issue and a past "fixed" issue. For each pair of tickets a distance is computed as as 1-sim(oi, fi) and the average distance is taken into account. 

The tickets whose distance is greater than the mean distance are discarded. Once the most similar tickets are found, AREs considers all the users which contributed and all commits involved in each "fixed" issue and recommends the user with the best change coverage (affinities with the issue). The coverage in question is given by a weighted sum based on the similarity between the open ticket andh the percentage of every user's changes in each commit involved in that ticket, over the total changes in each commit.
 
<br></br>

The algorithm we implemented is a proof-of-concept of the above automated recommendation procedure.
 
 
<h2>Future Developments Implementation </h2>

We now aim to improve the Recommender engine taking into account timespans of issues and users' expertise and interests while solving specific issues. We aim to improve the design with a mechanism to identify key characteristics of users in order to have better recommendation for improved ticket assignments. 