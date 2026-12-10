# MediCare — Gestion de cabinet médical

> Application web de gestion de cabinet médical : patients, rendez-vous, consultations, ordonnances, facturation, pharmacie et laboratoire.
> Projet personnel réalisé en **2026** pour appliquer React avec un back-end **Python** et une base de données **NoSQL (MongoDB)**.

🔒 **Le code source est privé.** Ce dépôt présente le projet (fonctionnalités, sécurité, technologies, captures d'écran). Une démonstration ou un accès au code peut être organisé sur demande : voir la section [Contact](#contact).

> ℹ️ Toutes les données affichées dans les captures d'écran (patients, médecins, factures…) sont **fictives**.

---

## Aperçu

MediCare centralise la gestion quotidienne d'un cabinet médical dans une seule interface : un tableau de bord avec les indicateurs clés, le suivi des patients et des médecins, la planification des rendez-vous, le déroulement d'une consultation, la rédaction des ordonnances, la facturation, le stock de la pharmacie et les analyses du laboratoire.

Le projet associe un **front-end React / TypeScript** et une **API Python** avec **MongoDB**, sécurisée par authentification **JWT** et gestion des **rôles**.

## Captures d'écran

<table>
  <tr>
    <td><img src="screenshots/01-tableau-de-bord.png" alt="Tableau de bord" width="400"></td>
    <td><img src="screenshots/02-patients.png" alt="Liste des patients" width="400"></td>
  </tr>
  <tr>
    <td align="center">Tableau de bord</td>
    <td align="center">Gestion des patients</td>
  </tr>
  <tr>
    <td><img src="screenshots/06-consultation.png" alt="Consultation" width="400"></td>
    <td><img src="screenshots/07-ordonnances.png" alt="Ordonnances" width="400"></td>
  </tr>
  <tr>
    <td align="center">Consultation</td>
    <td align="center">Ordonnances</td>
  </tr>
  <tr>
    <td><img src="screenshots/08-facturation.png" alt="Facturation" width="400"></td>
    <td><img src="screenshots/09-pharmacie.png" alt="Pharmacie" width="400"></td>
  </tr>
  <tr>
    <td align="center">Facturation</td>
    <td align="center">Pharmacie</td>
  </tr>
</table>

<details>
<summary><b>Voir plus de captures (6)</b></summary>
<br>

<table>
  <tr>
    <td><img src="screenshots/03-medecins.png" alt="Médecins" width="400"></td>
    <td><img src="screenshots/04-rendez-vous-liste.png" alt="Rendez-vous en liste" width="400"></td>
  </tr>
  <tr>
    <td align="center">Médecins</td>
    <td align="center">Rendez-vous (vue liste)</td>
  </tr>
  <tr>
    <td><img src="screenshots/05-rendez-vous-calendrier.png" alt="Rendez-vous en calendrier" width="400"></td>
    <td><img src="screenshots/10-laboratoire.png" alt="Laboratoire" width="400"></td>
  </tr>
  <tr>
    <td align="center">Rendez-vous (vue calendrier)</td>
    <td align="center">Laboratoire</td>
  </tr>
  <tr>
    <td><img src="screenshots/11-parametres-profil.png" alt="Paramètres du profil" width="400"></td>
    <td><img src="screenshots/12-parametres-securite.png" alt="Paramètres de sécurité" width="400"></td>
  </tr>
  <tr>
    <td align="center">Paramètres : profil et apparence</td>
    <td align="center">Paramètres : sécurité et notifications</td>
  </tr>
</table>

</details>

## Fonctionnalités

### 📊 Tableau de bord
- Indicateurs clés : nombre de patients, rendez-vous du jour, médecins actifs et revenus du mois
- Graphique des **rendez-vous et revenus** sur 7 mois
- Répartition des consultations **par spécialité**
- Recherche globale, notifications et **mode clair / sombre**

### 🧑‍🤝‍🧑 Patients et médecins
- Liste des patients avec recherche, filtre, pagination, statut (actif, nouveau, inactif) et actions (consulter, modifier, supprimer)
- Ajout d'un nouveau patient
- Fiches des médecins : spécialité, disponibilité (disponible, en consultation, absent), nombre de patients, expérience, coordonnées et agenda

### 📅 Rendez-vous
- Deux vues : **liste du jour** et **calendrier hebdomadaire**
- Suivi des statuts : planifié, en attente, en cours, terminé
- Création d'un nouveau rendez-vous

### 🩺 Consultation
- Dossier du patient en consultation avec **alerte d'allergie**
- Constantes vitales : tension, pouls, SpO2, température, poids et IMC
- Symptômes rapportés, diagnostic et **plan de traitement** sous forme de liste de tâches
- Historique récent du patient et accès direct à l'ordonnance et aux examens

### 💊 Ordonnances
- Création d'ordonnances avec médicament, dosage, fréquence, durée et instructions particulières
- Détection des **interactions médicamenteuses**
- Signature électronique, impression et export PDF

### 💶 Facturation
- Graphique des revenus mensuels
- Factures avec montant, part de l'assurance, solde et statut (payé, partiellement payé, en attente, impayé)
- Création d'une nouvelle facture

### 🏥 Pharmacie et laboratoire
- **Pharmacie** : stock par médicament (catégorie, fournisseur, date d'expiration, prix), alertes de stock bas et critique, valeur totale du stock
- **Laboratoire** : demandes d'analyses avec statut (en cours, résultats prêts, urgent), consultation des résultats et export PDF

### ⚙️ Paramètres
- Profil utilisateur, apparence (mode sombre) et langue
- Changement de mot de passe et option d'authentification à deux facteurs
- Préférences de notifications : rappels de rendez-vous, alertes de stock, résultats de laboratoire, rapports financiers

## Sécurité et gestion des rôles

L'accès à l'application repose sur une authentification par **jeton JWT (JSON Web Token)** :

1. À la connexion, le serveur génère un jeton qui agit comme un **badge d'accès virtuel**.
2. Ce jeton contient le **rôle** de l'utilisateur : **Admin**, **Médecin** ou **Réceptionniste**.
3. À chaque requête, le serveur lit le jeton et vérifie le rôle avant de répondre.
4. Si un utilisateur n'a pas le droit d'accéder à une ressource, l'accès est bloqué avec une **erreur 403 (Accès refusé)**.

**Exemple :** si une réceptionniste tente d'ouvrir un dossier médical privé, le serveur lit son jeton, voit son rôle et refuse l'accès.

## Technologies

| Domaine | Technologies |
|---|---|
| Front-end | React, TypeScript, Tailwind CSS |
| Back-end | Python |
| Base de données | MongoDB (NoSQL) |
| Authentification | JWT et gestion des rôles (Admin, Médecin, Réceptionniste) |

## Ce que ce projet m'a permis de pratiquer

- Apprendre **Python** et construire un back-end complet
- Découvrir une base de données **NoSQL** avec MongoDB
- Relier un front-end React / TypeScript à une API
- Mettre en place une **authentification JWT** avec contrôle d'accès par rôle
- Concevoir une interface complète avec tableau de bord, graphiques et mode sombre

## Réalisation

Projet personnel réalisé **seule**, du front-end au back-end.

## Contact

**BELGHAZI Aya** — Développeuse Full Stack

- LinkedIn : [linkedin.com/in/aya-belghazi](https://linkedin.com/in/aya-belghazi/)
- E-mail : ayabelghazi263@gmail.com

---

© 2026 — Tous droits réservés. Le contenu de ce dépôt (textes et images) ne peut pas être réutilisé sans autorisation.