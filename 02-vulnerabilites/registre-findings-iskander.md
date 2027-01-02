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
| F-20 | Samba 3.0.20 (139/445) | Injection de commande `username map script` (CVE-2007-2447) | Réseau | 8.8 (Rapid7) | Critique | Iskander | **Exploité / root (2027-01-01)** |
| F-21 | vsftpd 2.3.4 (21) | Backdoor dans le paquet (CVE-2011-2523) + FTP anonyme | Réseau | 9.8 (NVD) | Critique | Iskander | **Exploité / root (2027-01-02)** |
| F-22 | bindshell (1524) | Shell root en écoute, sans authentification | Réseau | 9.8 (dérivé) | Critique | Iskander | À exploiter |
| F-23 | distccd (3632) | Exécution de commande distante (CVE-2004-2687) | Réseau | 9.8 (Tenable) | Élevée | Iskander | À exploiter |
| F-24 | UnrealIRCd (6667/6697) | Backdoor (CVE-2010-2075), sous-version à confirmer | Réseau | 7.3 (Rapid7) | Élevée | Iskander | À confirmer |
| F-25 | Ruby DRb (8787) | Exécution de code via objets distribués | Réseau | 9.8 (dérivé) | Élevée | Iskander | À exploiter |
| F-26 | NFS (2049) | Export `no_root_squash` → privesc root | Réseau / Privesc | 9.8 (dérivé) | Critique | Iskander | **Exploité / root (2027-01-02)** |
| F-27 | r-services (512/513/514) | Confiance `.rhosts`, accès sans mot de passe, flux en clair | Réseau | 8.1 (dérivé) | Élevée | Iskander | À tester |
| F-28 | Telnet/FTP (23/21/2121) | Protocoles en clair, identifiants interceptables | Réseau | 6.5 (dérivé) | Moyenne | Iskander | À démontrer |
| F-29 | BIND 9.4.2 / ProFTPD 1.3.1 / java-rmi / Postfix VRFY | Services obsolètes, surface excessive, énumération de comptes | Réseau | N/A (gouvernance) | Moyenne | Iskander | À documenter |

## Sources des scores CVSS

Les CVE anciennes ci-dessous n'ont pas de CVSS v3 publié par le NVD lui-même
(il ne l'a jamais calculé) : j'indique la source exacte de chaque score.

- **Scores sourcés (éditeurs / NVD) :**
  - F-21 vsftpd CVE-2011-2523 : **9.8** (NVD, `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`), v2 = 10.0.
  - F-23 distccd CVE-2004-2687 : **9.8** (Tenable, v3.0), v2 NVD = 9.3.
  - F-24 UnrealIRCd CVE-2010-2075 : **7.3** (Rapid7, v3.1), v2 NVD = 7.5.
  - F-20 Samba CVE-2007-2447 : le NVD n'a **pas** publié de v3 (v2 NVD = 6.0). Estimations tierces v3.1 de **7.3** (Tenable) à **8.8** (Rapid7). Valeur retenue 8.8, à arbitrer en équipe et à citer avec sa source.
- **Scores dérivés (pas de CVE, vecteur calculé par nos soins, à valider) :**
  - F-22 bindshell, F-25 Ruby DRb, F-26 NFS : **9.8** (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, compromission réseau non authentifiée).
  - F-27 r-services : **8.1** (selon la configuration `.rhosts`).
  - F-28 protocoles en clair : **6.5** (impact centré sur la confidentialité).
  - F-29 : constat de gouvernance, non scoré en CVSS.

## Constat de gouvernance (angle MediSûr)

Le serveur hébergeant les données patients expose une quinzaine de services
réseau, plusieurs en clair et plusieurs offrant un accès distant non authentifié.
Aucune segmentation, aucun filtrage périmétrique. La surface d'attaque est
disproportionnée au regard du besoin métier. Référentiels : ISO/IEC 27001
(A.8 gestion des actifs, A.13 sécurité des communications), guide d'hygiène ANSSI
(réduction de la surface d'exposition, cloisonnement réseau).
