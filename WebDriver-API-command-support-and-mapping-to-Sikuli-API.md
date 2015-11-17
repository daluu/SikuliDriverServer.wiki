# Desired Capabilities

These are capabilities that SikuliDriverServer supports.

Standard WebDriver Desired Capabilities

* **takesScreenshot** = true

Custom Desired Capabilities specific to SikuliDriverServer

* **imageRecognitionSimiliarityValue** = a double/floating point value that indicates similarity or tolerance in precision of image recognition. See Sikuli documentation for details. By default is set at 0.7, and value is between 0 and 1, with 1 being an exact match. Values toward zero have less precision in image recognition and can return false positives. Recommended range is 0.7 to 1.

* **defaultImageFolder** = defines image folder used by SikuliDriverServer when performing element lookup by name. Defaults to image subfolder within SikuliDriverServer directory (if starting server relative to that location).

* **defaultElementImageMapConfigFile** = the mapping config file that defines element ID mapping to actual image file location when performing element lookup by ID. Defaults to the config file in SikuliDriverServer directory (if starting server relative to that location).

# Element Location Strategy

Sikuli manipulates against images as PNGs. As such, the translation to element lookup becomes:

**Find Element By ID**

ID is arbitrarily defined by you the user in a config file of key/value pairs. Key is ID, value is (absolute) path to PNG image that defines the element.

The config file looks like this (a typical INI/CFG file):

    [Element Mapping]
    2btn=C:\\pathTo\\calc_2_btn.png
    3btn=/pathTo/calc_3_btn.png
    4tbn=\\server\shareName\pathTo\calc_4_btn.png

The *Element Mapping* section header is required. Use whatever file path convention is applicable to your platform (Windows, Linux/Mac). By default, the config file used will be *element_image_map* under SikuliDriverServer directory. The actual file used is configurable from command line at server startup as well as via Desired Capabilities when establishing a session with WebDriver client.

Example: driver.findElement(By.id("2btn")).click();

**Find Element By Name**

Name will be the filename of the PNG file used to define the element. Do not include path to the file, just filename. The absolute path is composed from the image folder path used by SikuliDriverServer appended with the (file) name supplied by WebDriver client. The image folder path is configurable from command line at server startup as well as via Desired Capabilities when establishing a session with WebDriver client. By default, the image folder used will be the subfolder within SikuliDriverServer directory.

Example: driver.findElement(By.name("calc_2_btn.png")).click();

**Find Element By XPath**

Instead of actual XPath, we use the "path" terminology of this find by method. So the value of this lookup method defines the absolute path to the PNG image that defines the element. No path checking is performed. If path is incorrect, you'll end up getting an exception.

Example: driver.findElement(By.xpath("C:\\\\Temp\\\\demo1.png")).click();

Example: driver.findElement(By.xpath("/pathTo/demo2.png")).click();

**Other find element strategies**

The other strategies have no mapped equivalent for SikuliDriverServer. Attempting to use them will return an exception. 

I am however contemplating using one of the unused strategies to allow passing a base 64 encoded string of a PNG image as the find by value to find the element. The server will decode the string to image and try to find that image. But that's for future enhancement if to be implemented.

# Supported/available WebDriver API/commands

Only the commands shown here are supported. Invoking any other command will return exception. These commands interface to the Sikuli API classes/modules.

* **Setting implicit wait timeout** - as Sikuli deals with timeout in seconds, fractional millisecond values will be discarded. The server will take the given implicit wait timeout divided by 1000 and use the result, discarding the remainder. And if the value is less than 1000, no timeout is used by the server even though you specified one.

* **Execute Script** - allows you to execute a Sikuli script file, for things you can't handle with just the WebDriver API mapping. Beware that this may block WebDriver execution until the script completes. **NOTE:** the path to the Sikuli script file is associated to the host/machine/node that Sikuli(DriverServer) is run against, not the host/node/client that is executing the WebDriver client commands (to SikuliDriverServer). Making the wrong assumption will cause a failure executing script as it can't be found by Sikuli(DriverServer).

* **Taking screenshot** - of entire dekstop, intended for single monitor desktop, unaccounted for multiple monitor screens.

* **WebElement.click**
* **WebElement.sendKeys** - only supports plain text for now, doesn't handle modifier keys
* **WebElement.location** - returns x,y coordinates of element on desktop screen
* **WebElement.size** - returns width & height of element
* **WebElement.isDisplayed()** - returns indicator whether element exists or is displayed on screen
* **WebElement.getText()** - gets text within the element. Experimental feature (using Sikuli Region.text()), may not work well. Check Sikuli discussion forum/bugs list to be sure.
* **driver.getPageSource()** - gets text on the screen. Experimental feature (using Sikuli Region.text()), may not work well. Check Sikuli discussion forum/bugs list to be sure.

Mouse operations supported via JSONWireProtocol methods and Actions API:

* drag & drop
* mouse up
* mouse down
* mouse move to element
* mouse move to element with offset
* mouse move to offset (relative to mouse location)
* right mouse click
* mouse click
* double click

# Limitations in WebDriver API implementation

To be documented. I haven't gotten the SikuliDriverServer (Jython implementation) working properly yet. So this is just a spec documentation on the Sikuli to WebDriver mapping.