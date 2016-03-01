<b>Welcome to the xroad-load-tests wiki!# 

X Road load tests for Palveluväylä</b>
<br>
<br>
Here are some details from scripts used for load testing Palveluväylä: 
<br>
- Palveluvayla_mix_23_2_localhost.jmx
<br>
Script used for running test to test service without Palveluväylä
<br>
<br>
- Palveluvayla_mix_02_02_linux_Highrange.jmx
<br>
Load test for defined hardware 
<br>
<br>
- Palveluvayla_mix_02_02_linux_Mediumrange.jmx
<br>
Load test for defined hardware
<br>
<br>
- Palveluvayla_mix_02_02_linux_Lowrange.jmx
<br>
Load test for defined hardware
<br>
<br>

- Testisuunnitelma_parametered_tuotanto_02_02.jmx
<br>
Load test with testcases defined in test plan
<br>
<br>
- Testplan_parametered_percents_18_02.jmx
<br>
Load test modified to run load together from defined testcases
<br>
<br>
- Testisuunnitelma_parametered_tuotanto_100_Users_24_02.jmx
<br>
Another test where are used 100 users on every testcase
<br>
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
CustomerCode	(123456-7 ....) can be found from security server config that your using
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
<br>
Sample request from test service - more details from this can be found from test service git page (link above) 
<br> 
```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:xrd="http://x-road.eu/xsd/xroad.xsd">
    <SOAP-ENV:Header>
        <xrd:client id:objectType="SUBSYSTEM">			// instance sending request
            <id:xRoadInstance>FI-DEV</id:xRoadInstance>		// ${Instance}
            <id:memberClass>GOV</id:memberClass>		// ${MemberClass}
            <id:memberCode>123456-7</id:memberCode>		// ${MemberCode} ${MemberCode_1} might also needed
            <id:subsystemCode>TestClient</id:subsystemCode>	// ${Subsystemcode_client}
        </xrd:client>
        <xrd:service id:objectType="SERVICE">			// instance responding
            <id:xRoadInstance>FI-DEV</id:xRoadInstance>		// ${Instance} (FI-DEV, FI-TEST etc.)
            <id:memberClass>GOV</id:memberClass>		// ${MemberClass} (GOV, ORG etc)
            <id:memberCode>0245437-2</id:memberCode>	        // ${MemberCode} ${MemberCode_2} might be needed
            <id:subsystemCode>TestService</id:subsystemCode>	// ${Subsystemcode_service}     
            <id:serviceCode>testService</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </xrd:service>
        <xrd:userId>test</xrd:userId>
        <xrd:id>ID11234</xrd:id>
        <xrd:protocolVersion>4.0</xrd:protocolVersion>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <ns1:testService xmlns:ns1="http://test.x-road.fi/producer">
            <ns1:request>
                <ns1:responseBodySize>25</ns1:responseBodySize>			// responce Body size
                <ns1:responseAttachmentSize>0</ns1:responseAttachmentSize>	// responce Attachment size
            </ns1:request>
        </ns1:testService>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```