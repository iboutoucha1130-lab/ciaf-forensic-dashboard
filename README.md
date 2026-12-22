# C.I.A.F. — Console Interactive d'Analyse Forensique

Plateforme d'investigation numérique développée avec Streamlit permettant de centraliser, corréler et documenter l'analyse de preuves numériques multi-sources (poste Windows, périphérique USB, serveur Linux, capture réseau PCAP et communications mobiles).

Le projet s'appuie sur le cas d'étude fictif **TechCorp — Fuite de données Projet Orion (dossier #2026-TC)** et intègre une assistance par IA générative (Google Gemini) pour structurer la rédaction des rapports d'expertise. L'IA est utilisée exclusivement comme aide à la synthèse et à l'interprétation des éléments factuels extraits.

---

## Aperçu de l'interface

### Tableau de bord principal
![Tableau de bord C.I.A.F.](screenshots/dashboard.png)

### Pôle Windows & USB
![Pôle Windows et USB](screenshots/windows_usb.png)

### Pôle Serveur Linux
![Pôle Serveur Linux](screenshots/linux.png)

### Pôle Réseau (PCAP)
![Pôle Réseau PCAP](screenshots/pcap.png)

### Pôle Mobile & NLP (IA)
![Pôle Mobile et NLP](screenshots/mobile_nlp.png)

### Rapport Final consolidé
![Rapport Final C.I.A.F.](screenshots/rapport_final.png)

---

## Architecture fonctionnelle

L'application est organisée autour de cinq modules accessibles depuis le menu latéral :

| Section | Script | Sources traitées | Analyses principales |
| :--- | :--- | :--- | :--- |
| Tableau de bord | `main.py` | Synthèse globale | Indicateurs clés de l'enquête, niveau d'alerte et répartition des pôles d'intervention |
| Windows & USB | `windows_usb.py` | Exports CSV (Autopsy 4.22.1, FTK Imager) et fichiers TXT d'empreintes | Historique web, accès récents, périphériques USB, exécution de programmes, traces de dissimulation, vérification MD5/SHA-1 et rapport IA |
| Serveur Linux | `linux.py` | `.bash_history` extrait de `serveur-pivot-bash.img` (EXT4) | Catégorisation des commandes (reconnaissance, staging, exfiltration, scripts, destruction de preuves), empreintes MD5/SHA-1/SHA-256, chaîne de garde et export PDF |
| Réseau & PCAP | `pcap.py` | Captures réseau `.pcap` (`reseau.pcap`) via Scapy | Détection des sessions FTP critiques, transferts `RETR`/`STOR`, identifiants en clair, indicateurs de compromission (IoC), chaîne de garde et rapport IA |
| Mobile & NLP (IA) | `mobile_nlp.py` | Base SQLite WhatsApp (`msgstore.db`) et notes vocales (`.opus`, `.ogg`, `.m4a`) | Détection NLP de langage codé, transcription ASR locale avec OpenAI Whisper (`tiny`, exécution CPU), empreintes d'intégrité, chaîne de garde et rapport IA |
| Rapport Final | `rapport_final.py` | Consolidation multi-pôles (CSV, TXT, DB, OGG, PCAP) | Validation par pôle, corrélation globale des artefacts, génération du rapport de synthèse via Gemini (`gemini-2.5-flash`) et export PDF (FPDF) |

---

## Conformité méthodologique

Les modules d'analyse suivent les principes de la norme **ISO/IEC 27037:2012** relative au traitement des preuves numériques :

1. **Identification** : localisation documentée des artefacts et des sources cibles.
2. **Collecte** : extraction réalisée sans altération des supports originaux.
3. **Acquisition** : calcul et vérification des empreintes cryptographiques (MD5, SHA-1, SHA-256 selon le module).
4. **Préservation** : génération d'une chaîne de garde (*Chain of Custody*) traçant chaque étape de l'analyse.

---

## Prérequis techniques

- **Python 3.x** (recommandé dans un environnement virtuel `venv`).
- **FFmpeg** installé et présent dans le `PATH` système — requis par OpenAI Whisper pour décoder les fichiers audio `.ogg`, `.opus` et `.m4a` dans le module Mobile.
- **Clé API Google Gemini** (`GEMINI_API_KEY`) — requise pour les fonctionnalités de génération automatisée de rapports.

---

## Installation et exécution

### 1. Cloner le dépôt

```bash
git clone [https://github.com/iboutoucha1130-lab/ciaf-forensic-dashboard.git](https://github.com/iboutoucha1130-lab/ciaf-forensic-dashboard.git)
cd ciaf-forensic-dashboard
```

### 2. Créer et activer l'environnement virtuel

Sous Windows (PowerShell) :

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Sous Linux / macOS :

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Installer les dépendances Python

```bash
pip install -r requirements.txt
```

### 4. Installer FFmpeg (module Mobile / Whisper)

- **Windows (PowerShell)** : `winget install --id Gyan.FFmpeg -e` (redémarrer le terminal après installation).
- **Linux (Debian / Ubuntu)** : `sudo apt update && sudo apt install ffmpeg`
- **macOS (Homebrew)** : `brew install ffmpeg`

Vérification :

```bash
ffmpeg -version
```

### 5. Configurer la clé API Gemini

Créer un fichier `.env` à la racine du projet (ce fichier est exclu du suivi Git par `.gitignore`) :

```text
GEMINI_API_KEY=votre_cle_api_gemini
```

### 6. Lancer l'application

```bash
streamlit run main.py
```

L'interface s'ouvre par défaut à l'adresse `http://localhost:8501`.

---

## Structure du dépôt

```text
ciaf-forensic-dashboard/
├── .streamlit/
│   └── config.toml
├── assets/
│   ├── Reseau & Serveur/
│   ├── Windows/
│   └── all/
├── screenshots/
├── .gitignore
├── README.md
├── gemini_client.py
├── linux.py
├── main.py
├── mobile_nlp.py
├── pcap.py
├── rapport_final.py
├── requirements.txt
└── windows_usb.py
```

---

## Données de démonstration et confidentialité

Le dossier `assets/` regroupe uniquement des artefacts légers (exports CSV, historiques texte, empreintes de hash et fichiers de chaîne de garde) permettant de tester les interfaces. Les fichiers volumineux ou sensibles (images disque `.vhd`, `.e01`, `.img`, captures `.pcap`, bases `.db`, fichiers audio `.ogg`, environnement virtuel `venv/` et fichiers `.env` / `secrets.toml`) sont exclus du dépôt via `.gitignore`.

## Déploiement sur Streamlit Community Cloud

Pour exécuter le projet sur Streamlit Community Cloud avec la transcription audio active, ajouter un fichier `packages.txt` à la racine du dépôt contenant la ligne `ffmpeg`, et déclarer `GEMINI_API_KEY` dans la section *Secrets* de l'application (jamais dans le dépôt Git).

---

## Auteur

Dépôt maintenu par [iboutoucha1130-lab](https://github.com/iboutoucha1130-lab).
