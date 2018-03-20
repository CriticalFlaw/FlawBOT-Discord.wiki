_**Note:** Before proceeding, download and compile FlawBOT v1.1 or higher and added your API tokens to config.json_


For this tutorial, we'll be using **CentOS v7.4 x64** hosted on a [**DigitalOcean**](https://m.do.co/c/b25ab456e5bf) droplet. You may use other Linux-distros and hosting services, including Debian on a Raspberry Pi. The process is similar but differs in some parts so do your own research if you choose to go down a different path.

1. Once you've logged into your Linux OS, start by registering a Microsoft signature key and adding a Microsoft Product feed. 

`sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc`

`sudo sh -c 'echo -e "[packages-microsoft-com-prod]\nname=packages-microsoft-com-prod \nbaseurl= https://packages.microsoft.com/yumrepos/microsoft-rhel7.3-prod\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/dotnetdev.repo'`

2. Update the operating system, install .NET dependencies and then .NET itself:

`sudo yum update`

`sudo yum install libunwind libicu`

`sudo yum install dotnet-sdk-2.1.101`

3. Create a standard .NET console application

`dotnet new console -o FlawBOT`
`cd FlawBOT`

4. Log into your server using [WinSCP](https://winscp.net/eng/download.php) and transfer the compiled FlawBOT source code from local to the remote Linux server, into the newly created FlawBOT folder, overriding all the files.

5. Back in the Linux command prompt, input the following to start FlawBOT, there might be some dependency warning but everything should work just fine.

`dotnet run`

### References
* [**Get started with .NET in 10 minutes**](https://www.microsoft.com/net/learn/get-started/linux/centos) by Microsoft