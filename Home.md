Welcome to the iOS-DeviceSupport wiki!

# Supported versions:

**iOS8**
* 8.0	2017/04/07
* 8.1	2017/04/07
* 8.2	2017/04/07
* 8.3	2017/04/07
* 8.4     2017/04/07

**iOS9**
* 9.0	2017/04/07
* 9.1	2017/04/07
* 9.2	2017/04/07
* 9.3	2017/04/07

**iOS10**
* 10.0 (14A345)	2017/04/07
* 10.0 2017/12/05
* 10.1 (14B72)	2017/04/07
* 10.1 2017/12/05
* 10.2 (14C92)	2017/04/07
* 10.2 2017/12/05
* 10.3 (14E269)	2017/04/07
* 10.3 2017/12/05

**iOS11**
* 11.0 2017/12/05
* 11.1 (15B87)	2017/12/05
* 11.1 2017/12/11
* 11.2 (15C107)	2017/12/11
* 11.2 2018/03/06
* 11.3 (15E5167d)	2018/01/30
* 11.3 (15E5201e)	2018/03/06
* 11.3 2018/04/09
* 11.4 (15F5037c)	2018/04/09
* 11.4 (15F5061c)	2018/07/29
* 11.4 (15F79)	2018/07/29
* 11.4 2018/06/07

**iOS12**
* 12.0 (16A5288q)	2018/06/07
* 12.0 (16A5308d)	2018/06/19
* 12.0 (16A5318d)	2018/06/29
* 12.0 (16A5327d)	2018/07/20
* 12.0 (16A5339e)	2018/07/31
* 12.0 (16A5354b)	2018/08/15
* 12.0 (16A366)	2018/09/18
* 12.1 (16B5059d)	2018/09/21


# Could not locate device support files

**ERROR MESSAGE:**
* Could not locate device support files
* Could not find Developer Disk Image

![](https://ighibli.github.io/2017/03/28/Could-not-locate-device-support-files/errorInfo.jpg)

**SOLUTION:**

* Open Finder
* Open the application folder
* Find the Xcode app inside
* Click on Xcode, right click -> show package contents
* Find the supported real machine test files in the following directory hierarchy:Contents -> Developer -> Platforms -> iPhoneOS.platform -> DeviceSupport(/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport)
* The above directory is the real version of iOS that Xcode supports real machine debugging, as shown below:
* Then copy the latest DeviceSupport file to this directory through other channels to debug with the latest iOS device.

![](https://ighibli.github.io/2017/03/28/Could-not-locate-device-support-files/support.jpg)

Is it very convenient, saving the trouble of updating Xcode. what? You can't find a new Device Support file! Ok, you can copy it out from your friend's latest Xcode, or download my share. 😜