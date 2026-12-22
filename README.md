# Nvidia setup.cfg  
When you are manually debloating an nvidia driver, you should also look into the setup.cfg file and remove 1) unnecessary locales and 2) every component you've removed from the files.  
The file listed is one that removes all locales but English, and removes all the components excluding Display.Driver and NVI2. (NVI2 is not a component, it's the installer!)  

For my OS; Promethean.
