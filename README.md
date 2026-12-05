# CentroGE

CentroGE est une plateforme de gestion scolaire pour la Guinée équatoriale,
conçue pour conserver les données et l'historique scolaire des élèves
pendant au moins 40 ans.

🔗 **Site en production :** [centroge.com](https://centroge.com)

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
messagerie, notifications push, mode hors ligne.

## Stack technique

PHP 8, MySQL, JavaScript/CSS vanilla, PWA hors ligne,
AWS (EC2 + RDS), Web Push.

## Mon rôle

**Conception du produit**
- J'ai identifié le problème sur le terrain et défini la solution.
- J'ai modélisé le système éducatif équato-guinéen (primaire, ESBA,
  baccalauréat, formation professionnelle, université avec facultés).
- J'ai défini les rôles et leurs permissions : directeur, secrétariat,
  comptabilité, doyen, professeur, élève, ministère.
- J'ai pris les décisions fonctionnelles : blocage des notes, validation
  par les supérieurs, aide intégrée sur chaque écran pour des utilisateurs
  peu habitués au numérique.

**Déploiement et infrastructure**
- J'ai déployé l'application sur AWS (EC2 + RDS) avec nom de domaine,
  DNS et certificat SSL.
- J'ai configuré l'envoi d'e-mails (Amazon SES) et de SMS (Africa's Talking).
- Je maintiens l'application en production (mises à jour via Git et SSH).

**Tests et corrections**
- J'ai testé l'application avec un établissement fictif de 1 100 élèves.
- J'ai détecté des erreurs fonctionnelles et de sécurité pendant les tests
  et je les ai fait corriger.

**Commercialisation**
- J'ai contacté des établissements à Malabo pour présenter la plateforme.

## Utilisation de l'IA

J'ai utilisé l'IA pour écrire une grande partie du code, concevoir
la base de données et apprendre à implémenter une PWA et les notifications
push. Je l'utilise aussi pour m'expliquer le code, afin de le comprendre
et de pouvoir le maintenir.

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
