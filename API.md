The anpr-github-metrics system define RESTful API that provide services to analyze issues on GitHub. The APIs are described below.
</br> </br>
<h1>Main API</h1>

<table>
<tr>
<td><h3>Service</h3></td><td><h3>Method</h3></td><td><h3>Description</h3></td>
</tr>

<tr>
<td>analytics/mean-first-response-time/{login-name}/{repository-name}</td>
<td>GET</td>
<td>The mean of first response time</td>
</tr>

<tr>
<td>analytics/first-response-time-distribution/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets the distribution of the intervals between a ticket's creation and the first response</td>
</tr>

<tr>
<td>analytics/mean-ticket-closing-time/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets the mean time between a ticket's creation and its closing </td>
</tr>

<tr>
<td>analytics/ticket-closing-time-distribution/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets the distribution of the intervals between a ticket creation and its closing</td>
</tr>

<tr>
<td>analytics/number-of-open-issues/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets the number of tickets currently open</td>
</tr>

<tr>
<td>analytics/open-issues-without-comment/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets all the issues having no comment</td>
</tr>

<tr>
<td>analytics/open-issues-without-label/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets all the issues having no label</td>
</tr>

<tr>
<td>analytics/closed-issues-without-comment/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets all the closed issues having no coment</td>
</tr>

<tr>
<td>analytics/fixed-issues-without-comment/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets all the fixed issues having no coment</td>
</tr>

<tr>
<td>analytics/time-to-last-commit/{login-name}/{repository-name}</td>
<td>GET</td>
<td>Gets a map of issues and the associated time from latest comment</td>
</tr>

</table>

</br></br>

<h1> About Assignees Recommendation </h1>

<table>
<tr>
<td>analytics/getRecommendation/{login-name}/{repository-name}</td>
<td>POST</td>
<td>Gets a list of user thought to be good candidates as assignees for the issue, in descend order of affinity with the issue</td>
</tr>
</table>