# Registre des findings — Pôle GRC / IAM / Mots de passe & BDD

**Auditeur :** Abdallah SELLAMI  
**Cible autorisée du laboratoire :** 10.10.10.4 (Metasploitable2) — poste d’audit : 10.10.10.5

> Les éléments ci-dessous sont des hypothèses à confirmer dans le périmètre autorisé. Une bannière ou la présence d’un service ne prouve pas à elle seule une authentification faible ni un accès non autorisé. Ne pas tester de mot de passe, compte par défaut ou accès sans autorisation explicite.

| ID | Service / port | Hypothèse à vérifier | Élément de preuve disponible | Statut |
|---|---|---|---|---|
| F-10 | FTP (21), version annoncée vsftpd 2.3.4 | Connexion anonyme éventuellement autorisée | Résultat de scan `ftp-anon` à joindre et dater ; à confirmer par configuration ou test approuvé | À valider |
| F-11 | SSH (22) | Politique de comptes et d’authentification potentiellement faible | Bannière OpenSSH 4.7p1 ; ne démontre pas l’existence de comptes par défaut | À valider |
| F-12 | MySQL (3306), version annoncée 5.0.51a | Accès root potentiellement insuffisamment protégé | Bannière de service ; ne démontre pas l’absence de mot de passe | À valider |
| F-13 | PostgreSQL (5432), version annoncée 8.3 | Comptes ou règles d’accès potentiellement faibles | Bannière de service ; ne démontre pas qu’un compte par défaut fonctionne | À valider |
| F-14 | VNC (5900) | Protocole ou configuration d’authentification obsolète | Type de sécurité annoncé `VNC Authentication (2)` ; vérifier la configuration et le protocole sans essai de mots de passe | À valider |
| F-15 | Samba (139/445) | Partages ou session anonyme potentiellement accessibles | `message_signing disabled` ne prouve pas une session anonyme ; joindre une preuve d’accès autorisé aux partages | À valider |
| F-16 | Système (post-privesc) | Politique de mots de passe / stockage de secrets à examiner | À documenter uniquement par revue de configuration autorisée ; ne pas extraire ni casser des empreintes | À valider |

---

### Gabarit détaillé par finding confirmé (à dupliquer pour chaque F-xx)

**F-xx — [Titre factuel]**
- **Criticité / CVSS :** [score et vecteur justifiés par les impacts constatés]
- **Description :** [condition constatée, périmètre et prérequis]
- **Preuve :** [commande de vérification non intrusive, sortie expurgée et horodatée, ou référence à une capture]
- **Impact métier MediSûr :** [conséquence plausible, sans extrapolation]
- **Remédiation :** [mesure corrective et méthode de vérification après correction]
- **Référence :** [contrôle ISO/IEC 27001 applicable et recommandation ANSSI pertinente]

### Consignes de preuve

- Limiter les vérifications à la cible et aux comptes explicitement autorisés.
- Ne pas inclure de secrets, mots de passe, données personnelles ou empreintes de mots de passe dans le dépôt.
- Conserver les preuves dans un emplacement approuvé, expurger les informations sensibles et distinguer les observations des hypothèses.
- Ne pas attribuer une CVE ou un score CVSS sur la seule base d’une bannière ; confirmer le produit, la version et les conditions d’exposition.
