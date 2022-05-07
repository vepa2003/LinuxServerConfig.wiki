**Instal·lació i configuració del servei SAMBA**

**Pas 1**
Instalat samba amb sudo apt-get install samba smbfs

![image](https://user-images.githubusercontent.com/101897191/165998572-a44540f6-4be0-4c28-8962-0a41f6e5c67d.png)


**Pas 2**
Copiem l'arxiu de configuracio per si acas

![image](https://user-images.githubusercontent.com/101897191/166000058-b69b70a4-0b6a-4f1a-9f45-623b72fc8e2b.png)

**Pas 3**
Dins del fitxer de configuració afeigirem els parametres per crear l'accés amb usuari anònim a una carpeta de només lectura.

![image](https://user-images.githubusercontent.com/101897191/167181097-2d7e07d0-d0cf-4637-8300-960dde1e8a99.png)


Despres creem el directori publico i creem un arxiu dins

![image](https://user-images.githubusercontent.com/101897191/167180558-10e49971-83a1-4f1d-9274-a6c7aa536791.png)


**Pas 4**
Des del windows executem win+r i escribim //ip_maquina_linux i intentem editar el fixer
![image](https://user-images.githubusercontent.com/101897191/167181303-7ab3ae27-09e4-45b6-94b8-47fad3eba671.png)

**Pas 5**
Creem l'usuari public amb la seva contrasenya

![image](https://user-images.githubusercontent.com/101897191/167183107-1a695c02-f56f-4ee4-b833-7328f7e1ffbb.png)


**Pas 6**
Fem el mateix que el pas 3 cambian els parametres

![image](https://user-images.githubusercontent.com/101897191/167194124-36519858-1f9d-47ca-bbdd-5844c69d532d.png)


**Pas 7**
Des del windows executem win+r i escribim //ip_maquina_linux i intentem editar el fixer

![image](https://user-images.githubusercontent.com/101897191/167195382-1c7f3732-ef66-4375-af68-0063178a09a8.png)


![image](https://user-images.githubusercontent.com/101897191/167191425-6c055ccf-a0ba-4cef-8e8c-b0fce5e6f34a.png)

Editem el fitxer i el guardem


![image](https://user-images.githubusercontent.com/101897191/167193835-92f5da72-bd40-4719-a667-5927c524cbc9.png)


**Pas 8**
Tornem a fer com el pas 3 i pas 6 amb els nous parametres per una carpeta privada

![image](https://user-images.githubusercontent.com/101897191/167194642-52a207bb-0647-4e6e-b9ea-9854d1c3df8c.png)

**Pas 9**
Creem l'usuari roger per samba

![image](https://user-images.githubusercontent.com/101897191/167195186-3eb3bf7c-0248-43f4-8de8-025e1b26f7c1.png)


**Pas 10**
Cambiem el usuari administrador de la carpeta roger per l'usuari roger

![image](https://user-images.githubusercontent.com/101897191/167195243-9fa657dc-718a-4694-81eb-51f8b915f23a.png)

**Pas 11**
Intentem accedir (NO ENS HA DEIXAT)

![image](https://user-images.githubusercontent.com/101897191/167195888-f9ed9729-e92f-4294-80cd-a097735e1cc6.png)

Vista de les carpetes 

![image](https://user-images.githubusercontent.com/101897191/167195539-ef837762-97f1-407e-9ca4-8d79b862dbff.png)







