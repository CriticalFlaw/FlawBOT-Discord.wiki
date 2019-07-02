1. Install a Ubuntu 16.04 DigitalOcean Droplet
2. Open [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) and connect to Ubuntu using the Droplet IP
3. Log into Ubuntu using DigitalOcean root and password
4. Change the password (automatically prompted)
5. Run the deployment scripts found below
6. Connect to FlawBOT via [WinSCP](https://winscp.net/eng/download.php) and copy over the config.json file

#### Installing Prerequisites
> sudo apt-get install software-properties-common apt-transport-https -y

> sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ xenial main" > /etc/apt/sources.list.d/dotnetdev.list'

> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 417A0893

> sudo apt update

> sudo apt upgrade -y

> sudo apt dist-upgrade -y

> sudo apt install git -y

> sudo apt install dotnet-dev-1.0.0-preview2.1-003177 -y

> sudo apt install libopus0 opus-tools libopus-dev libsodium-dev ffmpeg tmux -y

> sudo apt install mono-complete -y

#### Downloading FlawBOT
> git clone -b master --recursive --depth 1 https://github.com/CriticalFlaw/FlawBOT.git

#### Downloading Dependencies
> dotnet restore

#### Building FlawBOT
> cd FlawBOT/FlawBOT

> dotnet build --configuration Debug 1>/dev/null 2>&1

#### Starting FlawBOT
> cd FlawBOT/FlawBOT

> dotnet run --configuration Debug