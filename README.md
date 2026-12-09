# Audit d'Intrusion — Groupe Médical MediSûr (CyberLab)
Projet de test d'intrusion sur infrastructure héritée (Metasploitable 2) en environnement isolé (`HomeLab-NAT`).

## Équipe d'audit (Master CDSI Cyberdéfense)
- **Abdallah SELLAMI** — Scrum Master & Pôle GRC / IAM / Mots de passe & Bases de données
- **Iskander MOUSSAOUI** — Pôle Infrastructure & Services réseau
- **Nabil CHAGAH** — Pôle Sécurité Applicative & Web
- **Tronc commun** — Élévation de privilèges (`root`) & Chaîne d'attaque

## Règles de travail
- Périmètre strict : cible unique `10.10.10.XX` sur réseau isolé `HomeLab-NAT` (aucun accès Internet/pont).
- Traçabilité : 1 finding validé = 1 commit dédié + preuve (`id`, capture d'écran) dans `03-exploitation/`.
