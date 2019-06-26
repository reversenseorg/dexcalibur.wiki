Latest news can be found here.

## 26 Jun. 2019 - Improvements : fields setter/getter

The views and queries involving cross references have been improved. The information is more accessible. 

When you search where a given symbol is referenced, if this symbol is a field, you can see if the instruction referencing this field sets or gets the value. 

[Results of searching where a given symbol is referenced](!https://raw.githubusercontent.com/FrenchYeti/dexcalibur-doc/master/pictures/find_call_setget_field.png)   

## 25 Jun. 2019 - Dexcalibur dockerfile improvements

I patch a long term issue : frida cli was not installed -_-"
The PATH env variable is now more complete, so you don't need to know the absolute path of ADB or Frida tools.

Theorically, the docker images contain the same major version of frida and node-frida, so there is probably lesser issue than a fresh install of Dexcalibur with an existing frida cli/server setup.
    

## 23 Jun. 2019 - New inspector : Issue Inspector

Actually, this inspector catch the call to the SecurityException constructor and tags resulting logs as "Error". It is usefull in order to catch permission issue without use "adb logcat".



  