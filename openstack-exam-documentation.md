# 📚 Documentation Complète OpenStack — Révision Examen

> Basée sur les tutoriels du cours : OpenStack Introduction, Nova, Neutron, Cinder, Swift, Nextcloud

---

## Table des matières

1. [Introduction à OpenStack](#1-introduction-à-openstack)
2. [Composants principaux](#2-composants-principaux)
3. [Mise en place initiale — SSH & CLI](#3-mise-en-place-initiale--ssh--cli)
4. [Nova — Compute (VMs)](#4-nova--compute-vms)
5. [Neutron — Réseau](#5-neutron--réseau)
6. [Cinder — Stockage de blocs](#6-cinder--stockage-de-blocs)
7. [Swift — Stockage d'objets](#7-swift--stockage-dobjets)
8. [Projet Swift : application My Drive (PHP)](#8-projet-swift--application-my-drive-php)
9. [Nextcloud — SaaS](#9-nextcloud--saas)
10. [Récapitulatif des commandes essentielles](#10-récapitulatif-des-commandes-essentielles)

---

## 1. Introduction à OpenStack

**OpenStack** est un ensemble de logiciels open source permettant de construire et gérer des infrastructures de cloud computing, publiques ou privées.

- Gestion centralisée et automatisée des ressources de **calcul**, **stockage** et **réseau**
- Interface web (Horizon) ou via des **API**
- Supporte la **virtualisation** et les **conteneurs**
- Communauté : +110 000 utilisateurs, +1 000 développeurs
- Utilisé par : NASA, CERN, Tencent, Nike, Blizzard, Carrefour, Infomaniak, OVH, Bloomberg…

### Accès Infomaniak (Public Cloud)

- Interface Horizon : `https://api.pub1.infomaniak.cloud/horizon/auth/login/`
- Identifiants fournis par email : `USERNAME`, `PASSWORD`, nom du projet `PCP-XYZ`

---

## 2. Composants principaux

| Composant | Rôle |
|-----------|------|
| **Horizon** | Interface web pour gérer et configurer les services OpenStack |
| **Nova** | Moteur de calcul — lancer et gérer des instances virtuelles |
| **Neutron** | Service réseau — gérer réseaux, sous-réseaux, routeurs |
| **Swift** | Stockage d'objets à grande échelle (données non structurées) |
| **Cinder** | Blocs de stockage persistants pour les instances virtuelles |
| **Keystone** | Service d'identité — authentification et autorisation |
| **Glance** | Gestion des images de VM |
| **Heat** | Orchestration — déploiement de multiples ressources cloud |
| **Ceilometer** | Collecte de métriques d'utilisation |

---

## 3. Mise en place initiale — SSH & CLI

### 3.1 Prérequis logiciels (Ubuntu)

```bash
sudo apt update
sudo apt upgrade
sudo apt install python3-openstackclient
sudo apt install openssh-server
sudo systemctl status ssh
```

### 3.2 Génération d'un certificat SSH

```bash
cd ~/.ssh
ssh-keygen
# Nom suggéré : rsa_NOM_DATE (ex : rsa_JAYRL_20240314)
# Appuyer Entrée 2x pour pas de passphrase
ls ~/.ssh   # Vérification : deux fichiers créés (clé privée + .pub)
```

### 3.3 Importer la clé publique dans Horizon

1. Se connecter à `https://api.pub1.infomaniak.cloud/horizon/auth/login/`
2. Aller dans **Compute > Paires de clés**
3. Cliquer sur **Importer une clé publique**
4. Nommer la clé avec votre USERNAME (ex : `keypair-PCU-J2TV8SH`)
5. Charger le fichier `.pub` (CTRL+H sur Ubuntu pour voir `~/.ssh`)
6. Confirmer

### 3.4 Configurer le client CLI OpenStack

```bash
# 1. Télécharger le fichier RC depuis Horizon : Accès API > Télécharger le fichier RC d'OpenStack
# 2. Se placer dans le répertoire du fichier téléchargé
cd ~/Téléchargements

# 3. Sourcer le fichier (remplacer par votre nom de fichier)
. PCP-J2TV8SH-openrc.sh
# Saisir le mot de passe fourni par email
```

### 3.5 Autoriser le port SSH (à faire une seule fois)

```bash
openstack security group rule create --ingress --protocol tcp --dst-port 22 \
  --ethertype IPv4 default
```

### 3.6 Sécurisation de la VM (firewall UFW)

```bash
sudo -i
apt update
apt install -y ufw
ufw allow from 160.53.0.0/16 to any port 22
ufw allow from 160.53.0.0/16 to any port 80
ufw allow from 160.53.0.0/16 to any port 443
ufw status verbose
ufw enable
```

---

## 4. Nova — Compute (VMs)

Nova est le **composant de calcul** d'OpenStack. Il gère le cycle de vie complet des instances : création, démarrage, redimensionnement, snapshots, suppression.

Compatible avec les hyperviseurs : **KVM, Xen, VMware**

### 4.1 Lister les ressources disponibles

```bash
# Lister les images disponibles
openstack image list

# Lister les gabarits (flavors) matériels
openstack flavor list

# Lister ses paires de clés
openstack keypair list
```

### 4.2 Créer une paire de clés via CLI (méthode Nova)

```bash
openstack keypair create keypairNova_USERNAME > keypairNova.pem
chmod 600 keypairNova.pem
# chmod 600 : lecture/écriture uniquement par le propriétaire (requis par SSH)
```

### 4.3 Créer une VM (instance)

```bash
# Méthode tutoriel 3 (Debian)
openstack server create \
  --image "Debian 12 bookworm" \
  --flavor a1-ram2-disk20-perf1 \
  --key-name KEYPAIR \
  --network ext-net1 \
  VM_USERNAME

# Méthode tutoriel Nova (Ubuntu)
openstack server create \
  --image "Ubuntu 22.04 LTS Jammy Jellyfish" \
  --flavor a1-ram2-disk20-perf1 \
  --key-name keypairNova_USERNAME \
  --network ext-net1 \
  VM_NOVA_USERNAME
```

### 4.4 Gérer les instances

```bash
# Lister les instances
openstack server list

# Voir les détails d'une instance
openstack server show VM_NOVA_USERNAME

# Attendre que le statut passe de BUILD à ACTIVE
# Noter l'adresse IPv4 dans "Networks"
```

### 4.5 Se connecter en SSH

```bash
# Méthode tutoriel 3 (Debian)
ssh -i ~/.ssh/VOTRE_CERTIFICAT_SSH debian@VOTRE_ADRESSE_IPV4

# Méthode Nova (Ubuntu)
ssh -i keypairNova.pem ubuntu@adresse_ip_instance
# Répondre "yes" à la question de fingerprint
```

### 4.6 Gestion avancée des instances

```bash
# Redémarrer une instance (hard reboot)
openstack server reboot --hard VM_NOVA_USERNAME

# Redimensionner (changer de flavor)
openstack server resize --flavor 1994ce03-923e-4cec-80f8-b720785b5e63 VM_NOVA_USERNAME
# Confirmer dans Horizon : Compute > Instances > Actions > Confirmer redimensionner/migrer

# Créer un snapshot
openstack server image create --name VM_NOVA_SNAPSHOT_USERNAME VM_NOVA_USERNAME

# Lister les snapshots
openstack image list --property image_type=snapshot

# Supprimer une instance
openstack server delete VM_NOVA_USERNAME
```

### 4.7 Mise en place d'un service web HTTPS

```bash
# Depuis l'intérieur de la VM
sudo apt update && sudo apt upgrade -y
sudo reboot

# Déterminer l'IP publique
hostname -I

# Installer nginx
sudo apt install -y nginx

# Obtenir un certificat HTTPS via certbot
sudo apt install -y python3-certbot-nginx
sudo certbot
# Fournir : email fictif (USERNAME@cfpt.info), accepter CGU, refuser inscription, entrer le domaine
```

> ⚠️ Vérifier dans Horizon que les ports 80 et 443 sont autorisés dans les Security Groups.

---

## 5. Neutron — Réseau

Neutron est le **composant réseau** d'OpenStack. Il gère réseaux virtuels, sous-réseaux, routeurs et IPs flottantes.

### 5.1 Créer un réseau et sous-réseau

```bash
# Créer un réseau
openstack network create network_neutron_USERNAME

# Créer un sous-réseau (CIDR 192.168.1.0/24)
openstack subnet create \
  --network network_neutron_USERNAME \
  --subnet-range 192.168.1.0/24 \
  subnet_neutron_USERNAME
```

### 5.2 Configurer un routeur

```bash
# Créer un routeur
openstack router create router_neutron_USERNAME

# Connecter au réseau externe (IP flottantes)
openstack router set --external-gateway ext-floating1 router_neutron_USERNAME

# Connecter le routeur au sous-réseau interne
openstack router add subnet router_neutron_USERNAME subnet_neutron_USERNAME
```

### 5.3 Vérification

```bash
openstack network list
openstack subnet list
openstack router show router_neutron_USERNAME
```

### 5.4 Lancer une instance sur le réseau Neutron

```bash
openstack server create \
  --flavor a1-ram2-disk20-perf1 \
  --image "Ubuntu 22.04 LTS Jammy Jellyfish" \
  --network network_neutron_USERNAME \
  --key-name keypair-USERNAME \
  INSTANCE_NEUTRON_USERNAME
```

### 5.5 Associer une IP flottante

```bash
# Créer une IP flottante
openstack floating ip create ext-floating1

# Associer l'IP flottante à l'instance
openstack server add floating ip INSTANCE_NEUTRON_USERNAME <FLOATING_IP>

# Se connecter via l'IP flottante
ssh -i ~/.ssh/rsa_JAYRL ubuntu@<FLOATING_IP>
```

---

## 6. Cinder — Stockage de blocs

Cinder fournit des **volumes de stockage persistants** pouvant être attachés aux instances Nova (comme des disques durs virtuels).

### Swift vs Cinder — Différences clés

| | **Swift** | **Cinder** |
|---|---|---|
| Type | Stockage d'**objets** | Stockage de **blocs** |
| Usage | Fichiers volumineux, données non structurées, URL | Disques virtuels pour VMs, BDD, systèmes de fichiers |
| Accès | API RESTful / URL | Attaché directement à la VM |
| Scalabilité | Pétaoctets, multi-serveurs | Volumes redimensionnables |
| Snapshots | Non natif | Oui |

### 6.1 Créer une VM pour Cinder

```bash
openstack server create \
  --image "Ubuntu 22.04 LTS Jammy Jellyfish" \
  --flavor a1-ram2-disk20-perf1 \
  --key-name KEYPAIR \
  --network ext-net1 \
  VM_CINDER_USERNAME
```

### 6.2 Créer un volume

```bash
openstack volume create --size 2 CINDER_VOLUME_USERNAME
# Vérification
openstack volume list
```

### 6.3 Attacher le volume à une instance

```bash
openstack server add volume VM_CINDER_USERNAME CINDER_VOLUME_USERNAME
```

### 6.4 Utiliser le volume (depuis l'intérieur de la VM)

```bash
# Se connecter à la VM
ssh -i rsa_JAYRL ubuntu@ADRESSE_IP

# Identifier le volume
lsblk
# Chercher le disque sans point de montage (ex : sdb, 2G)

# Formater le volume
sudo mkfs.ext4 /dev/sdb

# Monter le volume
sudo mount /dev/sdb /mnt

# Vérifier
df -h
```

### 6.5 Détacher et supprimer le volume

```bash
# Quitter la VM
exit

# Détacher le volume
openstack server remove volume VM_CINDER_USERNAME CINDER_VOLUME_USERNAME

# Supprimer le volume
openstack volume delete CINDER_VOLUME_USERNAME
```

### Bonnes pratiques Cinder
- Prendre des **snapshots réguliers** pour sécuriser les données
- Surveiller l'utilisation avec les outils OpenStack
- Supprimer les volumes inutilisés pour libérer les ressources

---

## 7. Swift — Stockage d'objets

Swift est un service de **stockage d'objets** scalable pour données non structurées (images, vidéos, backups).

### 7.1 Créer des conteneurs Swift

```bash
# Conteneur unique (projet my-drive)
openstack container create my_drive_container_USERNAME

# Deux conteneurs (projet galerie média)
openstack container create images_USERNAME
openstack container create videos_USERNAME
```

### 7.2 Configurer les ACLs (accès public en lecture)

```bash
openstack container set --property read-acl=".r:*,.rlistings" images_USERNAME
openstack container set --property read-acl=".r:*,.rlistings" videos_USERNAME
# Par défaut : les conteneurs sont privés
```

### 7.3 Vérification et test

```bash
# Lister les conteneurs
openstack container list

# Détails d'un conteneur (voir ACLs)
openstack container show images_USERNAME

# Test d'upload
echo "Ceci est un test." > test.txt
openstack object create images_USERNAME test.txt

# Lister les objets
openstack object list images_USERNAME
```

---

## 8. Projet Swift : application My Drive (PHP)

Application PHP similaire à Google Drive, utilisant Swift comme backend de stockage.

### 8.1 Structure du projet

```
my_drive/
├── .env
├── composer.json
├── index.php
├── src/
│   └── download.php
└── vendor/
```

### 8.2 Installation des dépendances

```bash
# Installer Composer
sudo apt update && sudo apt upgrade
sudo apt install composer
sudo apt-get install php-mbstring

# Installer les bibliothèques PHP
composer require php-opencloud/openstack
composer require vlucas/phpdotenv
```

### 8.3 Fichier `.env`

```env
OS_AUTH_URL=https://api.pub1.infomaniak.cloud/identity/v3
OS_PROJECT_ID=<votre_project_id>
OS_PROJECT_NAME=<votre_project_name>
OS_USER_DOMAIN_NAME=<votre_user_domain_name>
OS_USERNAME=<votre_username>
OS_PASSWORD=<votre_password>
OS_REGION_NAME=<votre_region>
OS_INTERFACE=public
OS_IDENTITY_API_VERSION=3

SWIFT_CONTAINER_NAME=my_drive_container_USERNAME
```

> Les valeurs sont dans le fichier `openrc` téléchargé depuis Horizon.

### 8.4 Initialiser phpdotenv dans PHP

```php
require 'vendor/autoload.php';

use Dotenv\Dotenv;
$dotenv = Dotenv::createImmutable(__DIR__);
$dotenv->load();

// Accès aux variables : getenv('OS_USERNAME') ou $_ENV['OS_USERNAME']
```

### 8.5 Conteneurisation Docker

**Dockerfile :**
```dockerfile
FROM php:8.1-apache
COPY . /var/www/html/
RUN chown -R www-data:www-data /var/www/html/
```

**docker-compose.yml :**
```yaml
version: '3'
services:
  web:
    build: .
    ports:
      - "8080:80"
```

**Construire et lancer :**
```bash
docker build -t my-drive .
docker-compose up -d
# Accès : http://localhost:8080/
```

---

## 9. Nextcloud — SaaS

Nextcloud est une plateforme open source de **partage et collaboration de fichiers** auto-hébergée.

### Applications principales
- Stockage et partage de fichiers
- Agenda et contacts
- Édition de documents en ligne
- Messagerie instantanée
- Gestionnaire de tâches, galerie photos, bookmarks

### 9.1 Installation simple avec Docker

```bash
docker pull nextcloud
docker run -d -p 8080:80 nextcloud
# Accès : http://localhost:8080/ → créer compte admin → Installer
```

### 9.2 Installation environnement de développement

```bash
# Prérequis
sudo apt update && sudo apt upgrade
sudo apt install curl
sudo apt install git

# Cloner le repo dev Nextcloud
git clone https://github.com/juliushaertl/nextcloud-docker-dev
cd nextcloud-docker-dev
./bootstrap.sh

# Ajouter le host local
sudo sh -c "echo '127.0.0.1 nextcloud.local' >> /etc/hosts"

# Lancer (si port 80 occupé par Apache : sudo service apache2 stop)
docker-compose up nextcloud proxy

# Accès : http://nextcloud.local
# Login : admin / admin
```

### 9.3 Ajouter une application template

1. Générer un template sur `https://apps.nextcloud.com/developer/apps/generate`
2. Extraire le fichier `.tar.gz`
3. Copier le dossier dans `nextcloud-docker-dev/workspace/server/apps-extra/`
4. Activer l'application dans Horizon Nextcloud

---

## 10. Récapitulatif des commandes essentielles

### Authentification & environnement
```bash
. NOM_FICHIER-openrc.sh                          # Sourcer les variables d'environnement
```

### Instances (Nova)
```bash
openstack server list                             # Lister les VMs
openstack server create ...                       # Créer une VM
openstack server show VM_NAME                     # Détails d'une VM
openstack server reboot --hard VM_NAME            # Redémarrer
openstack server resize --flavor ID VM_NAME       # Redimensionner
openstack server image create --name SNAP VM_NAME # Snapshot
openstack server delete VM_NAME                   # Supprimer
```

### Images & Flavors
```bash
openstack image list                              # Lister les images
openstack flavor list                             # Lister les gabarits
openstack image list --property image_type=snapshot  # Lister les snapshots
```

### Clés SSH
```bash
openstack keypair list                            # Lister les paires de clés
openstack keypair create NOM > fichier.pem        # Créer une paire de clés
chmod 600 fichier.pem                             # Sécuriser la clé privée
```

### Réseau (Neutron)
```bash
openstack network create NOM                      # Créer un réseau
openstack subnet create --network NOM ...         # Créer un sous-réseau
openstack router create NOM                       # Créer un routeur
openstack router set --external-gateway ext-floating1 ROUTER  # Passerelle externe
openstack router add subnet ROUTER SUBNET         # Connecter sous-réseau
openstack floating ip create ext-floating1        # Créer une IP flottante
openstack server add floating ip INSTANCE IP      # Associer IP flottante
openstack network list                            # Lister les réseaux
openstack subnet list                             # Lister les sous-réseaux
```

### Stockage de blocs (Cinder)
```bash
openstack volume create --size N NOM              # Créer un volume (N = Go)
openstack volume list                             # Lister les volumes
openstack server add volume VM VOLUME             # Attacher volume à une VM
openstack server remove volume VM VOLUME          # Détacher volume
openstack volume delete NOM                       # Supprimer un volume
```

### Stockage d'objets (Swift)
```bash
openstack container create NOM                    # Créer un conteneur
openstack container list                          # Lister les conteneurs
openstack container show NOM                      # Détails d'un conteneur
openstack container set --property read-acl=".r:*,.rlistings" NOM  # ACL publique
openstack object create CONTENEUR FICHIER         # Uploader un objet
openstack object list CONTENEUR                   # Lister les objets
```

### Sécurité (Security Groups)
```bash
openstack security group rule create \
  --ingress --protocol tcp --dst-port 22 \
  --ethertype IPv4 default                        # Ouvrir port SSH
```

---

> 💡 **Rappel important** : toujours inclure votre `USERNAME` dans les noms de ressources (VMs, volumes, conteneurs, clés) pour éviter les conflits dans l'environnement partagé Infomaniak.
>
> ⚠️ **Ordre de connexion** : sourcer le fichier `.sh` → saisir le mot de passe → utiliser les commandes `openstack`.
