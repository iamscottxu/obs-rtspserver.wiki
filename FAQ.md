# Can't find the plugin in the menu
## Windows
See also https://github.com/iamscottxu/obs-rtspserver/issues/1.

Please download and install the VC++ runtime. https://www.microsoft.com/en-US/download/details.aspx?id=48145# 

## Ubuntu
插件需要Qt 5.12版本才能正常加载。

如果你使用的是Ubuntu 18.04或更低版本，你无法通过默认软件包源安装Qt 5.12版本，但是可以使用PPA源安装：
```Bash
sudo add-apt-repository ppa:beineri/opt-qt-5.12.0-bionic
sudo apt-get update
sudo apt-get install qt514-meta-minimal -y
echo "export LD_LIBRARY_PATH=/opt/qt512/lib/" | sudo tee -a /etc/profile
source profile
```