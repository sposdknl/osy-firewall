# Firewall lab pro OSY na SPOŠ DK

![Výukový firewall lab SPOŠ DK pro OSY: Vagrant spouští VirtualBox s pfSense CE a WebGUI na 127.0.0.1:8443](assets/vagrant-pfsense-workflow.png)

Výukový projekt [SPOŠ Dvůr Králové nad Labem](https://sposdk.cz/) pro OSY: virtuální stroj s pfSense CE 2.9.2 spouštěný pomocí Vagrantu a VirtualBoxu na počítačích s procesorem x86-64.

## Spuštění

S nainstalovaným VirtualBoxem a Vagrantem spusťte:

```sh
git clone https://github.com/sposdknl/osy-firewall.git
cd osy-firewall
VAGRANT_EXPERIMENTAL=none_communicator vagrant up --provider=virtualbox
```

Vagrant 2.4.9 vyžaduje tuto proměnnou pro zapnutí komunikátoru `none`. Pro příkazy Vagrantu v PowerShellu ji nejdřív nastavte příkazem `$env:VAGRANT_EXPERIMENTAL = "none_communicator"`.

Při prvním spuštění Vagrant načte místní katalog `firewall.json`, stáhne box z GitHub Releases a ověří jeho SHA-256. Po startu otevřete WebGUI na <https://127.0.0.1:8443>. Přihlaste se jako `admin` s heslem `sposdk`. Konzole firewallu se otevře ve VirtualBoxu.

WAN používá NAT a má ve firewallu pravidlo Allow All. LAN má adresu `192.168.42.1/24`. Klientskou VM v laboratoři připojte do interní sítě VirtualBoxu `intnet`.

SSH je zapnuté. V pfSense existuje uživatel `vagrant` s heslem `sposdk`; z klientské VM v síti `intnet` se může připojit na `192.168.42.1`. Přesměrování SSH portu na hostitelský počítač je ve `Vagrantfile` vypnuté.

## Vydání boxu

Box `osy-firewall-2.9.3-virtualbox-amd64.box` patří jako příloha k GitHub Release s tagem `v2.9.3`. Katalog `firewall.json` ve větvi `main` obsahuje adresu přílohy a její kontrolní součet. Pokud se změní název repozitáře, aktualizujte URL v katalogu a příkaz pro klonování výše.
