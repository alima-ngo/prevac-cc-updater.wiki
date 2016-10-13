# 1. Pré-requis 

1. Installer de VirtualBox : https://www.virtualbox.org/wiki/Downloads
1. Télécharger Ubuntu 14.04 Desktop :
  * http://de.releases.ubuntu.com/14.04/ubuntu-14.04.5-desktop-amd64.iso
  * http://nl.archive.ubuntu.com/ubuntu-cdimages/14.04/release/ubuntu-14.04.5-desktop-amd64+mac.iso
  * http://ftp.funet.fi/pub/Linux/INSTALL/Ubuntu/dvd-releases/releases/14.04/release/ubuntu-14.04.5-desktop-amd64+mac.iso

# 2. Création de la machine virtuelle 

Créer une nouvelle machine virtuelle avec les paramètres suivants : 

1. Ouvrir VirtualBox
1. Cliquer sur _New_
1. Remplir le formulaire avec les informations suivantes :
  * Name : CC Updater VM
  * Type : Linux
  * Version : Ubuntu 64 bits
  * Memory Size : 1500 Mo
  * Hard Disk : Create a virtual hard drive now
1. Cliquer sur _Create_
1. S'assurer que les options suivantes sont sélectionnées :
  * File size : 8 Go
  * Hard disk file type : VDI
  * Storage on physical hard disk : Dynamically allocated
1. Cliquer sur _Create_
1. Sélectionner la machine virtuelle nouvellement créé
1. Cliquer sur _Settings_
1. Cliquer sur _Network_
1. Dans l'onglet _Adapter 1_ :
   * Attached to : Bridged Adapter
1. Cliquer sur _Ok_

# 3. Installation d'Ubuntu 

1. Double-cliquer sur la machine virtuelle nouvellement crée
1. Sélectionner le fichier .iso précédemment téléchargé (Ubuntu 14.04 64 bits)
1. Procéder avec l'installation d'Ubuntu en spécifiant les informations suivantes :
  * Nom de la machine (sur le réseaux) : cc-updater
  * Nom complet de l'utilisateur : Data Manager
  * Compte utilisateur : dm
  * Mot de passe : dm
  * **Crypter les dossiers : oui**
1. Une fois l'installation terminée, redémarrer la machine virtuelle

# 4. Configuration d'Ubuntu 

Cette section décrit l'ensemble des lignes de commandes à exécuter pour configurer Ubuntu. Toutes les lignes de commandes sont exécutées depuis un **terminal**.

## Pré-requis 

```sh
$ sudo apt-get update
```

## Outils 

```sh
$ sudo apt-get install -y openssh-server git gnumeric
```

## Apache 

```sh
$ sudo apt-get install apache2
```

## MySQL 

**Saisir _root_ comme mot de passe.**

```sh
$ sudo apt-get install mysql-server
$ sudo apt-get install libmysqlclient-dev
```

## Ruby 

L'installation de Ruby se fait grâce à [[https://rvm.io/|RVM]].

```sh
$ sudo apt-get install -y curl gnupg build-essential
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ curl -sSL https://get.rvm.io | sudo bash -s stable
$ sudo usermod -a -G rvm `whoami`
$ if sudo grep -q secure_path /etc/sudoers; then sudo sh -c "echo export rvmsudo_secure_path=1 >> /etc/profile.d/rvm_secure_path.sh" && echo Environment variable installed; fi
```

A ce stade il faut fermer la session et se reconnecter afin de permettre à RVM de se lancer correctement.

```sh
$ rvm install ruby-2.3.0
$ rvm --default use ruby-2.3.0
$ gem install bundler --no-rdoc --no-ri
$ sudo apt-get install -y nodejs && sudo ln -sf /usr/bin/nodejs /usr/local/bin/node
```

## Passenger 

```sh
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
$ sudo apt-get install -y apt-transport-https ca-certificates
$ sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main > /etc/apt/sources.list.d/passenger.list'
$ sudo apt-get update
$ sudo a2enmod passenger
$ sudo apache2ctl restart
```

Pour vérifier que l'installation a fonctionné correctement exécuter les commandes suivantes :

```sh
$ sudo /usr/bin/passenger-config validate-install
 * Checking whether this Phusion Passenger install is in PATH... ✓
 * Checking whether there are no other Phusion Passenger installations... ✓
```

```sh
$ sudo /usr/sbin/passenger-memory-stats
Version: 5.0.8
Date   : 2015-05-28 08:46:20 +0200

---------- Apache processes ----------
PID    PPID   VMSize    Private  Name
--------------------------------------
3918   1      190.1 MB  0.1 MB   /usr/sbin/apache2
...

----- Passenger processes ------
PID    VMSize    Private   Name
--------------------------------
12517  83.2 MB   0.6 MB    Passenger watchdog
12520  266.0 MB  3.4 MB    Passenger core
12531  149.5 MB  1.4 MB    Passenger ust-router
...
```

