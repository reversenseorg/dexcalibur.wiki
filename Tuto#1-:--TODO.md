
This tutorials is aimed at introduction to Dexcalibur. Future tutorials will covers specific features/uses cases.
During this tutorials we will discover how study an android application - WhatsApp in our case - using Dexcalibur.

## 1. Setup

I assume you have already installed and configured Dexcalibur following installation guide, you have already Frida installed on your desktop, and a comptible Frida server running on your device.

You are free to install WhatsApp or another application in order to follow next steps.



## 2. Start Dexcalibur and create a new project

To download, start and analyze the <target> application, type :
```
./dexcalibur  --app=com.whatsapp --port=8000 --pull
```

The aim of each parameters :
* **--app** is mandatory and specify the application package name to analyze.
* **--pull** is optional, if set Dexcalibur downloads the application package from the connected Device.
* **--port** is optional, the value is webserver port where GUI is available (here http://127.0.0.1:8000 ).

---

**Tips:**

*To be sure to conserve your setup, I greatly encourage you to move your dexcalibur configuration file out of Dexcalibur folder and to start Dexcalibur with --config params.*
```
./dexcalibur --app=com.whatsapp --config=$PWD/../config.js --port=8000 --pull
```

---


If you expects to analyze an application installed on a device, and never analyzed by Dexcalibur, you can use **--pull** parameter to order to Dexcalibur to download the application. 

 