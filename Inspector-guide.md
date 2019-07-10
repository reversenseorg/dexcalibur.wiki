
An inspector is a pluggable piece of the Dexcalibur engine. It is designed to perform additionnal analysis, to listen events emitted by others components, to hook methods and to treat intercepted data. 

Optionally, an Inspector can extends the GUI by adding new view.

## 0. Why do i develop an inspector ? 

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
 

## 2. Declaring an inspector

All inspectors contained into the folder /inspectors/ are loaded when Dexcalibur start. 
The code block below is the minimal amont of source code required in order to declare a new inspector.

```
const HOOK = require("../../src/HookManager.js");
const API = require("../../src/Inspector.js");

var IssueInspector = new API.Inspector({
    hookSet: new HOOK.HookSet({
        id: "IssueObserver",
        name: "Issue observer",
        description: "Track and save security exception and device logs"
    })
});

module.exports = IssueInspector;
```

The first step is to create a new instance of Inspector class and its hookset. The field **id** is mandatory and it is the unique identifier of the inspector into Dexcalibur. The fields **name** and **description** are only used in order to give more information about the inspector to your users. 

## 3. Add a graphical user interface


## 3. Distribute