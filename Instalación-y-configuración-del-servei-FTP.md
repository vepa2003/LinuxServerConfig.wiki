Instalación y configuración del servei FTP

Pas 1
Descarregar el servei amb sudo apt-get install vsftpd

![image](https://user-images.githubusercontent.com/101897191/166288665-ec3c0489-ef30-4286-9025-7809cef8d0d8.png)

Pas 2
Fem un nano del arxiu /etc/vsftpd.conf per cambiar el port i permetre l'acces anonim

![image](https://user-images.githubusercontent.com/101897191/166289306-f611ed34-6233-4e7d-aef8-a622a6e5a143.png)

Pas 3
Fem un nano del arxiu /etc/proftpd/proftpd.conf per cambiar el port 

![image](https://user-images.githubusercontent.com/101897191/166292262-87021d15-b0e2-493d-a25b-42c899b9e1c5.png)

Pas 4
Crear usuari public

![image](https://user-images.githubusercontent.com/101897191/166290181-5785c130-10a2-4ac8-954d-b3be56d06d4f.png)

Pas 5
Instalar filezilla 

![image](https://user-images.githubusercontent.com/101897191/166290448-5f4539cc-bdcc-49d2-b085-881a34d933c1.png)

Pas 6
Obrim filezilla i posem l'ip del servidor, usuari i contrasenya

![image](https://user-images.githubusercontent.com/101897191/166296310-4bbb0845-7685-4a40-a573-4c51d482c1a6.png)

Ens hem connectat amb l'usuari public creat "usupublic"
