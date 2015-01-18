# Overview

I started first adapting AutoPy and then AutoIt tools for WebDriver, using the old Appium server Python implementation. So I decided to give that a try for Sikuli via Jython using same common base. What's in this repo is the current state of my attempt. Almost there, but haven't gotten a basic working server just yet compared to AutoIt and AutoPy. I'm taking a break and will look into this again when I have time and feel like it.

It would be nice if others in the community can take up where I left off and complete/patch up the server to get it operational. I would really love to see a working SikuliDriverServer.

Alternatively, I'm also thinking of attempting this when I have time, which one could also do is implement SikuliDriverServer in pure Java to avoid dealing with the Jython mess. But this will be a bigger effort (I think) in gutting out the existing Java server implementation and retrofitting the internal logic to call Sikuli Java APIs. You can take the existing Java server component of these projects below for that task:

* [[ios-driver|https://github.com/ios-driver/ios-driver]]
* [[Selenium project's server JAR|https://github.com/SeleniumHQ/selenium]]

If/when I attempt this with some code in progress, it will be hosted on this same repo under a different folder for the Java implementation.

Also, unit testing wise and sample code wise, outside of Java/Jython/Python specifics, the code used to demo AutoPyDriverServer should in most cases be useable for SikuliDriverServer, and those same files are already here in the repo.

# To get server to be at least started up

* [[You need to install Bottle module for Jython|http://stackoverflow.com/questions/6787015/how-can-i-install-various-python-libraries-in-jython]]. For me, I just cheated and copied over the Bottle files under "Lib/site-packages" from Python to Jython on Windows. Couldn't get the SO posted method working right.

* To reference Sikuli JARs for Jython before starting up the server. I attempted with Sikuli 1.0.1 (sikuli-java.jar), adding that to classpath manually in command prompt on windows beforehand, then run Jython to start the server script

* If using Jython 2.5.3, you'll need [[Jyson library|https://aholzner.wordpress.com/2010/07/31/using-json-from-jython/]] for parsing JSON. And uncomment out the code references to that in the server file. Although I went with Jython 2.7b3 since I didn't want to rework my Python "with" statements since 2.5.3 didn't support that.