# 🛡️ Tableau de bord d'investigation numérique — Affaire TechCorp

Application interactive développée avec [Streamlit](https://streamlit.io/) pour centraliser, analyser et présenter les preuves numériques collectées dans le cadre de l'enquête **TechCorp**. Le tableau de bord intègre également une génération automatisée de rapports d'analyse grâce à l'API **Gemini 2.5 Flash**.

## 📂 Structure du projet

| Élément | Description |
| :--- | :--- |
| `main.py` | Point d'entrée principal de l'application Streamlit |
| `windows_usb.py` | Module d'analyse des artefacts système Windows et des périphériques USB |
| `linux.py` | Module d'analyse des journaux et artefacts système Linux |
| `pcap.py` | Module d'analyse des captures de trafic réseau (PCAP) |
| `mobile_nlp.py` | Module d'analyse de données mobiles et de traitement automatique du langage naturel |
| `gemini_client.py` | Client d'intégration de l'API Gemini 2.5 Flash pour l'assistance à la rédaction |
| `rapport_final.py` | Module de synthèse et de génération du rapport final |
| `requirements.txt` | Liste des dépendances Python nécessaires au projet |
| `.streamlit/` | Configuration de l'interface et du thème visuel Streamlit |
| `assets/` | Ressources graphiques et fichiers visuels de l'application |
| `.gitignore` | Liste des fichiers et dossiers exclus du dépôt (notamment `.env` et `venv`) |

## ⚙️ Prérequis

* **Python 3** installé sur votre machine
* Une **clé API Gemini** (obtenue gratuitement via Google AI Studio)

## 🚀 Installation et configuration

### 1. Récupérer le projet

Téléchargez les fichiers du dépôt (via le bouton **Code → Télécharger le ZIP**) ou clonez le dépôt :

```bash
git clone [https://github.com/iboutoucha1130-lab/NOM_DU_DEPOT.git](https://github.com/iboutoucha1130-lab/NOM_DU_DEPOT.git)
cd NOM_DU_DEPOT
```

### 2. Créer et activer un environnement virtuel

L'environnement virtuel permet d'isoler les bibliothèques du projet de votre installation Python principale.

**Sur Windows :**

```bash
python -m venv venv
venv\Scripts\activate
```

**Sur Linux / macOS :**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer la clé API Gemini

La génération automatisée des rapports repose sur le modèle **Gemini 2.5 Flash**. Pour activer cette fonctionnalité :

1. Créez une clé API depuis Google AI Studio.
2. À la racine du projet, créez un fichier nommé exactement `.env`.
3. Ajoutez la ligne suivante en remplaçant la valeur par votre clé personnelle :

```env
GEMINI_API_KEY="votre_cle_api_ici"
```

> **Note de sécurité :** Le fichier `.env` est répertorié dans `.gitignore` afin qu'aucune clé privée ne soit jamais exposée publiquement sur GitHub.

## ▶️ Lancement de l'application

Une fois les dépendances installées et le fichier `.env` configuré, démarrez le tableau de bord avec la commande suivante :

```bash
streamlit run main.py
```

L'interface s'ouvrira automatiquement dans votre navigateur par défaut.

## 🔒 Confidentialité et bonnes pratiques

* Ne partagez jamais le contenu de votre fichier `.env` ni vos clés API dans un dépôt public.
* N'ajoutez pas le dossier `venv/` au dépôt afin de conserver un projet léger et propre.

## 👤 Auteur

* **Ismail Boutoucha** — [@iboutoucha1130-lab](https://github.com/iboutoucha1130-lab)