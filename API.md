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
<td><b>analytics/times-from-last-comment/{login-name}/{repository-name}<b></td>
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

<tr>
<td><b>analytics/unlabeled-closed-issues/{login-name}/{repository-name}<b></td>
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
<td><b>recommentations/get-users-for-issue/{login-name}/{repository-name}/{issue-number}</b></td>
<td>POST</td>
<td>Gets a list of recommended users for the given issue</td>
</tr>
</table>

<br></br>
<br></br>
<br></br>

# Request params and response body
An <b><i>Issue</i></b> is a json object as follow:<br>
<table bgcolor="Yellow">
<tr>
<td>
<b>"issue"</b>: {<br>
&emsp;&emsp;"number": <i>int</i>&emsp;// The number of the issue in the repository<br>
&emsp;&emsp;"title": <i>String</i><br>
&emsp;&emsp;"body": <i>String</i><br>
&emsp;&emsp;"created_at": <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;&emsp;"closing_at": <i>long</i>&emsp;//Unix time, in milliseconds. <b>Note:</b> may be undefined.<br>
&emsp;&emsp;"closed": <i>boolean</i><br>
&emsp;&emsp;"fixed": <i>boolean</i><br>
&emsp;&emsp;"duplicated": <i>boolean</i><br>
&emsp;&emsp;"invalid": <i>boolean</i><br>
&emsp;&emsp;"locked": <i>boolean</i><br>
&emsp;&emsp;"author": {<br>
&emsp;&emsp;&emsp;"login": <i>String</i><br>
&emsp;&emsp;&emsp;"url": <i>String</i><br>
&emsp;&emsp;}<br>
&emsp;&emsp;"respository": {<br>
&emsp;&emsp;&emsp;"name": <i>String</i><br>
&emsp;&emsp;&emsp;"url": <i>String</i>&emsp;//<b>Note:</b> Can be undefined.<br>
&emsp;&emsp;}<br>
&emsp;&emsp;"comments": [<br>
&emsp;&emsp;&emsp;{<br>
&emsp;&emsp;&emsp;&emsp;"author": {<br>
&emsp;&emsp;&emsp;&emsp;&emsp;"login": <i>String</i><br>
&emsp;&emsp;&emsp;&emsp;&emsp;"url": <i>String</i><br>
&emsp;&emsp;&emsp;&emsp;}<br>
&emsp;&emsp;&emsp;&emsp;"body": <i>String</i><br>
&emsp;&emsp;&emsp;&emsp;"creted_at": <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;&emsp;&emsp;&emsp;"updated_at": <i>long</i>&emsp;//Unix time, in milliseconds. <b>Note:</b> may be undefined<br>
&emsp;&emsp;&emsp;&emsp;"issue_number": <i>int</i><br>
&emsp;&emsp;&emsp;&emsp;"url": <i>String</i><br>
&emsp;&emsp;&emsp;},<br>
&emsp;&emsp;&emsp;{...}<br>
&emsp;&emsp;]<br>
&emsp;&emsp;"labels": [<i>String, ..., String</i>]<br>
}
</td>
</tr>
</table>

<br></br>
An <b><i>AssigneesRecommendation</i></b> is a json object as follow:<br>
<table bgcolor="Yellow">
<tr>
<td>
{<br>
&emsp;&emsp;<b>"user"</b>: {<br>
&emsp;&emsp;&emsp;&emsp;"login": <i>String</i><br>
&emsp;&emsp;&emsp;&emsp;"url": <i>String</i><br>
&emsp;&emsp;}<br>
&emsp;&emsp;<b>"rank"</b>: <i>int</i> &emsp;&emsp;// The recommendation score. The higher, the better.<br>
}
</td>
</tr>
</table>


<br></br>
<br></br>
<h2> General Issues
<table>
<thead>
<tr><th colspan="2">analytics/average-first-response-time/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>int</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2">analytics/average-first-response-time/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2">analytics/average-time-from-last-comment/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/first-response-time-distribution/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>json array<br>
[<br>
&emsp;{<br>
&emsp;&emsp;<b>"issue"</b>: <i>Issue</i>,<br>
&emsp;&emsp;<b>"response_time"</b>: <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;}<br>
]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/times-from-last-comment/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>json array<br>
[<br>
&emsp;{<br>
&emsp;&emsp;<b>"issue"</b>: <i>Issue</i>,<br>
&emsp;&emsp;<b>"time_from_last_comment"</b>: <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;}<br>
]
</td></tr>
</tbody>
</table>

<br></br>
<br></br>
<h2> Closed Issues </h2>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/average-closing-time/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/commented-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/closing-time-distribution/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>json array<br>
[<br>
&emsp;{<br>
&emsp;&emsp;<b>"issue"</b>: <i>Issue</i>,<br>
&emsp;&emsp;<b>"closing_time"</b>: <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;}<br>
]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/labeled-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-commented-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-labeled-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-uncommented-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-unlabeled-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/uncommented-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/unlabeled-closed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<br></br>
<br></br>
<h2> Fixed Issues </h2>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/average-fixing-time/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/commented-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/fixing-time-distribution/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>json array<br>
[<br>
&emsp;{<br>
&emsp;&emsp;<b>"issue"</b>: <i>Issue</i>,<br>
&emsp;&emsp;<b>"fixing_time"</b>: <i>long</i>&emsp;//Unix time, in milliseconds<br>
&emsp;}<br>
]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/labeled-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-commented-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-labeled-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-uncommented-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-unlabeled-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/uncommented-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/unlabeled-fixed-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<br></br>
<br></br>
<h2> OpenIssues </h2>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/commented-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/labeled-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-commented-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-labeled-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-uncommented-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/number-of-unlabeled-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>long</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/uncommented-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<table>
<thead>
<tr><th colspan="2" align="left">analytics/unlabeled-open-issues/{login-name}/{repository-name}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>Issue</i> ]
</td></tr>
</tbody>
</table>

<br></br>
<br></br>
<h2> Recommendations</h2>

<table>
<thead>
<tr><th colspan="2" align="left">recommendations/get-users-for-issue/{login-name}/{repository-name}/{issue-number}</th></tr>
</thead>
<tbody>
<tr><td><i>Parameters</i></td><td><b>login-name</b>: user's Github login name.<br>
<b>repository-name</b>: a repository associated to the login-name.<br>
<b>issue-number</b>: the number of an open issue for which an assignees recommendation is needed.<br></td></tr>
<tr><td><i>Return</i></td><td>[ <i>AssigneesRecommendation</i> ]
</td></tr>
</tbody>
</table>