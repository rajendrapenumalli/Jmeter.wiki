### Relative Path Setup In Jmeter:
* Following can be used in user defined variables section
* Always take Jmeter project residing folder path as project root
* Use **Function Dialog Helper** to test These expressions

### Script to Evaluate:
```
import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator}
```

1. #### BeanShell Way
${__BeanShell(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator},baseDir)}


2. #### Groovy Way
${__groovy(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator},baseDir)}
