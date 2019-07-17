#!/bin/bash

echo "This script installs jmeter, plugin manager and specified plugins on Present  Working Directory"

JMETER_VERSION=apache-jmeter-5.1.1
JMETER_HOME=${PWD}/$JMETER_VERSION
CMDRUNNER_VERSION=2.0
PLUGINMGR_VERSION=0.19
PLUGIN_FOR_STEPUP_THREAD
		
curl -O https://archive.apache.org/dist/jmeter/binaries/$JMETER_VERSION.tgz \
  && tar -xvf $JMETER_VERSION.tgz \
  && rm $JMETER_VERSION.tgz \
  && rm -rf $JMETER_VERSION/docs $JMETER_VERSION/printable_docs \
  && cd $JMETER_HOME/lib \
  && curl -O http://search.maven.org/remotecontent?filepath=kg/apc/cmdrunner/$CMDRUNNER_VERSION/cmdrunner-$CMDRUNNER_VERSION.jar \
  && cd $JMETER_HOME/lib/ext \
  && curl -O http://search.maven.org/remotecontent?filepath=kg/apc/jmeter-plugins-manager/$PLUGINMGR_VERSION/jmeter-plugins-manager-$PLUGINMGR_VERSION.jar \
  && java -cp jmeter-plugins-manager-$PLUGINMGR_VERSION.jar org.jmeterplugins.repository.PluginManagerCMDInstaller \
  && ${JMETER_HOME}/bin/PluginsManagerCMD.sh install  jpgc-casutg
  
  

echo "Stepping TheadGroup Documentation:  https://jmeter-plugins.org/?search=jpgc-casutg "