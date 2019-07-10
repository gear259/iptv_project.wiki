Welcome to the iptv_project wiki!


This is a fork of https://github.com/fastogt/iptv

The installation is two parts.  A backend script called 'iptv' and a front end administration panel called 'iptv_admin'

The server can be installed on a clean version of Ubuntu 18 on a VPS or Virtual Machine.

You must run scripts as root

Start your server from shell login directory `./iptv_project/iptv_admin/server.py`
for new channel output url add http://localhost:8000/master.m3u8
change 'localhost'to your public address

Make sure the following ports are opened to outside world:  4000, 5000, 6000, 7000, 8000, 6317 and port 8080 with caution (this is your admin port)

If you have used this script your key is stored as:

`cat iptv_project/license_key.txt`

or

`license_gen`

example: 285cb6fda1b869029e44d000daa9fe660daf674e6ca79842b2e54f727563bced



Common Issues include:

Not being able to connect and activate the server.  
This may be mongodb related? in server settings press green button to add provider to service.  CLick apply appears to do nothing.  Go back to dash and connect should now work.  THen press activate - enter you key. 


