#Как добавить пользователя

`adduser newUser`

#Как предоставлять привилегии пользователя sudo

`gpasswd -a newUser sudo`

#Установка пакетов

`dpkg -i PakeT.deb` ##  https://debian-handbook.info/browse/ru-RU/stable/sect.manipulating-packages-with-dpkg.html

#Install Webmin

`sudo nano /etc/apt/sources.list`     ## Now press Ctrl-W then Ctrl-V to navigate. Save the file by pressing Ctrl-X, then y, RETURN.

`deb http://download.webmin.com/download/repository sarge contrib`

`deb http://webmin.mirror.somersettechsolutions.co.uk/repository sarge contrib`

`wget -q http://www.webmin.com/jcameron-key.asc -O- | sudo apt-key add -`

`sudo apt-get update`

`sudo apt-get install webmin`

How to restart Webmin
`# /etc/init.d/webmin restart`


## ROCKHOPPER
`tar zxvf rockhopper-0.2.b1-021.tgz`   ## распаковать
cd rockhopper-0.2.b1-021             ## перейти в папку
sudo ./install.sh                    ## запустить установку
ip addr s dev eth0                   ## узанть айпи сервера
rockhopper web-mng -mng_address 111.222.333.123:32501 - заменить стандартный на внешний
sudo systemctl restart rockhopper - перезагрузить