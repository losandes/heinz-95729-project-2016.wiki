## Setting up the Node.js App

* Install [Node.js](https://nodejs.org/en/)
* Install [Git for Windows](https://git-for-windows.github.io/)
    * Choose the defaults EXCEPT: 
        * Choose to use a TrueType font in all Windows console
        * choose to "use Git from the Windows Command Prompt", otherwise the provision scripts will fail.
        * choose to use the Windows default console
* Run powershell as an Administrator (`Start`, type, "powershell", right-click, "run as administrator")
* Navigate to a directory where you want to clone the project (i.e. `D:`, `mkdir dev`, `cd dev`).
* Clone the repo: `git clone https://github.com/losandes/Heinz95729.git`
* Make sure your powershell execution policy allows running scripts
    * `$currentPolicy = Get-ExecutionPolicy`
    * `echo $currentPolicy`
    * `Set-ExecutionPolicy RemoteSigned`
    * When you're done with the rest of the steps in this tutorial, you can reset your execution policy (which is probably: restricted): `Set-ExecutionPolicy $currentPolicy`
* Navigate to the provision scripts: `cd Heinz95729\provision\windows`
* Review the `provision-*` scripts, and comment out any applications that you already have installed
* Execute the first provision script: `./provision-1`
* Run Powershell as Administrator
* Navigate to the directory where "provision-2.ps1" is
* Execute the second provision script: `./provision-2`
* Run Powershell as Administrator
* Execute the third provision script: `./provision-3`
* Install [Mongo Management Studio](http://www.litixsoft.de/english/download/)
* Open `cmder` from your start menu, and open 2 cmd tabs
* In the first one, type `mongod`, to start mongo
* In the second one, navigate to `[YOUR PATH HERE]\Heinz95729\node\build`
* Install the build dependencies: `npm install`
* Install the app dependencies: `grunt install`
* Seed the database: `grunt seed`
* Run the app: `grunt`
* In a browser, navigate to [http://localhost:3000/](http://localhost:3000/)

## Setting up the .NET App
These instructions assume you already setup the Node.js app, and that you chose to install Visual Studio.

* Download [couchbase 2.2.0 64 bit](http://packages.couchbase.com/releases/2.2.0/couchbase-server-community_2.2.0_x86_64.setup.exe) or [couchbase 2.2.0 32 bit](http://packages.couchbase.com/releases/2.2.0/couchbase-server-community_2.2.0_x86.setup.exe)
* Download [Java JVM](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (i.e. SE Development kit 8)
* Download [elasticsearch 1.0.1](https://www.elastic.co/downloads/past-releases/elasticsearch-1-0-1)
* Download the [elasticsearch couchbase plugin](http://packages.couchbase.com.s3.amazonaws.com/releases/elastic-search-adapter/1.3.0/elasticsearch-transport-couchbase-1.3.0.zip)
* Follow along with the video to install these packages

### Editing Your Hosts File
To follow along with the videos in this course, and to run the app in the same manner in which I do in the videos, you need make a change to your hosts file:
1. Navigate to `%windir%\System32\drivers\etc`
2. Copy the "hosts" file to your desktop
3. Open the "hosts" file on your desktop
4. Paste the following line at the bottom: `127.0.0.1 heinz95729.local`
5. Save
6. Copy the "hosts" file from your desktop back to `%windir%\System32\drivers\etc`
7. Provide administrator privileges to overwrite