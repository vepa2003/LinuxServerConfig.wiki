**Instal·lació i configuració del servei SSH**

**Pas 1**
Instal·lar OpenSSH amb sudo apt instalar ssh:

![image](https://user-images.githubusercontent.com/101897191/165990178-2136a93a-11ce-45e1-974d-99502a5d18d7.png)

**Pas 2**
Iniciar, reiniciar, aturar el servei SSH amb systemctl status sshd.service:

![image](https://user-images.githubusercontent.com/101897191/165990389-56b6e1a8-542e-4838-8589-5eecc992d845.png)

**Pas 3**
Canviar el port del servei SSH amb sudo nano /etc/ssh/sshd_config:

![image](https://user-images.githubusercontent.com/101897191/165990678-612fcb4c-dce8-4988-a1c0-f638f6b387c1.png)

**Pas 4**
Recargar el servei ja que hem cambiat el port amb systemctl reload sshd.service

![image](https://user-images.githubusercontent.com/101897191/165990947-592628e7-8811-4774-ae24-7db5ab802471.png)

![image](https://user-images.githubusercontent.com/101897191/165991284-f6ea1c88-5c04-41e3-be33-8355765489a6.png)

**Pas 5**
Iniciem la conexio amb ssh amb shh -p 8004 localhost. Ens fara una pregunta per tenir una conexio mes segura;

![image](https://user-images.githubusercontent.com/101897191/165996330-a2b779ea-d204-4232-8a55-51891b3a1ddc.png)

Despres tornem a executar la comanda i posem el posword nostre del usuari i ja hauriem acabat.
![image](https://user-images.githubusercontent.com/101897191/165996455-601e6628-e6a4-46bf-b7b2-2d4a7b2cfab7.png)



