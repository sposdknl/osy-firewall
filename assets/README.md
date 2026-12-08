# Obrázky projektu OSY Firewall

Obrázky doplňují [hlavní README](../README.md) k výukovému firewallu SPOŠ Dvůr Králové nad Labem. Schémata a ilustrace vysvětlují projekt; snímky obrazovky ukazují běžící virtuální stroj s pfSense CE.

## Přehled zapojení

![Schéma projektu: Vagrant spouští VirtualBox s pfSense CE a zpřístupňuje WebGUI](vagrant-pfsense-workflow.png)

`vagrant-pfsense-workflow.png` — úvodní schéma projektu pro OSY. Ukazuje postup od příkazu `vagrant up` přes VirtualBox a pfSense CE k WebGUI na `https://127.0.0.1:8443`. Barvy navazují na grafiku školy.

## Ilustrace pfSense CE

![Ilustrace síťového firewallu s nápisem pfSense CE](pfsense-ce.png)

`pfsense-ce.png` — ilustrační obrázek firewallu se dvěma síťovými připojeními. Jde o grafiku, nikoli o fotografii zařízení nebo snímek virtuálního stroje.

## Virtuální stroj ve VirtualBoxu

![Správce VirtualBoxu s běžící virtuální mašinou osy-firewall](VirtualBox_osy-firewall.png)

`VirtualBox_osy-firewall.png` — správce VirtualBoxu s běžící VM. V přehledu je vidět první síťová karta v režimu NAT pro WAN a druhá karta v interní síti `intnet` pro LAN; VM má 2 GB RAM a dva virtuální procesory.

## Konzole pfSense CE

![Konzolové menu pfSense CE s adresami rozhraní WAN a LAN](pfsense-ce_console.png)

`pfsense-ce_console.png` — konzole po dokončení startu pfSense CE. Ukazuje přiřazení WAN k `em0` s adresou `10.0.2.15/24` a LAN k `em1` s adresou `192.168.42.1/24`. Adresa WAN pochází z NAT sítě VirtualBoxu.

## WebGUI pfSense CE

![Dashboard WebGUI pfSense CE s informacemi o systému a síťových rozhraních](pfsense-ce_WebGUI.png)

`pfsense-ce_WebGUI.png` — úvodní dashboard WebGUI po přihlášení. Zobrazuje verzi pfSense CE 2.9.2, stav WAN a LAN, výchozí bránu a grafy síťového provozu.
