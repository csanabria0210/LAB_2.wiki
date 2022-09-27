Welcome to the LAB_2 wiki!
1. video explicativo del desarrollo del laboratorio.
https://unisabanaedu-my.sharepoint.com/:v:/g/personal/andreslato_unisabana_edu_co/EbmDNx-17r1PoTwkIyTUncEB0OX64VJWb1DrC6scrwWUPg
2.PASOS :  
- Se armo la topologia dada y el cableado estructurado, en este caso la topologia es de tipo arbol y se utilizaron; cables de cobre trenzado, 4 racks, 7 patch pannels , 3 switch adicionales a los dos que estaban en el archivo previamente instalado, de nombre Unisabana, un router, 19 computadores, 19 copper wall mount.
- Para mejorar la imagen de la sala de redes se gestionaron los cables y se hizo bend Point.
- se configuraron los switches y los routers utilizando los comandos dados en clase:

<img width="530" alt="Captura de Pantalla 2022-09-26 a la(s) 8 53 01 p m" src="https://user-images.githubusercontent.com/72806691/192412821-1dfc2e4f-5bf7-48ba-9c0a-2e2851eff06f.png">

-Para la creación de las  VLANs primero se debe apagar las interfaces en los rangos en los cuales no se utilizará y asignarles “no shutdown” a las que si son necesarias. 

Después se procede a  encender la Vlan nativa con el comando “switchport trunk native vlan 99”, después se crean las VLANs dándoles los nombres requeridos para el laboratorio, los cuales son: para la VLAN 30 **tecnología**, Para la VLAN 15 **marketing** y para la VLAN 10 es **tesorería**, se les da a cada una un rango de interfaces y se les asigna una IP con la máscara de subred. correspondiente, para estar seguro de que las VLANs fueron creadas y asignadas correctamente se puede utilizar el comando ”Show vlan brief” y con este comando podemos rectificar que todo quedo bien,  y con esto ya estarían creadas y configuradas correctamente las VLANs
<img width="1163" alt="Captura de Pantalla 2022-09-26 a la(s) 8 49 47 p m" src="https://user-images.githubusercontent.com/72806691/192413034-51fd96ad-707a-4a3a-8d01-df29112a1b86.png">

- siguiendo con las configuraciones básicas, se procede a realizar la del router y sub interfaces
<img width="725" alt="Captura de Pantalla 2022-09-26 a la(s) 9 03 25 p m" src="https://user-images.githubusercontent.com/72806691/192414445-f1f6e8f4-d325-4ba8-957e-5c199f324017.png">
- también se procuro hacer la configuración "remota" o "telnet": primero conectando los cables de los computadores a los switches, con cable de consola y después de hacer los procedimientos necesarios. Obtener una conexión remota y segura.
- finalmente se verifica el protocolo STP establecido con el comando "show spanning-tree" e identificamos los puertos raíz y los designados.

-las IP se asignaron de forma estática a cada pc dependiendo de las instrucciones dadas después de la parte de topología y cableado
-anexos de verificación:

 1. <img width="344" alt="Captura de Pantalla 2022-09-26 a la(s) 9 12 12 p m" src="https://user-images.githubusercontent.com/72806691/192415489-c4ac9bc2-20ad-4ee9-8ffc-4ac01faf1c23.png">
.
 2. <img width="346" alt="Captura de Pantalla 2022-09-26 a la(s) 9 12 02 p m" src="https://user-images.githubusercontent.com/72806691/192415504-7c15323b-23ca-4f95-8a98-e5241d1da5ba.png">

.
 3. <img width="611" alt="Captura de Pantalla 2022-09-26 a la(s) 9 18 19 p m" src="https://user-images.githubusercontent.com/72806691/192416240-021f5b56-4229-4817-9455-516c2d094580.png">
4. <img width="600" alt="Captura de Pantalla 2022-09-26 a la(s) 9 19 58 p m" src="https://user-images.githubusercontent.com/72806691/192416406-a6bb7b8d-dcb2-4914-82b4-bb6a45a960f7.png">

5. <img width="400" alt="Captura de Pantalla 2022-09-26 a la(s) 9 22 10 p m" src="https://user-images.githubusercontent.com/72806691/192416702-83908924-5063-4f96-83ca-3e5fc6403386.png">

8.1<img width="389" alt="Captura de Pantalla 2022-09-26 a la(s) 9 25 36 p m" src="https://user-images.githubusercontent.com/72806691/192417132-6ef261cd-e963-404a-a7ca-cde9373e79f4.png">
8.2
<img width="570" alt="Captura de Pantalla 2022-09-26 a la(s) 9 27 27 p m" src="https://user-images.githubusercontent.com/72806691/192417487-03ab1136-b614-4f32-b2f6-92f20f0b49f9.png">

9. 
<img width="360" alt="Captura de Pantalla 2022-09-26 a la(s) 9 27 50 p m" src="https://user-images.githubusercontent.com/72806691/192417452-f084527b-f356-4b7c-9323-4ef2736f0c23.png">



LA CONTRASEÑA PARA TODO ES : **Cisco**

● Juan M. Aranda. Cisco Switch - Basic configuration. Slides. Disponible en OneNote.

● Networking Essentials. Module Group 5. Disponible en su netacad.

● 1.1.4packet-tracer-create-realistic-structured-cablinginthe-physical-workspaceand-cabling-devices-ina-rack 




