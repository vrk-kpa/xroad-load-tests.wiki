Welcome to the xroad-load-tests wiki!# 

X Road load tests for Palveluväylä

Here are some details from scripts used for load testing Palveluväylä 
<br>

Parameter used on scripts. Update script according your environment
<br>
<table style="width:100%">
<tr>
<td>
${host}
</td> 
<td>
host
</td>
<td> 
Host of web service (server name.xxx)
</td>
</tr>
<tr>
<td>
${loopcount}
</td>
<td>
loopcount
</td>
<td>
How many times test is run
</td>
</tr>
<tr>
<td>
${portno}
</td>
<td>
portno
</td>
<td>
Port of service (80, 8080 etc.)
</td>
</tr>
<tr>
<td>
${rampup}
</td>
<td>
rampup
</td>
<td>
Ramp up users
</td>
</tr>
<tr>
<td>
${threads}
</td>
<td>
threads
</td>
<td>
How many treats will be run
</td>
</tr>
<tr>
<td>
${MemberName}
</td>
<td>
MemberName
</td>
<td>
Customer ID ()
</td>
</tr>
<tr>
<td>
${MemberClass}
</td>
<td>
MemberClass
</td>
<td>
CustomerClass (GOV, ORG etc..)
</td>
</tr>
<tr>
<td>
${MemberCode}
</td>
<td>
MemberCode
</td>
<td>
CustomerCode	(123456-7 ....) can be found from security server config
</td>
</tr>
<tr>
<td>
${Subsystemcode_client}
</td>
<td>
Subsystemcode_client
</td>
<td>
Subsystemcode - client
</td>
</tr>
<tr>
<td>
${Subsystemcode_service}
</td>
<td>
Subsystemcode_service
</td>
<td>
Subsystemcode - service
</td>
</tr>
<tr>
<td>
${path}
</td>
<td>
path
</td>
<td>
End path of the servername (test-service-0.0.1/Endpoint)
</td>
</tr>
<tr>
<td>
${Instance}
</td>
<td>
Instance
</td>
<td>
X Road Instance
</td>
</tr>
<tr>
<td>
${timer}
</td>
<td>
timer
</td>
<td>
timer
</td>
</tr>
<tr>
<td>
${timeout}
</td>
<td>
timeout
</td>
<td>
Timeout value
</td>
</tr>
<tr>
<td>
${loadsoftoken}
</td>
<td>
loadsoftoken
</td>
<td>
Loadosofia token used for uploading test results
</td>
</tr>
</table>
<br>
Tests were run using test service https://github.com/petkivim/x-road-test-service. 
<br>
