### JSONParsing Using Groovy

##### JsonSlurper
```
JsonSlurper is a class that parses JSON text

import groovy.json.JsonSlurper;

def jsonSlurper = new JsonSlurper();
def object = jsonSlurper.parseText('{ "name": "Rajendra Prasad" }');
assert !(object .isEmpty())
assert object instanceof Map;
assert object.name == 'John Doe';

```

Refer: 
* https://github.com/rajendrapenumalli/All-About-JSON/wiki/3.-JSON-Parsing--With-Groovy