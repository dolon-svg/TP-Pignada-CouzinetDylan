| Service | Composant de Pignada | Données qu'il contient ou manipule | Adresse sur le poste | Volume |
|---|---|---|---|---|
| proxy | | | | |
| api | | | | |
| db | | | | |
| stockage | | | | |# TP 2 : sécurité des données et des applications

Dylan Couzinet

## Exercice 1 : lancer l'application et repérer ses composants

| Service | Composant de Pignada | Données qu'il contient ou manipule | Adresse sur le poste | Volume |
|---|---|---|---|---|
| proxy | Frontal de l'application WEB et API | Toutes les requêtes et réponses : identifiants, mots de passe et jetons | `127.0.0.1:8080` (HTTP), `127.0.0.1:8443` | Aucun |
| api | Application web et API de suivi | Identifiants et mots de passe à la connexion, jetons, photos de preuve envoyées, données des clients et des colis ; | Aucune, joignable uniquement à travers `proxy` | Aucun |
| db | Base de données managée | Clients (nom, téléphone, adresse), comptes utilisateurs et empreintes de mots de passe, historique des livraisons | Joignable uniquement depuis les autres conteneurs | `pignada_db-donnees` |
| stockage | Stockage objet (Cloud), compartiment `pignada-preuves` | Photos de preuve de livraison, bons de livraison scannés | `127.0.0.1:8333` | `pignada_stockage-donnees` |

### Composants de Pignada non reproduits dans l'application
- **Au siège** : l'annuaire Active Directory + l'ERP + le serveur de fichiers
- **En SaaS** : la messagerie + synchronisation des mots de passe entre l'annuaire et la messagerie
- **Entre le siège et le Cloud** : le tunnel VPN
- **Côté fournisseur Cloud** : la console d'administration +  les machines virtuelles de l'API

