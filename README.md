python3/gtk3 gui to quickly find and launch applications.
# app-select-antix
All file locations are mirrored in the appropiate directory files.
app-select.conf /usr/share/app-select/app-select.conf
app-select /usr/local/bin/app-select
app-select.desktop /usr/share/applications/app-select.desktop

<<<<<<< HEAD
There is an extra directory, /usr/lib/app-select/. This is for "plugin: files referenced in app-select.conf
This is to try and give some security from executing commands not authorized by the system administrator.
Otherwise you could add an entry in app-select.conf like

Happy Fun time|rm ~/ -r

"Plugins" in this directory 
- should be given permissions similar to 711 or 611. 
- can be linked files. EX: leafpad (ln -s /usr/bin/leafpad /usr/lib/app-select/plugins/leafpad)

The plugins directory itself should only be writable by root (755)
