# Firewall pro výuku OSY na SPOS DK

![Vagrant stáhne box z GitHub Release, spustí pfSense CE 2.9.2 ve VirtualBoxu a zpřístupní WebGUI na 127.0.0.1:8443](assets/vagrant-pfsense-workflow.png)

Virtuální stroj s pfSense CE 2.9.2 pro Vagrant a VirtualBox na počítačích s procesorem x86-64.

## Spuštění

S nainstalovaným VirtualBoxem a Vagrantem spusťte:

```sh
git clone https://github.com/sposdknl/osy-firewall.git
cd osy-firewall
VAGRANT_EXPERIMENTAL=none_communicator vagrant up --provider=virtualbox
```

Vagrant 2.4.9 vyžaduje tuto proměnnou pro zapnutí komunikátoru `none`. Pro příkazy Vagrantu v PowerShellu ji nejdřív nastavte příkazem `$env:VAGRANT_EXPERIMENTAL = "none_communicator"`.

Při prvním spuštění Vagrant načte místní katalog `firewall.json`, stáhne box z GitHub Releases a ověří jeho SHA-256. Po startu otevřete WebGUI na <https://127.0.0.1:8443>. Přihlašovací údaje obdržíte při výuce. Konzole firewallu se otevře ve VirtualBoxu.

WAN používá NAT. Klientskou VM v laboratoři připojte do interní sítě VirtualBoxu `intnet`.

## Vydání boxu

Box `osy-firewall-2.9.2-virtualbox-amd64.box` patří jako příloha k GitHub Release s tagem `v2.9.2`. Katalog `firewall.json` ve větvi `main` obsahuje adresu přílohy a její kontrolní součet. Pokud se změní název repozitáře, aktualizujte URL v katalogu a příkaz pro klonování výše.
