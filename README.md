# Portfolio · Rayan Baidah

Portfolio d'étudiant en BTS SIO option SISR : réseaux, systèmes, Active Directory, GLPI, cybersécurité.

Site statique (un seul `index.html`, sans dépendance), hébergé avec GitHub Pages.

## Mettre le site en ligne

1. Crée un dépôt public nommé **`TON-PSEUDO.github.io`** (remplace par ton pseudo GitHub).
2. Dépose dans le dépôt : `index.html`, `README.md`, `cv.pdf` et le dossier `docs/`.
3. Va dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`, puis enregistre.
4. Au bout d'une minute, le site est en ligne sur `https://TON-PSEUDO.github.io`.

## Fichiers PDF à ajouter

Récupère tes PDF depuis ton site Wix et renomme-les exactement comme ci-dessous.

| Fichier | Contenu |
|---|---|
| `cv.pdf` | CV (à la racine du dépôt) |
| `docs/redondance-stp.pdf` | Redondance LAN / Spanning Tree |
| `docs/vlan-packet-tracer.pdf` | Architecture réseau et VLAN |
| `docs/voip-packet-tracer.pdf` | Téléphonie IP (VoIP) sous Cisco Packet Tracer |
| `docs/vlan-routage-inter-vlan-msap.pdf` | VLAN et routage inter-VLAN sous Packet Tracer (MSAP) |
| `docs/ad-ws2025-gpo-securite.pdf` | AD sous Windows Server 2025, GPO et sécurité |
| `docs/ad-ws2016.pdf` | AD sous Windows Server 2016 |
| `docs/ad-gpo.pdf` | Active Directory et stratégies de groupe |
| `docs/profils-itinerants-ad.pdf` | Profils itinérants Active Directory |
| `docs/glpi-installation.pdf` | Installation de GLPI |
| `docs/glpi12-xampp-glpi-agent.pdf` | GLPI 12 sous XAMPP et inventaire avec GLPI Agent |
| `docs/glpi-tickets.pdf` | Gestion des tickets GLPI |
| `docs/wireshark.pdf` | Analyse réseau avec Wireshark |
| `docs/powershell-fichiers.pdf` | Gestion de fichiers avec PowerShell |

## Ajouter un projet

Dans `index.html`, cherche le tableau `const P=[` en bas du fichier et ajoute une ligne sur le même modèle :

```js
{t:"Titre",c:[1,5],d:"Description courte",ctx:"Contexte",tags:["Réseau"],f:"docs/mon-fichier.pdf"},
```

Catégories disponibles : `Réseau`, `Systèmes`, `Support`, `Sécurité`, `Scripts`.

`c` liste les compétences du bloc 1 mobilisées. Le tableau de synthèse E5 du site se met à jour tout seul :

| N° | Compétence |
|---|---|
| 1 | Gérer le patrimoine informatique |
| 2 | Répondre aux incidents et aux demandes d'assistance et d'évolution |
| 3 | Développer la présence en ligne de l'organisation |
| 4 | Travailler en mode projet |
| 5 | Mettre à disposition des utilisateurs un service informatique |
| 6 | Organiser son développement professionnel |
