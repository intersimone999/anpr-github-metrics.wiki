The Assignees Recommendation Engine aims to provide recommendations for ticket assignees. Given an open ticket, the engine find the most similar fixed ones based on some text and topic similarity metric. First, a distance is computed for each ticket based on those similarity. Those whom distance is greater than the mean distance are discarded. Then, it finds the commits and the users involved in each issue and it recommends the user which has the best rank given by a weighted sum based on the percentege of user's changes in each commit and the similarity between the open issue and the fixed issue underling that commit. The formula is shown below:

(formula)

wherein 
  





