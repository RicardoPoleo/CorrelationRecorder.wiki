In this section we will speak about the prerequisites to install the plugin in your JMeter and the process to do it so.

### Prerequisites

In order to use the Correlations Recorder Plugin you need to:

1. Install the [Plugin Manager](https://jmeter-plugins.org/wiki/PluginsManager/) in your JMeter folder (if you haven't already). To get a more detailed Installation Guide, please check [this article](https://www.blazemeter.com/blog/how-install-jmeter-plugins-manager/) 
1. (Optional, for Siebel CRM Recording) Set the `httpclient4.deflate_relax_mode` property on true in your user.properties. Setting this property will allow you to avoid any `Unexpected end of input stream` type of errors and you will be able to record in Siebel environments without any troubles.

Remember to save all property files and restart JMeter for those changes to be considered.

### Downloading and installing

After installing the JMeter Plugins Manager, the Correlation Recorder plugin will be available to automatically download and install it, to do so: 

- Open the JMeter Plugins Manager on JMeter
- Select the Available Plugins tab on JMeter Plugins Manager
- In the search field write Correlation Recorder, and then select the *bzm - Correlation Recorder* plugin’s checkbox
- Click the button Apply Changes and Restart JMeter