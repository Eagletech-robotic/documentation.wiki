C'est l'outil de dev pour STM32 sur une base Eclipse.

Sur Debian, l'installation .deb ne fonctionne pas.

L'instllation générique linux fonctionne après l'installation des libs manquantes.

Sous wayland, cela ne marche pas bien, il faut utiliser :
$ env GDK_BACKEND=x11 /opt/st/stm32cubeide_1.16.0/stm32cubeide

/opt/st/stm32cubeide_1.16.0/stm32cubeide_wayland ne démarre pas.

Parfois le logiciel reste bloqué au splashscreen : il faut détruire le répertoire .metadata du workspace. Il sera recréé ensuite.
$ ~/Documents/STM32CubeIDE/workspace_1.16.0/.metadata

