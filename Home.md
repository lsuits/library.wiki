Welcome to the library wiki!

- Should I make logs for this mod? 
There was a log.php file from the mod/label codes I was using


- I’m not sure the function mod_library_cm_info_view(cm_info $cm) {
line 160 of lib.php
is really the best way of doing this. 


- access.php - just copied labels access.php since it’s very similar, however, label had a lot of DnD image capability so we could probably get rid of the RISK_XSS , maybe.


- in version.php
what the required moodle version be. 

- edit link doesn’t work right after first installed, but if you click on turn editing off, and turn editing back on can use Edit drop down again, same with label, which is why its weird. 