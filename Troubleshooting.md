#Troubleshooting

##Could not find mphstart
Put the `mli/` Comsol live link folder on the Matlab path.

##Connection timed out: no further information
Open ports in the windows firewall.

##Java exception could not find comsol.prefs
Start local comsol server at least once to create comsol.prefs.

##User ... tried to connect, followed by disconnect
Use the username and password of the server (reset with: `comsolmphserver.exe -passwd reset`).

##Version check failed
Ensure same versions on client and server.