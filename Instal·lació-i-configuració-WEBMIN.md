**Pas 1**
Instal·lem els paquets necessaris amb apt install software-properties-common apt-transport-https wget
![pas1](https://user-images.githubusercontent.com/101897191/165137461-34678860-c5c0-45e8-890e-a02b9ea1e03e.jpg)

**Pas 2**
Importem i afegim la clau del Webmin amb wget -q http: //www.webmin.com/jcameron-key.asc -O- | sudo apt-key add - i despres add-apt-repository "deb [arch=amd64] http: //download.webmin.com/download/repository sarge contrib"
![image](https://user-images.githubusercontent.com/101897191/165137769-caef4727-4b96-4d0d-a7db-1fc34788d18f.png)

**Pas 3**
Instal·lem Webmin executant apt install webmin

![image](https://user-images.githubusercontent.com/101897191/165138136-dcd9b34f-bddf-4c11-9b6d-8ba503fe56d5.png)

**Pas 4**
Configurem el tallafocs amb ufw allow 10000/tcp

![image](https://user-images.githubusercontent.com/101897191/165138637-caecea31-2a0e-40ff-b04b-553a9f0bc1e1.png)

**Pas 5**
Accedim a Webmin, obrim la URL següent des del navegador web: https://nostra_ip:10000

![image](https://user-images.githubusercontent.com/101897191/165138976-c17822b8-ced6-4428-843d-5451305cd78b.png)

**Pas 6**
Poasem l'usuari i la contrasenya del usuari root de la maquina per accedir
![image](https://user-images.githubusercontent.com/101897191/165139160-51d67c04-1af5-47a7-816f-fd5a5a593e81.png)

**Pas 7**
Anem a cambiar el port del servei per aixo anem a editar el següent arxiu /etc/webmin/miniserv.conf, on cambiem el port a la linea que diu listen.

![image](https://user-images.githubusercontent.com/101897191/165146819-54cb0fac-5522-4475-bc85-20d0286a9f79.png)

**Pas 8**
Obrim webmin amb el nostre navegador i accedim a Webmin i  seleccionem Configuració de Webmin.

![image](https://user-images.githubusercontent.com/101897191/165144745-98b3cc3f-4b6d-43f3-8a57-1d12b58dc05c.png)


Clic a Port i adreces un cop aqui canviem el port 10000 “listen on port”, i desar.

![image](https://user-images.githubusercontent.com/101897191/165144979-6c4e4ec2-b246-4389-a9d1-8bcad898f5e8.png)

Reiniciem servei amb systemctl restart webmin i entrem. Si no reiniciem el servei no funcionara.

