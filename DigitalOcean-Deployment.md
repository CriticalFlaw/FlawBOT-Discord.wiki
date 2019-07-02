1. Install a Ubuntu 18.04 DigitalOcean Droplet
2. Open [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and connect to Ubuntu using the Droplet IP
3. Log into Ubuntu using DigitalOcean root and password
4. Change the password (automatically prompted)
5. Run the deployment scripts found below
6. Connect to FlawBOT via [WinSCP](https://winscp.net/eng/download.php) and copy the config.json file

`wget -q https://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb`
`sudo dpkg -i packages-microsoft-prod.deb`

`sudo dpkg --purge packages-microsoft-prod && sudo dpkg -i packages-microsoft-prod.deb`

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install dotnet-sdk-2.2`

`git clone https://github.com/CriticalFlaw/FlawBOT.git`

`cd FlawBOT/src/FlawBOT`

`dotnet restore`

`dotnet build --configuration Release`

`dotnet run --configuration Release`