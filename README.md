# CentroGE

CentroGE est une plateforme de gestion scolaire pour la Guinée équatoriale,
conçue pour conserver les données et l'historique scolaire des élèves
pendant au moins 40 ans.

## Le problème

En Guinée équatoriale, il existe aujourd'hui des manipulations de notes,
des pertes de notes et une mauvaise coordination entre les établissements.

## La solution

- **Blocage des notes** : deux semaines après sa saisie, une note ne peut
  plus être modifiée. Toute modification doit être validée par un supérieur.
- **Meilleur contrôle des établissements** : un panneau pensé pour le
  ministère permet de superviser chaque établissement et de repérer
  les irrégularités.
- **Suivi des élèves** : chaque élève garde un historique complet,
  même s'il change d'établissement.

## Fonctionnalités principales

Rôles et permissions, inscriptions, notes, bulletins, paiements,
messagerie, mode hors ligne.

## Stack technique

PHP 8, MySQL, JavaScript/CSS vanilla, PWA hors ligne,
AWS (EC2 + RDS), Web Push.

## Mon rôle et l'utilisation de l'IA

- **Frontend** : je l'ai développé en m'inspirant d'une interface proposée par l'IA.
- **Connexion** : sélection par rôle et redirections selon le profil.

J'ai utilisé l'IA pour améliorer la connexion avec le backend, concevoir
une base de données plus complète et découvrir comment implémenter une PWA
et les notifications push. Je l'ai aussi utilisée pour m'expliquer
le code, afin de bien le comprendre et de ne pas l'oublier.

## Captures d'écran

![Page d'accueil](index.png)
![Inscription](signup.png)
![Espace collège](college.png)
![Espace formation professionnelle](FP.png)
![Espace université](universite.png)
![Espace professeur](professeur.png)
![Espace élève](etudiant.png)

## Statut

En production sur centroge.com, phase de commercialisation.
Code source privé, disponible sur demande.
