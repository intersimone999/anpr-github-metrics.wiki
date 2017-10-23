The anpr-github-metrics system define RESTful API that provide services to analyze issues on GitHub. The APIs are described below.
</br> </br>

<h1>General Issues API</h1>

<table>
<tr>
<td><h3>Service</h3></td><td><h3>Method</h3></td><td><h3>Description</h3></td>
</tr>

<tr>
<td><b>analytics/average-first-response-time/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the average of the first response time to an issue</td>
</tr>

<tr>
<td><b>analytics/average-time-from-last-comment/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the time passed from the last comment of an issue, in average</td>
</tr>

<tr>
<td><b>analytics/first-response-time-distribution/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the distribution of the intervals between a ticket creation and its first response time</td>
</tr>

<tr>
<td><b>analytics/times-from-last-commit/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns a map of issues in the repository and the associated time from latest comment</td>
</tr>

</table>
<b>*</b> Not implemented yet. 
<br></br>
<br></br>
<br></br>

<h1>Closed Issues API</h1>

<table>
<tr>
<td><h3>Service</h3></td><td><h3>Method</h3></td><td><h3>Description</h3></td>
</tr>

<tr>
<td><b>analytics/average-closing-time/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the time needed to close an issue, in average </td>
</tr>

<tr>
<td><b>analytics/commented-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the closed issues in the repository that have at least one comment</td>
</tr>

<tr>
<td><b>analytics/closing-time-distribution/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the distribution of the intervals between a ticket creation and its closing</td>
</tr>

<tr>
<td><b>analytics/labeled-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the closed issues in the repository that have at least one label</td>
</tr>

<tr>
<td><b>analytics/number-of-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of closed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-commented-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of commented closed issues, i.e. issues with at least one comment, out of all closed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-labeled-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of labeled closed issues, i.e. issues with at least one label, out of all closed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-uncommented-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of uncommented closed issues, i.e. issues with no comment, out of all closed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-unlabeled-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of unlabeled closed issues, i.e. issues with no label, out of all closed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/uncommented-closed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns all the closed issues having no comment out of all closed issues in the repository</td>
</tr>

</table>
<b>*</b> Not implemented yet. 
<br></br>
<br></br>
<br></br>


<h1>Fixed Issues API</h1>

<table>
<tr>
<td><h3>Service</h3></td><td><h3>Method</h3></td><td><h3>Description</h3></td>
</tr>

<tr>
<td><b>analytics/average-fixing-time/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the time to fix an issue, in average</td>
</tr>

<tr>
<td><b>analytics/commented-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the fixed issues in the repository that have at least one comment</td>
</tr>

<tr>
<td><b>analytics/fixing-time-distribution/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the distribution of the intervals between a ticket creation and its fixing time</td>
</tr>

<tr>
<td><b>analytics/labeled-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the fixed issues in the repository that have at least one label</td>
</tr>

<tr>
<td><b>analytics/number-of-commented-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of commented fixed issues, i.e. issues with at least one comment, out of all fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-labeled-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of labeled fixed issues, i.e. issues with at least one label, out of all fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-uncommented-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>at least one
<td>Returns the number of uncommented fixed issues, i.e. issues with no comment, out of all fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-unlabeled-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of unlabeled fixed issues, i.e. issues with no label, out of all fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/uncommented-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns all the fixed issues having no comment out of all fixed issues in the repository</td>
</tr>

<tr>
<td><b>analytics/unlabeled-fixed-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns all the fixed issues having no label out of all fixed issues in the repository</td>
</tr>

</table>
<b>*</b> Not implemented yet. 
<br></br>
<br></br>
<br></br>

<h1>Open Issues API</h1>

<table>
<tr>
<td><h3>Service</h3></td><td><h3>Method</h3></td><td><h3>Description</h3></td>
</tr>

<tr>
<td><b>analytics/commented-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the open issues in the repository that have at least one comment</td>
</tr>

<tr>
<td><b>analytics/labeled-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the open issues in the repository that have at least one label</td>
</tr>

<tr>
<td><b>analytics/number-of-commented-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of commented open issues, i.e. issues with at least one comment, out of all open issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-labeled-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of labeled open issues, i.e. issues with at least one label, out of all open issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of tickets currently open in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-uncommented-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of uncommented open issues, i.e. issues with no comment, out of all open issues in the repository</td>
</tr>

<tr>
<td><b>analytics/number-of-unlabeled-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns the number of unlabeled open issues, i.e. issues with no label, out of all open issues in the repository</td>
</tr>

<tr>
<td><b>analytics/uncommented-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns all the open issues having no comment out of all open issues in the repository</td>
</tr>

<tr>
<td><b>analytics/unlabeled-open-issues/{login-name}/{repository-name}<b></td>
<td>GET</td>
<td>Returns all the open issues having no label out of all open issues in the repository</td>
</tr>

</table>
<b>*</b> Not implemented yet. 
<br></br>
<br></br>
<br></br>


<h1> About Assignees Recommendation </h1>

<table>
<tr>
<td>analytics/getRecommendation/{login-name}/{repository-name}</td>
<td>POST</td>
<td>Gets a list of user thought to be good candidates as assignees for the issue, in descend order of affinity with the issue</td>
</tr>
</table>