# 5. Installation des applications 

## CC Updater (CCU) 

```sh
$ cd /var/www/
$ sudo git clone https://github.com/alima-ngo/prevac-cc-updater.git
$ sudo chown -R dm: /var/www/prevac-cc-updater
$ cd prevac-cc-updater/
$ bundle install --deployment --without development test
$ bundle exec rake assets:precompile db:create db:migrate RAILS_ENV=production
```

Télécharger le fichier [cc-updater.conf](../blob/master/vm/cc-updater.conf) et copier le dans le répertoire `/etc/apache2/sites-enabled/`.

```apache
<VirtualHost localhost:80>
  DocumentRoot /var/www/prevac-cc-updater/public
  PassengerRuby /usr/local/rvm/gems/ruby-2.3.0/wrappers/ruby
  <Directory /var/www/prevac-cc-updater/public>
    Allow from all
    Options -MultiViews
    Require all granted
  </Directory>
</VirtualHost>
```

## Morpho Query Interface (MQI) 

```sh
$ cd /var/www/
$ sudo git clone https://github.com/alima-ngo/prevac-cc-morpho-query-interface.git
$ sudo chown -R dm: /var/www/prevac-morpho-query-interface
$ cd prevac-morpho-query-interface/
$ bundle install --deployment --without development test
$ bundle exec rake db:create RAILS_ENV=production
```

Télécharger le fichier [mqi.conf](../blob/master/vm/mqi.conf) et copier le dans le répertoire `/etc/apache2/sites-enabled/`.

```apache
Listen 3001

<VirtualHost localhost:3001>
  DocumentRoot /var/www/prevac-morpho-query-interface/public
  PassengerRuby /usr/local/rvm/gems/ruby-2.3.0/wrappers/ruby
  <Directory /var/www/prevac-morpho-query-interface/public>
    Allow from all
    Options -MultiViews
    Require all granted
  </Directory>
</VirtualHost>
```

# 6. Tester l'installation 

Rédémarrer Apache :

```sh
$ sudo apache2ctl restart
```

Ouvrir Firefox et ouvrir les adresses suivantes :

  * http://localhost/ : l'application CC Updater devrait s'ouvrir
  * http://localhost:3001/ping : l'application Morpho Query Interface (MQI) devrait répondre `pong`.

# 7. Installation du script de mise à jour 

Le script de mise à jour permet de télécharger les mises à jour depuis GitHub, les installer et redémarrer le serveur Apache. Afin de faciliter le lancement de ce script, nous ajoutons une application à la barre de menu Ubuntu.

## update_apps.sh

```sh
$ mkdir ~/Documents/update_apps
```

Télécharger le fichier [update_apps.sh](../blob/master/vm/update_apps.sh) et le copier dans `~/Documents/update_apps`.

S'assurer que le script est executable :

```sh
$ chmod +x ~/Documents/update_apps/update_apps.sh
```

## update_myself.sh

Ce script permet la l'auto mise à jour du script `update_apps.sh`. Télécharger le fichier [update_myself.sh](../blob/master/vm/update_myself.sh) et le copier dans `~/Documents/update_apps`.

S'assurer que le script est executable :

```sh
$ chmod +x ~/Documents/update_apps/update_myself.sh
```

## Crontab

La mise à jour de Cron est nécessaire pour que le script `update_apps.sh` puisse se mettre à jour.

```sh
$ sudo crontab -e
```

Ajouter la ligne `@ reboot /home/dm/Documents/update_apps/update_myself.sh` à la fin du fichier.

## Icône

[Télécharger l'icône](../blob/master/vm/icon.png) ci-dessous et le copier dans `~/Documents/update_apps`.

![icon.png](https://github.com/alima-ngo/prevac-cc-updater/blob/master/vm/icon.png)

## Barre de lancement

Télécharger le fichier [cc-updater-updater.desktop](../blob/master/vm/cc-updater-updater.desktop) et le copier dans `~/.local/share/applications`.

A ce stade il faut fermer la session et se reconnecter afin que l'application de de mise à jour soit disponible depuis le menu Ubuntu.

1. Cliquer sur le menu Ubuntu
1. Rechercher : Mise a jour
1. Faire un glisser-déposer dans la barre de menu
1. Supprimer toutes les icônes de la barre de menu sauf :
  * Firefox
  * Mise à jour 