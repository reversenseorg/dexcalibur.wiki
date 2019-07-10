# Inspector

An inspector is a pluggable piece of the Dexcalibur engine. It is designed to perform additionnal analysis, to listen events emitted by others components, to hook methods and to treat intercepted data. 

Optionally, an Inspector can extends the GUI by adding new view.

## 0. Why 

Dexcalibur can help you to extend Dexcalibur by:
* Add built-in hook using or not the Dexcalibur search engines
* Add listener of events which are emitted by other inspectors  
* Add custom post-treatment when a hook is trigged (for exemple ELF parsing)
* Extend GUI (for exemple, in order to dump keystore content intercepted or show http(s) communications) 
* Add a function called before or after each application start
* and so

A partial list of existing - listenable - events are listed here : TODO

## 1. Skeleton

Each inspector must be inside separate folder and the inspector filename must be named "inspector.js". 

```
dexcalibur/
    inspectors/
-------> MyInspector/
            inspector.js 
            service/ 
                main.js
            web/
                main.html
```
  
The main file is "inspector.js" where the Inspector is declared. The folders */service/* and */web/* are optional, and should be used only if you expect to add a GUI to your inspector.

If your inspector has a GUI, the user will be able to display it by clicking the "show" button, else there is not this button. The picture below shows the "Data classifier" inspector has not GUI, but the "Bytecode cleaner" has one. 

![List of inspector and "show" button](https://raw.githubusercontent.com/FrenchYeti/dexcalibur-doc/master/pictures/inspector_howto_show.png)

 
## 2. Add a graphical user interface


## 3. Distribute