La base roulante est la base du robot. Elle est constituée :
- de 2 roues + des roues folles ou bille
- équipée de capteur de rotation des moteurs (codeuses)
- de carte driver de moteur
- d'une carte électronique avec compteur

Elle fournis les services suivant au robot :
- ordre de commande de déplacement en vitesse (et surtout pas en position absolue)
- retour d'information courante (vitesse, capteur tof,...)

Il y a plusieurs niveaux de finition :
- commande PWM V1-V2 et V1+V2 directement
- + l'asservissement utilisant les roues codeuses
- + l'asservissement utilisant les capteurs de la carte (accelero, gyro, magneto)

Niveau architecture, on a un seul thread à 100 hz ou plus bas. (250khz ?)
- lecture des capteurs (compteurs, ...)
- traitement (pid,...)
- écriture des effecteurs (contrôle des PWM, des IO)
 - fréquence 50khz
 - 

API hardware à 2 connecteur possible l'arduino et le PMOD
- arduino (ARD)
 - PWM : PA7 PA2 PA15 PB1 PB4 PB0
 - counter : PA7 PA2 PA15 PB1 PB4 PA3 PB0
 - pwm moteur PA2 PA15 : tim2
