I had a problem with displaying videos with dark scenes. The default gamma of the desktop would make most of the dark scenes show very little detail. By manually boosting the gamma from the default of 1.0 to 1.3, the video dark scenes would be more viewable. But then going to other tasks, the gamma was too high. So I wrote this utility to allow me to set up a desktop launcher which would switch between the gamma settings with a click of the mouse.

After placing the **switch_gamma.py** script in an appropriate directory (like ~/bin), try the **switch_gamma.py** script in a terminal window. It will output debug messages if all is not in proper order. 

After everything checks out via the terminal, you can use **pyinstaller** to compile the python script into an executable.

Update: added a third gamma setting. Gamma will switch 1.0 to 1.3 to 1.5 and then back to 1.0