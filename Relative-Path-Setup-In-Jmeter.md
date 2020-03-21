### Relative Path Setup In Jmeter:
* Following can be usedin user defined variables section
* Always take Jmeter project residing folder path as project root

1. #### BeanShell Way
${__BeanShell(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator,)}<FILENAME HERE>

2. #### Groovy Way
${__groovy(import org.apache.jmeter.services.FileServer; FileServer.getFileServer().getBaseDir();)}${__BeanShell(File.separator,)}<FILENAME HERE>
