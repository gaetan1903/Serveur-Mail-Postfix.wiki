# Prérequis

* un nom de domaine
* une adresse fixe

# Configuration nom de domaine 
 Dans la configuration DNS, il faut ajouter le protocole smtp
`smtp    IN    A    192.168.1.4`

![](https://github.com/gaetan1903/Serveur-Mail-Postfix/blob/master/data/1.png)

# Installation 

- Il faut definir le hostname par `smtp.nomDedomaine` (smtp.gaetan.mg) pour mon cas

  La commande est `# hostname smtp.gaetan.mg`

`# apt-get update`

`# apt-get install postfix`

>> Choisissez Internet site lors de l'installation

>> smtp.votreDomaine  lors du demande de localdomain



# Configuration

Modifier le fichier `/etc/postfix/main.cf`

ajouter `home_mailbox = Maildir/`

Les mails reçu seront donc dans le dossier Maildir/ de chaque utilisateur.

![](https://github.com/gaetan1903/Serveur-Mail-Postfix/blob/master/data/2.png)

Redemarrez postfix : `# systemctl restart postfix`

## Création d'utilisateur 

On ajoute un utilisateur avec la commande `adduser gaetan`

## Envoie d'un mail
Nous installerons un outils pour envoyer des mails: `# apt-get install mailutils`




