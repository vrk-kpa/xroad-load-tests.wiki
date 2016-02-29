Welcome to the xroad-load-tests wiki!# 

XRoad load tests

Here are some details from scripts used for load testing Palveluvayla <br>
|${host} | host | Host of web service (server name.xxx)|
|${loopcount}|loopcount|How many times test is run|
|${portno}|portno|Port of service (80, 8080 etc.)|
|${rampup}|rampup|Ramp up users|
|${threads}|threads|How many treats will be run|
|${MemberName}|MemberName|Customer ID ()|
|${MemberClass}|MemberClass|CustomerClass (GOV, ORG etc..)|
|${MemberCode}|MemberCode|CustomerCode	(123456-7 ....) can be found from security server config|
|${Subsystemcode_client}|Subsystemcode_client|Subsystemcode - client|
|${Subsystemcode_service}|Subsystemcode_service|Subsystemcode - service|
|${path}|path|End path of the servername (test-service-0.0.1/Endpoint)|
|${Instance}|Instance|X Road Instance|
|${timer}|timer|timer|
|${timeout}|timeout|Timeout value|
|${loadsoftoken}|loadsoftoken|Loadosofia token used for uploading test results|

Test were run using testservice https://github.com/petkivim/x-road-test-service. 
