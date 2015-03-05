The Status code is used to identify the server response, code of API is as following:  
<table>
<tbody>
<tr><td><em><b>Status</b></em></td><td><em><b>Describe</b></em></td><td><em><b>Detail</b></em></td>
<tr><td>1</td><td>success</td><td>Request normal, successful return advertising messages</td>
<tr><td>-4</td><td>appid is incorrect</td><td>The appid parameter is not correct, which must be an integer</td>
<tr><td>-10</td><td>sign is incorrect</td><td>The sign parameter validation does not pass, which must be corresponding to the appid parameter</td>
<tr><td>-6</td><td>The status of the app is abnormal</td><td>The state of App or Site is abnormal, only app/site in running or pending state can obtain advertisement</td>
<tr><td>-1</td><td>no ads</td><td>No ads in this area</td>
</tbody>
</table>