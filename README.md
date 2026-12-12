To remove the padlock on browser.nova.enabled and toggle it freely in about:config, you can use Firefox's AutoConfig feature: 

Download the file named autoconfig.js.

Save it to C:\Program Files\Mozilla Firefox\defaults\pref\

Download mozilla.cfg

Save it to: C:\Program Files\Mozilla Firefox\


Restart Firefox and change the value

Close all Firefox windows completely and reopen the browser. 

The padlock icon will be gone and the toggle button (⇄) will appear on the right. 

Double-click it to set it to false, then restart Firefox one final time to restore the classic UI. 

(Tip: If you prefer to lock it permanently to false instead, use lockPref("browser.nova.enabled", false); in mozilla.cfg.)ű


thnx reddit u/votoavox
