1. Install [Node.js](https://nodejs.org/en/)
2. Install [Git for Windows](https://git-for-windows.github.io/)
    * Choose the defaults EXCEPT: 
        * Choose to use a TrueType font in all Windows console
        * choose to "use Git from the Windows Command Prompt", otherwise the provision scripts will fail.
        * choose to use the Windows default console
1. In a console/powershell, navigate to a directory where you want to clone the project (i.e. `D:\`, `mkdir dev`, `cd dev`).
2. Clone the repo: `git clone https://github.com/losandes/Heinz95729.git`
3. Navigate to `/build/provision/windows`
4. Review the `provision-*` scripts, and comment out any applications that you already have installed
5. Run powershell as an Administrator (`Start`, type, "powershell", right-click, "run as administrator")
6. Make sure your powershell execution policy allows running scripts
      (a) Run Powershell as Administrator
      (b) > $currentPolicy = Get-ExecutionPolicy
      (c) > Set-ExecutionPolicy RemoteSigned
      (d) When you're done, you can reset your execution policy (which is probably: restricted)
      (e) Set-ExecutionPolicy $currentPolicy
7. Run Powershell as Administrator
8. Navigate to the directory where "provision-1.ps1" is
9. > ./provision-1
10. Run Powershell as Administrator
11. Navigate to the directory where "provision-2.ps1" is
12. > ./provision-2
13. Answer Y(es) to install the default dnvm runtime
12. > ./provision-3
13. Navigate to `/build`: `cd ../../`
14. Install the build dependencies: `npm install`
15. Run the app: `grunt`