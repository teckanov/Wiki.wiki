
* Télécharger la dernière version de Citrix Receiver  
[https://www.citrix.fr/downloads/citrix-receiver/linux/receiver-for-linux-latest.html](https://www.citrix.fr/downloads/citrix-receiver/linux/receiver-for-linux-latest.html)  
Debian Packages > Web Package > Receiver for Linux Web client (x86)
* Ouvrer un terminal  

`sudo dpkg -i icaclientWeb_*_i386`  
`sudo apt-get -f install`

1. 
* dans le fichier :  
`/opt/Citrix/ICAClient/config/All_Regions.ini`

* dans la section :  
`[Network\Proxy]`

* lignes à modifier :  
    ProxyType=Secure  
    ProxyHost=172.16.xxx.254  
    ProxyPort=3128  