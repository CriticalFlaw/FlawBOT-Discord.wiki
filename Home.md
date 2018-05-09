_**Note:** Before proceeding, download and compile FlawBOT v1.1 or higher and add your API tokens to config.json_


For this guide, we'll be using **CentOS v7.4 x64** hosted on a [**DigitalOcean**](https://m.do.co/c/b25ab456e5bf) droplet. You may use other Linux-distros, hosting services and applications but while the process is similar, some steps may differ so do your own research.

**Log into your Linux droplet using [PuTTY](https://www.putty.org), and start by setting up a Microsoft Signature Key and adding Product Feed.** 

`sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc`

`sudo sh -c 'echo -e "[packages-microsoft-com-prod]\nname=packages-microsoft-com-prod \nbaseurl= https://packages.microsoft.com/yumrepos/microsoft-rhel7.3-prod\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/dotnetdev.repo'`

**Update the operating system, then install .NET dependencies and finally .NET itself.**

`sudo yum update`

`sudo yum install libunwind libicu`

`sudo yum install dotnet-sdk-2.1.101`

**Create a standard .NET console application**

`dotnet new console -o FlawBOT`

**Log into your server using [WinSCP](https://winscp.net/eng/download.php) and transfer the compiled FlawBOT source code from local to the remote Linux server, right into the newly created FlawBOT folder, overriding all the files. Return to the PuTTY session and input the following to start FlawBOT. There might be some dependency warning but everything should work just fine.**

`cd FlawBOT`

`dotnet run`

**There's no auto-restart if the bot crashes, create a bash script with the following code. Transfer the script to the root of the bot folder.**

`#!/bin/bash`

`while true; do dotnet run -c Release; sleep 5; done`


**Once the PuTTY session ends, all bot processes will end including the above script. To keep the session running, run the below code then hit Ctrl + A and Ctrl + D in immediate succession, you can then close PuTTY**

`sudo yum install screen`

`screen`

**Other screen commands are as follows:**
* `screen -r` - Reconnect to a running session
* `screen -D -r` - reconnect to an existing session, or create a new one if none exists
* `Hit Ctrl + A and C` - Create a new session inside of a running screen session
* `Hit Ctrl + A and Ctrl + A` - Switch from one screen session to another
* `Hit Ctrl + A and W` - List all open screen sessions



### References
* [**Get started with .NET in 10 minutes**](https://www.microsoft.com/net/learn/get-started/linux/centos) by Microsoft
* [**How keep my app running after close Putty?**](https://www.digitalocean.com/community/questions/how-keep-my-app-running-after-close-putty-f82aab17-ca84-46a0-8a39-3e25f1dd2d45) on DigitalOcean Forums