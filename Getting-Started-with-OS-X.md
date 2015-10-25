> Only the node.js track is supported on OS X. If you want to run the .NET code, you'll need to follow the instructions for setting up Windows, too. Consider using a virtual machine for your .NET environment.

* In your terminal, navigate to a directory where you want to clone the project (i.e. `cd ~/documents/`, `mkdir dev`, `cd dev`).
* Clone the repo: `git clone https://github.com/losandes/Heinz95729.git`
* Navigate to the osx provisioning: `cd /provision/osx`
* Review the `provision.sh` script, and comment out any applications that you already have installed
* Execute the provision script: `sh provision-osx.sh`
* When that's complete, run mongo: `mongod`
* In a new tab, navigate to the build directory: `cd ../../node/build`
* Install the build dependencies: `npm install`
* Install the app dependencies: `grunt install`
* Seed the database: `grunt seed`
* Run the app: `grunt`
* In a browser, navigate to [http://localhost:3000/](http://localhost:3000/)

## Edit Your Hosts File
If you would like to navigate to the app without using a port, you can add an alias to your hosts file.

1. Open Finder
2. Press cmd+shift+g
3. Go to `/etc`
4. Copy the "hosts" file to your desktop
5. Open the "hosts" file on your desktop
6. Paste the following line at the bottom: `127.0.0.1 heinz95729.local`
7. Save
8. Copy the "hosts" file from your desktop back to `/etc`
9. Provide administrator privileges to overwrite

## Optional Installs
* [Github Desktop](https://desktop.github.com/)