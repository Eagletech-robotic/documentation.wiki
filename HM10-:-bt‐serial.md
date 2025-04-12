La puce série/bluetooth BLE 4.0 HM10.

# Hardware
* Vcc 5V
* Gnd
* TXD 9600N1 baud
* RXD
* STATE et BRK : NC

![image](https://github.com/user-attachments/assets/96ff7b49-e259-4674-a339-c2f6b95c25b9)

# Logiciel

Il y a plein de clone avec plus ou moins un support complet.

Contrairement au HM05 qui BT 2.0 et créait un vrai lien série, le BLE ne gère que l'échange de "registre" par paquet de 20 octets.
ble-serial en permet de créer une lisaison série virtuelle.

____ 

```
$ pip install ble-serial
error: externally-managed-environment

 This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install. -> python3-ble-serial n'existe pas
    
    If you  wish to install a non-Debian-packaged Python package,
    create a virtual environment using python3 -m venv path/to/venv.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
    sure you have python3-full installed.
    
    If you wish to install a non-Debian packaged Python application,
    it may be easiest to use pipx install xyz, which will manage a
    virtual environment for you. Make sure you have pipx installed.
    
    See /usr/share/doc/python3.11/README.venv for more information.
```
```    
sudo apt install python3-full
python3 -m venv ./venv
./venv/bin/pip install ble-serial
./venv/bin/ble-scan 
./venv/bin/ble-scan  -d <MAC>
./venv/bin/ble-serial -d 68:5E:1C:26:76:7C
 /tmp/ttyBLE -> /dev/pts/3
```