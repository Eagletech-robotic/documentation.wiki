C'est une carte qui contient un pont en H unique pour gérer des moteurs de 4.5 V à 37V en délivrant 2.1 A en continu.

https://www.pololu.com/product/4035

![image](https://github.com/Eagletech-robotic/documentation/assets/5514486/9d393f38-9441-4bfe-b275-ec6a7edcea60)

![image](https://github.com/Eagletech-robotic/documentation/assets/5514486/6cd4c193-c43f-41be-9b63-688b1ac60e7a)

On peut ajouter CS sur une pin pour avoir le courant utilisé par le moteur. C'est à mettre sur une entrée analogique.

La pin /Fault peut être connecté à une led + résistance à la place de la masse, pour indiquer une mise en protection.

On utilise la carte dans son mode le plus simple sans "coast" qui permet de mettre le robot en roue libre. 