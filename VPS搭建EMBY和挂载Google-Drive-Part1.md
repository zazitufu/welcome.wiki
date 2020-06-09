1，安装emby
`ceshi`
wget https://github.com/MediaBrowser/Emby.Releases/releases/download/4.4.2.0/emby-server-deb_4.4.2.0_amd64.deb

dpkg -i emby-server-deb_4.4.2.0_amd64.deb

xxx.xxx.xxx.xxx:8096

如果你还是打不开那可能是因为端口未开放的缘故 Ubuntu系统下打开端口

iptables -F