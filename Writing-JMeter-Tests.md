# Writing JMeter Tests
This page will serve as a set of instructions for writing jmeter tests.

## Methods
There are three main methods for writing Jmeter tests. Each has their strengths and weaknesses.
* GUI - Tests can be assembled / written through use of the Jmeter graphical user interface.
* Text - Tests can be written manually in an editor, typically via jmx, xml, or csv file formats.
* Proxy - Using an http proxy, web traffic can be directed to and recorded by Jmeter.

## Setup
Setup requires the following two steps:
* Installation of JMeter application
* Configuration of HTTP Proxy (optional)

### Install JMeter
As of this writing, the current version of JMeter is 3.2.

#### Methods
The application can be installed via one of the following methods:
* Package manager
* PPA / Repo
* Manual installation

##### Using a package manager
This method installs a very old (v2.13) version and as such is not recommended.
Execute the following command: `sudo apt install jmeter`

##### PPA / Repo
No PPA is currently available for installing JMeter.

##### Manual
1. `wget -c http://apache.mirrors.tds.net//jmeter/binaries/apache-jmeter-3.2.tgz -P /tmp`
1. `cd /opt`
1. `tar -xvzf /tmp/apache-jmeter-3.2.tgz`
1. As the root user (trying `sudo` will fail) add dash menu item for JMeter (debian based OSes only):

```bash
cat > /usr/share/applications/jmeter.desktop <<EOF
[Desktop Entry]
Name=JMeter
Exec=/opt/apache-jmeter-3.2/bin/jmeter
Icon=/opt/apache-jmeter-3.2/docs/images/jmeter_square.png
Terminal=false
Type=Application
MimeType=x-scheme-handler/jmeter;
EOF
```

### Configure HTTP Proxy (optional)
In order to make use of the Proxy method of recording web traffic through Jmeter, a web proxy must be configured either through a web browser or potentially through a web browser plugin such as [FoxyProxy](https://getfoxyproxy.org/).

#### Ensure an Independent Session
To ensure that web traffic intended for Jmeter does not prevent normal web traffic, a few different options are available. Whatever method used here is where the http proxy should be enabled.
* Use a different browser
* Use an Incognito / Private window
* Log in to your browser as a different user

#### Ensure Traffic Redirection
* Configure the browser's http proxy
	* Chromium - This can be accomplished through [chrome://settings](chrome://settings), under `Advanced`, then `Open proxy settings`. (Chromium tends to borrow from system settings). No further details will be listed here.
	* Firefox - This can be accomplished through [about:preferences#advanced](about:preferences#advanced), then `Connection Settings`. Switch from `Use system proxy settings` to `Manual proxy configuration` and fill in as appropriate. 
* Use a plugin to set an http proxy
	* FoxyProxy Basic - This is the method that will be the focus of this documentation resource, as it provides an easy method for switching between proxy settings.
		* [Chromium](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-service-with-chrome-and-without-the-foxyproxy-extension/)
		* [Firefox](https://help.getfoxyproxy.org/index.php/knowledge-base/proxy-firefox-no-extension/)
		* [Safari](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-services-with-safari/)
		* [Internet Explorer](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-services-with-internet-explorer/)
		* [Microsoft Edge](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-services-with-microsoft-edge/)
		* [Opera](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-services-with-opera-browser/)
		* [Vivaldi](https://help.getfoxyproxy.org/index.php/knowledge-base/how-to-use-your-proxy-services-with-vivaldi/)
	* Configure FoxyProxy
		* Once installed, click the `FoxyProxy` plugin icon then select `Options`.
		* Click the default proxy (only one listed), then click `Edit Selection`.
		* Within the `Host or IP Address` field, enter "localhost".
		* Within the `Port` field, enter "8888" (or your desired port number).

## Writing Sample Test Plans
In this document, we'll create a sample test to illustrate basic capture, handling user authentication, and uploading files.

### Writing a Basic Test plan
1. Right click `Test Plan`.
1. Go to `Add` -> `Threads (Users)` -> Select the `Thread Group` entry.
1. Right click `Thread Group`.
1. Go to `Add` -> `Config Element` -> `HTTP Request Defaults`.
1. In the right hand window pane (labeled "HTTP Request Defaults"), find the text field labeled `Server Name or IP:` and enter "scholarsphere.psu.edu".
1. Right click `Thread Group`.
1. Go to `Add` -> `Logic Controller` -> Select the `Recording Controller` entry.
1. Right click `WorkBench`.
1. Go to `Add` -> `Non-Test Elements` -> Select the `HTTP(S) Test Script Recorder` entry.
1. In the right hand window pane (labeled "HTTP(S) Test Script Recorder"), within the `Global Settings` -> `Port:` field, ensure that the number is the same as used when setting up your browser's http proxy.
1. In the same window pane, within the `Target Controller` field, ensure that the `Test Plan > Thread Group` option is selected.
1. In the same window pane, click the large `Start` button.
1. When the `Root CA certificate` warning appears, click the button labeled `ok`.
1. Within the web browser configured with the jmeter proxy, click the `FoxyProxy` plugin icon and select "Use Proxy Default for all URLs" (this turns the proxy on).
1. Use your proxied browser to navigate to "scholarsphere.psu.edu".
1. At this point, you may need to hit instruct your browser to proceed to the specified url despite potential security issues. This is due to the site using https rather than http.
1. Within Jmeter's right hand window pane, click the `stop` button.
1. Save the test plan. For our purposes, let's save it as "scholarsphere-1.jmx" within JMeter's working directory: `/opt/apache-jmeter-3.2/scholarsphere-1.jmx`.

### Replaying the Basic Test Plan
1. In the JMeter toolbar (located at the top of the window), click the `New` button or click `File` -> `New` to ensure that any previous test plan data is cleared.
1. In the JMeter toolbar, click the `Open` button or click `File` -> `Open` and select the previously saved `/opt/apache-jmeter-3.2/scholarsphere-1.jmx` test plan.
1. If the menu appears that asks "Do you wish to save before clearing the test plan?", select `No`.
1. (Optional) Ensure that the `Thread Group` item is selected, then select the `Expand All` button. This displays all steps in the test plan.
1. In the JMeter toolbar, click the `Start` button. The `Start` button will become grey while the `Stop` button becomes red. The play is complete when the buttons revert to their original colors.

### Adding WebAccess User Authentication
1. Add JMeter \*.crt file to your web browser.
	1. Chromium / Chrome
		1. Open `chrome://settings/certificates`
		1. Click the `Authorities` tab
		1. Click `IMPORT`
		1. Browse to your jmeter's bin directory (`/opt/apache-jmeter-3.2/bin`).
		1. Select `ApacheJMeterTemporaryRootCA.crt`
		1. Click `Open`
		1. Check `Trust this certificate for identifying websites`
		1. Click `OK` - This creates an entry titled "org-_ DO NOT INSTALL unless this is your certificate (JMeter root CA)"
		1. If you receive the message `Certificate Authority Import Error`, you will need to clear out the old cert (they only last 7 days by default).
			1. Open `chrome://settings/certificates`
			1. Click the down arrow next to "org-_ DO NOT INSTALL unless this is your certificate (JMeter root CA)"
			1. Click the "hamburger menu"
			1. Select `Delete`
			1. Click `OK`
			1. Re-add the certificate through the above instructions.
	1. [ please contribute instructions for other browsers ]
1. 

### Adding File Uploads

# Resources
* https://www.guru99.com/how-to-use-jmeter-for-http-proxy-server-testing.html
* http://jmeter.apache.org/usermanual/component_reference.html#HTTP%28S%29_Test_Script_Recorder
