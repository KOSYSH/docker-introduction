# Lab 8 — Introduction à Docker avec Podman

## Vérification de Podman

![Version de Podman dans VS Code](captures/01-version.png)

Podman 6.2.1 est installé et fonctionne en mode rootless.

![Images et conteneurs du lab](captures/02-images-conteneurs.png)

Les images sont les modèles utilisés pour créer les conteneurs.

## Découverte de Docker Hub

![Recherche dans le terminal](captures/04-recherche.png)

Podman recherche les images Nginx sur Docker Hub, dont l’image officielle.

![Téléchargement des couches de Nginx](captures/05-pull.png)

L’image officielle et ses couches sont téléchargées.

![Image Nginx locale](captures/06-image-nginx.png)

L’image Nginx est maintenant disponible localement.

## Exécution des conteneurs

![Nginx en premier plan](captures/07-premier-run.png)

Le serveur Nginx démarre et affiche ses logs. Sur ce poste, l’option `-t` permet au serveur d'accéder à ses flux de logs.

![Conteneur Nginx nommé](captures/08-nginx-nomme.png)

Le conteneur utilise le nom `mon-nginx`.

![Conteneur nommé en cours d'exécution](captures/09-nginx-actif.png)

Le statut confirme que le conteneur nommé fonctionne.

![Shell interactif Ubuntu](captures/10-ubuntu.png)

Le shell Bash permet de consulter les informations du système Ubuntu dans le conteneur.

![Sortie du conteneur Ubuntu](captures/11-ubuntu-sortie.png)

La commande `exit` termine le shell et arrête le conteneur.

![Lancement de Nginx en mode détaché](captures/12-nginx-detache.png)

Le conteneur démarre en arrière-plan sur le port 8080.

## Gestion des conteneurs et des images

![Conteneurs actifs](captures/13-conteneurs-actifs.png)

La liste affiche les conteneurs Nginx actifs du lab.

![Tous les conteneurs du lab](captures/14-tous-conteneurs.png)

La liste comprend également le conteneur Ubuntu arrêté.

![Arrêt de mon-nginx](captures/15-arret.png)

Le conteneur passe à l’état arrêté.

![Redémarrage de mon-nginx](captures/16-redemarrage.png)

Le même conteneur revient à l’état actif.

![Suppression du conteneur](captures/17-suppression.png)

Le conteneur arrêté est supprimé.

![Image Nginx](captures/18-images.png)

L’image locale dispose d’un identifiant et d'une taille.

![Image encore utilisée](captures/19-image-utilisee.png)

Podman refuse de supprimer l’image car un conteneur l’utilise.

![Suppression de l’image](captures/20-image-supprimee.png)

Après la suppression du conteneur concerné, l’image est supprimée.

## Réseautage

![Démarrage de nginx-demo](captures/21-port-nginx.png)

Le conteneur expose le port 80 sur le port local 8080.

![Mapping du port](captures/22-mapping.png)

Podman confirme le port publié.

![Page Nginx dans Chrome](captures/23-nginx-page.png)

Le navigateur affiche la page d’accueil de Nginx.

![Port hôte aléatoire](captures/24-port-aleatoire.png)

Podman attribue automatiquement un port hôte au conteneur.

## Persistance des données

![Création du volume](captures/25-volume.png)

Le volume nommé `mon-volume` stocke les données indépendamment du conteneur.

![Montage du volume dans Nginx](captures/26-montage.png)

Le volume est monté dans le répertoire HTML de Nginx.

![Copie de la page personnalisée](captures/27-copie.png)

Le fichier HTML est copié dans le volume.

![Page personnalisée dans Chrome](captures/28-page-volume.png)

Nginx affiche le contenu du volume sur le port 8081.

![Recréation du conteneur avec le même volume](captures/29-recreation.png)

Le nouveau conteneur réutilise le volume existant.

![Contenu persistant dans Chrome](captures/30-persistance.png)

La même page reste disponible après la recréation du conteneur.

![Montage du répertoire local](captures/31-bind-mount.png)

Le répertoire `site` est monté dans le conteneur sur le port 8082.

![Page du répertoire local](captures/32-page-bind.png)

Chrome affiche directement le contenu du dossier local.

![Modification du fichier local](captures/33-modification.png)

Le fichier HTML est modifié depuis le poste.

![Page après modification](captures/34-page-modifiee.png)

La modification apparaît dans Chrome sans reconstruire le conteneur.

## Configuration avancée

![Lancement avec des variables d’environnement](captures/35-environnement.png)

Le conteneur reçoit les deux variables d’environnement demandées.

![Inspection de la configuration](captures/36-inspect.png)

Les variables NGINX_HOST et NGINX_PORT sont présentes dans la configuration.

![Logs du conteneur](captures/37-logs.png)

Podman affiche les logs de démarrage et les requêtes du serveur.

![Suivi des logs](captures/38-logs-follow.png)

Les logs peuvent être suivis en temps réel.

![Exécution dans le conteneur](captures/39-exec.png)

Le shell interne permet de tester la configuration Nginx avec `nginx -t`.

![Nginx accessible dans Chrome](captures/40-page-nginx-env.png)

Le serveur configuré répond sur le port 8083.

![Arrêt des conteneurs du lab](captures/41-fin.png)

Les conteneurs sont arrêtés pour libérer les ports utilisés pendant le lab.
