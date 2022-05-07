**Instal·lació i configuració del servei MYSQL**

**Pas 1**
Anem a instal·lar MySQL amb l'ordre sudo apt install mysql-server

![image](https://user-images.githubusercontent.com/101897191/165139702-e7632e30-26de-47ce-87e2-e6b3ce683f2a.png)

**Pas 2**
Comprovarem l'estat de MySQL amb sudo systemctl status mysql

![image](https://user-images.githubusercontent.com/101897191/165139877-f633bad8-08af-42ad-9712-2d551632a6b7.png)

**Pas 3**
Després d'això és moment d'assegurar la instal·lació de MySQL, per defecte quan s'instal·la MySQL alguns dels seus paràmetres són insegurs, per corregir això executarem sudo mysql_secure_installation. Ens fara una pregunta, em de posar y o Y

![image](https://user-images.githubusercontent.com/101897191/165140188-5170c322-0b8a-466c-b580-1d6568f1c897.png)

**Pas 4 **
Aqui si no volem cambiar la contrasenya del mysql posem n sino s

![image](https://user-images.githubusercontent.com/101897191/165141107-a677a615-0f9e-4c32-a7f2-a4a9d662215d.png)

**Pas 5**
Ens fara unes preguntes sobre la seguretat del mysql, es recomanable posar si a tot fins acabar que ens sortira que ho hem acabat

![image](https://user-images.githubusercontent.com/101897191/165141319-f0e8d6c9-79b4-4c0c-bfd1-5d87ee2228f5.png)

**Pas 6**
Finalment accedire a MySQL amb la següent ordre sudo mysql

![image](https://user-images.githubusercontent.com/101897191/165141749-edc26915-ebf0-4bfb-bff1-37df430716e0.png)

**Pas 7**
Anem a cambiar el port del mysql, per fer aixo anem a /etc/mysql/mysql.conf.d i fem un nano del arxiu mysqld.cnf i cambiem el port

![image](https://user-images.githubusercontent.com/101897191/165143301-fd2c9ad1-f3b2-40dc-b316-e0a261525e8c.png)


