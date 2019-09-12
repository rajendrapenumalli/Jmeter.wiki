### User Defined  Varibles
![User Defined variables](https://github.com/rajendrapenumalli/Jmeter/blob/master/UserDefinedvariavles.png)

### Overriding selective user defined variables from CLI
$ jmeter -n -t testcases/Test.jmx -l log.jtl -Jhost=google.co.in -Jport=443 -Jprotocol=http

### Overriding all properties using a file
$ jmeter -n -t testcases/Test.jmx -l log.jtl -q