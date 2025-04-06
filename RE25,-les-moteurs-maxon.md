Il s'agit du type de moteur de la plateforme. 

* On utilise la version 24V/1.5A du RE25.
* avec un réducteur PLG32 88856 01106 de reduction de 36 
* et des codeuses HED_5540 A02 (500 impulsions par tour).

On a donc 18 000 impulsions par tour de roue minimum (x1 ou x4 selon la configuration du compteur quadratic du STM32, on est en x4 de base).
* on a donc 72 000 impulsions par tour de roue.
* La roue fait 6.6 cm rayon
* L'entraxe est de 33 cm 

Avec un delta_t de 6 ms, on a 1100 impulsions à chaque lecture (mesure sur la machine).

`V = D/t

t = 0.006 s

`D = 2 *Pi *r`

`D = (impulsion / (impulsion_par_tour)) * (2*Pi) * rayon_roue`

`rayon_roue = 0.065 m`

`D = (1100 / 72000) * 2 * Pi * 0.065`

`D = .006236 m`

`V = 1.03939 m/s`



![image](https://github.com/Eagletech-robotic/documentation/assets/5514486/de96469d-894b-4547-bb1a-33f4a617acff)


https://www.maxongroup.com/medias/sys_master/root/8846141816862/20-FR-V2-135.pdf
https://docs.broadcom.com/doc/AV02-1046EN
