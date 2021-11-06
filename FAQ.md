# Can't find the plugin in the menu
## Windows
See also https://github.com/iamscottxu/obs-rtspserver/issues/1.

Please download and install the VC++ runtime. https://www.microsoft.com/en-US/download/details.aspx?id=48145# 

## Ubuntu
This plugin depends on Qt 5.12 version.

If the operating system is Ubuntu 18.04 or lower, you cannot install Qt 5.12 from the default source. Install Qt using the PPA source:
```Bash
sudo add-apt-repository ppa:beineri/opt-qt-5.12.0-bionic
sudo apt-get update
sudo apt-get install qt514-meta-minimal -y
echo "export LD_LIBRARY_PATH=/opt/qt512/lib/" | sudo tee -a /etc/profile
source profile
```
However, we recommend to upgrade the operating system to the latest version.