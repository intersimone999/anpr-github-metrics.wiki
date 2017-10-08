On the Internet, where the number of choices is overwhelming, there is need to filter, prioritize and efficiently deliver relevant information in order to alleviate the problem of information overload, which has created a potential problem to many Internet users. Recommender systems solve this problem by searching through large volume of dynamically generated information to provide users with personalized content and services. This section exposes in details the "Assignees Recommendation Engine" (AREs) as a decision support system in the process of issues assignment on GitHub.
<br>
The AREs aims to provide recommendations for ticket assignees. Given an open ticket, the engine finds the most similar ticket, already fixed, given by a similarity measure based on Vector Space Model. Let sim(oi, fi) be 
 the similarity between an open issue and a past "fixed" issue. For each pair of tickets is computed a distance as as 1-sim(oi, fi) and the average distance taken into account. Those whose distance is greater than the mean distance are discarded. Once find the most similar issues, the AREs considers all the users which contribuited and all commit involved in each "fixed" issue and it recommends the user which has the best change coverage(affinities with the issue) given by a weighted sum based on the similarity between the open issue and each issue  per the  percentege of user's changes in each commit involved in the issue, over the total chages in each commit.

<br></br>
The algorithm we implemented want to be proof-of-concept 


<h2>Future implementation </h2>
We aim to improve the Recommender engine taking into account timespans of issues and user expertieses and interests while solving specific issues. We aim to identify key characteristics of users in order to have a better matching in assignments.  