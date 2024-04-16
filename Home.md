# Configure moodle-tool_aiconnect with ollama

As admin user go to 

``admin/settings.php?section=httpsecurity``

Remove this from **cURL blocked hosts list**

192.168.0.0/16

Assuming your ollama is not listening on port 80, add its port to 
**cURL allowed ports list**

e.g. 
11434

# Moodle Plugins that use Large Langage Models such as ChatGPT

This is an attempt to create a list, the quality of the plugins may vary widely

###  https://github.com/marcusgreen/moodle-tool_aiconnect

### https://github.com/marcusgreen/moodle-qtype_aitext

### https://github.com/enovation/moodle-local_ai_connector

* https://moodle.org/plugins/local_ai_connector


### https://github.com/yedidiaklein/moodle-local_aiquestions

* https://moodle.org/plugins/local_aiquestions

### https://github.com/praxisdigital/assignsubmission_pxaiwriter


### https://github.com/praxisdigital/mod_smartlink

### https://github.com/developerck/moodle-atto_aic
* https://moodle.org/plugins/atto_aic

