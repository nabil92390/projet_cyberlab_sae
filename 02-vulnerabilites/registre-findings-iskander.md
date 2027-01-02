# Registre des findings — Pôle Infrastructure & Services réseau

**Auditeur :** Iskander MOUSSAOUI
**Cible autorisée :** Metasploitable 2 — instance initiale 10.10.10.4 (F-20), réinstanciée en 10.10.10.5 le 2027-01-02 (F-21 et suivants) — poste d'audit : 10.10.10.3
**Réseau :** `HomeLab-NAT` (isolé, aucun accès Internet/pont)

> Les versions sont confirmées par le scan nmap (`01-reconnaissance/recon_nmap.txt`).
> Les CVE sont des hypothèses validées par `searchsploit` puis par l'exploitation
> réussie. Une bannière seule ne prouve pas une vulnérabilité. Les empreintes de
> mots de passe ne sont pas committées (captures complètes conservées hors dépôt).

| ID | Service / Port | Vulnérabilité | Famille | CVSS v3.1 | Criticité | Pilote | Statut |
|---|---|---|---|---|---|---|---|
| F-20 | Samba 3.0.20 (139/445) | Injection de commande `username map script` (CVE-2007-2447) | Réseau | [à relever NVD] | Critique | Iskander | **Exploité / root (2027-01-01)** |
| F-21 | vsftpd 2.3.4 (21) | Backdoor dans le paquet (CVE-2011-2523) + FTP anonyme | Réseau | [à relever] | Critique | Iskander | **Exploité / root (2027-01-02)** |
| F-22 | bindshell (1524) | Shell root en écoute, sans authentification | Réseau | [à relever] | Critique | Iskander | À exploiter |
| F-23 | distccd (3632) | Exécution de commande distante (CVE-2004-2687) | Réseau | [à relever] | Élevée | Iskander | À exploiter |
| F-24 | UnrealIRCd (6667/6697) | Backdoor (CVE-2010-2075), sous-version à confirmer | Réseau | [à relever] | Élevée | Iskander | À confirmer |
| F-25 | Ruby DRb (8787) | Exécution de code via objets distribués | Réseau | [à relever] | Élevée | Iskander | À exploiter |
| F-26 | NFS (2049) | Export `no_root_squash` → privesc root | Réseau / Privesc | [à relever] | Élevée | Iskander | À énumérer |
| F-27 | r-services (512/513/514) | Confiance `.rhosts`, accès sans mot de passe, flux en clair | Réseau | [à relever] | Élevée | Iskander | À tester |
| F-28 | Telnet/FTP (23/21/2121) | Protocoles en clair, identifiants interceptables | Réseau | [à relever] | Moyenne | Iskander | À démontrer |
| F-29 | BIND 9.4.2 / ProFTPD 1.3.1 / java-rmi / Postfix VRFY | Services obsolètes, surface excessive, énumération de comptes | Réseau | [à relever] | Moyenne | Iskander | À documenter |

## Constat de gouvernance (angle MediSûr)

Le serveur hébergeant les données patients expose une quinzaine de services
réseau, plusieurs en clair et plusieurs offrant un accès distant non authentifié.
Aucune segmentation, aucun filtrage périmétrique. La surface d'attaque est
disproportionnée au regard du besoin métier. Référentiels : ISO/IEC 27001
(A.8 gestion des actifs, A.13 sécurité des communications), guide d'hygiène ANSSI
(réduction de la surface d'exposition, cloisonnement réseau).
