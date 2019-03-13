# 1. Start 

Dexcalibur is mainly used as a web application, but can be integrated into a NodeJS script or used directly from the NodeJS terminal (with *quickstart.js*). This user guide is focus on the web app.

## 1.a Analyze an application installed on a device

**Actually the device should be rooted in order to perform hook, but a way to hook the application with non-rooted device will be available ASAP**

You should know the package name of the targeted application in order to start. If you don't know it, use the package manager. 

Start Dexcalibur, the **--pull** parameter order to dexcalibur to download the application APK file from the device  :
```
./dexcalibur --app=<my.example> --port=8080 --pull
``` 
  
When the message *Server started on : 8080* appears, open your browser and goto to *http://127.0.0.1:8080*.

## 1.b Analyze an application from an APK

TODO

# 2. Analyze

# 3. Generate and customize hooks

# 4. Scanners

# 5. Inspectors

# 6. API