* Install rsync from the repo: `sudo eopkg it rsync`
* Download vs code Linux deb version from Microsoft 
* Unzip the deb into some folder
* You get
** _control.tar.gz_
** _data.tar.gz_
* Create a folder data
* Unzip data tarball into data
** You get folder _usr_ 
* Merge _usr_ into _/usr_
** `rsync -abviuzP src/ dest/`
* Delete the installation folder 
* You now have a starter in your menu

