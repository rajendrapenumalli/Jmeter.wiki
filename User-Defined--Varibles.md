### User Defined  Varibles
![User Defined variables](https://github.com/rajendrapenumalli/Jmeter/blob/master/UserDefinedvariavles.png)

### Overriding selective user defined variables from CLI
$ jmeter -n -t testcases/Test.jmx -l log.jtl -Jhost=google.co.in -Jport=443 -Jprotocol=http

### Overriding all properties with external file
![ThreadGroupPropertiesParameterisation](https://github.com/rajendrapenumalli/Jmeter/blob/master/ThreadGroupPropertiesParameterisation.png)

* create test.properties file
```
noThreads=10
rampUp=20
lCount=10
```
$ jmeter -n -t testcases/Test.jmx -l log.jtl -p test.properties