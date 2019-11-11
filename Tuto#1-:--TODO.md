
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

If you encounter shell errors when ./dexcalibur starts, then check shebang (```#!``` symbol) at begin of ./dexcalibur file. The node binary path can be false.

Now, Dexcalibur should print some logs into your terminal looking like:
```
[INFO]  Given configuration file loaded
[INFO] [HookManager:refreshScanner] New scanner added : Deobfuscater
<... omitted ...>
[INFO] [Inspector::injectContext][FrontController] saver registered !
[INFO] 

███████╗ ███████╗██╗  ██╗ ██████╗ █████╗ ██╗     ██╗██████╗ ██╗   ██╗██████╗
██╔═══██╗██╔════╝╚██╗██╔╝██╔════╝██╔══██╗██║     ██║██╔══██╗██║   ██║██╔══██╗
██║   ██║█████╗   ╚███╔╝ ██║     ███████║██║     ██║██████╔╝██║   ██║██████╔╝
██║   ██║██╔══╝   ██╔██╗ ██║     ██╔══██║██║     ██║██╔══██╗██║   ██║██╔══██╗
███████╔╝███████╗██╔╝ ██╗╚██████╗██║  ██║███████╗██║██████╔╝╚██████╔╝██║  ██║
╚══════╝ ╚══════╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝╚══════╝╚═╝╚═════╝  ╚═════╝ ╚═╝  ╚═╝
 v0.6                                                          by @FrenchYeti 
╔════════════════════════════════════════════════════════════════════════════╗
║ How to use ?                                                               ║
║ > const Dexcalibur = require('./src/Project.js')                           ║
║ > var project = new Dexcalibur('com.example.test')                         ║
║ > project.useAPI('android:7.0.0').fullscan()                               ║
║ > project.find.method('name:loadLibrary')                                  ║
║                                                                            ║
║ Read *.help() ! =)                                                         ║
╚════════════════════════════════════════════════════════════════════════════╝

[*] Working directory : /Users/salade/Tools/dxc/workspace/com.whatsapp
[INFO] Scanning platform android:7.0.0
[*] Smali analyzing done.
---------------------------------------
[*] 3683 classes analyzed. 

[*] Start object mapping ...
------------------------------------------
[INFO] DB size : 3683
[INFO] 200/3683 Classes mapped (android.app.usage.UsageStatsManager)
<... omitted ...>
[INFO] 3683/3683 Classes mapped (org.xmlpull.v1.sax2.Driver)
[*] 35556 methods indexed
[*] 16380 fields indexed
[*] 130193 instructions indexed
[*] 33921 method calls mapped
[*] 2713 field calls mapped

[INFO] Scanning default path : /Users/salade/Tools/dxc/workspace/com.whatsapp/dex
[*] Smali analyzing done.
---------------------------------------
[*] 12195 classes analyzed. 

[*] Start object mapping ...
------------------------------------------
[INFO] DB size : 15887
[INFO] 200/12195 Classes mapped (b.a.a.a.a$a)
[INFO] 400/12195 Classes mapped (c.a.f.U$a)
[INFO] 600/12195 Classes mapped (c.f.c.d)
[INFO] 800/12195 Classes mapped (c.j.a.u)
[INFO] 1000/12195 Classes mapped (c.t.aa)
[INFO] 1200/12195 Classes mapped (com.google.android.material.floatingactionbutton.FloatingActionButton)
[INFO] 1400/12195 Classes mapped (com.whatsapp.Conversation)
[INFO] 1600/12195 Classes mapped (com.whatsapp.MessageDetailsActivity$c)
[INFO] 1800/12195 Classes mapped (com.whatsapp.WebImagePicker$a)
[INFO] 2000/12195 Classes mapped (com.whatsapp.jobqueue.job.SendRetryReceiptJob)
[INFO] 2200/12195 Classes mapped (com.whatsapp.status.playback.fragment.StatusPlaybackFragment)
[INFO] 2400/12195 Classes mapped (d.c.a.c$j)
[INFO] 2600/12195 Classes mapped (d.d.a.a.b.s)
[INFO] 2800/12195 Classes mapped (d.e.a.b.c.a)
<... omitted ...>
[INFO] 12000/12195 Classes mapped (g.a.a.f)
[INFO] 12195/12195 Classes mapped (pl.droidsonroids.gif.GifInfoHandle)
[*] 89598 methods indexed
[*] 59772 fields indexed
[*] 1470828 instructions indexed
[*] 362028 method calls mapped
[*] 256091 field calls mapped
[*] 6319 files analyzed
[*] 0 files analyzed
[INFO] [INSPECTOR][TASK] Trying to restore previous data of DynLoaderInspector ... 
[PROBE][HOOK SET] Add :  android.os.Parcelable$ClassLoaderCreator.createFromParcel(<android.os.Parcel><java.lang.ClassLoader>)<java.lang.Object>
<... omitted ...>
[INTERCEPT][HOOK SET] Add :  java.lang.Runtime.loadLibrary(<java.lang.String>)<void>
```  



 