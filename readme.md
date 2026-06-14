# 🚀 Fyn - Infrastructure

**Lancez toute l'infrastructure des services Fyn avec Docker en une seule commande.**

Ce dépôt centralise la configuration Docker pour déployer l'ensemble des services Fyn (API, Front-Student, Scraper) en environnement de développement ou de production.

---

## 📋 Table des matières

- [📦 Prérequis](#-prérequis)
- [🏗️ Architecture](#structure-du-projet)
- [⚙️ Installation](#️-installation)
- [🔧 Configuration](#-configuration)
- [▶️ Utilisation](#️-utilisation)

---

## 📦 Prérequis

- [Docker](https://docs.docker.com/get-docker/) (version 20.10+ recommandée)
- [Docker Compose](https://docs.docker.com/compose/install/) v2
- Git
- 4 Go de RAM minimum (8 Go recommandés)

---

### Structure du projet

```shell
full-infra/
├── api/                    # Backend principal
├── fronts/
│   └── students/           # Frontend étudiants
├── scraper/                # Service de scraping
├── compose.yml             # Configuration production
├── compose.dev.yml         # Configuration développement
├── .env/                   # Variables dev
├── .env.example/           # Templates
└── .env.prod/              # Variables prod
```

---

## ⚙️ Installation

### 1. **Cloner le dépôt :**

```bash
 git clone https://github.com/Fyn-JobBoard/all fyn-infra
 cd fyn-infra
```

### 2. **Initialiser les sous-modules Git :**

```bash
  git submodule update --init --recursive
```

### 3. **Copier les fichiers de configuration :**

```bash
   cp -r .env.example .env/
```

---

## 🔧 Configuration

### Fichiers d'environnement par service

| Service           | Fichier de développement   | Fichier de production           |
| ----------------- | -------------------------- | ------------------------------- |
| **API**           | `.env/api.env`             | `.env.prod/api.env`             |
| **Front-Student** | `.env/fronts/students.env` | `.env.prod/fronts/students.env` |
| **Scraper**       | `.env/scraper.env`         | `.env.prod/scraper.env`         |

**Éditez ces fichiers avec vos propres valeurs avant de lancer l'infrastructure.**

---

## ▶️ Utilisation

### 🚀 Lancement

#### Mode Développement

Expose tous les ports des services.

```bash
docker compose -f compose.dev.yml up
```

#### Mode Production

N'expose que le port 80 (Front-Student) vers l'hôte.

```bash
docker compose up
```

### 🧹 Nettoyage

```bash
# Arrêter et supprimer conteneurs, réseaux et volumes
docker compose down -v
```

---

## 🏗️ Architecture

### Services inclus

| Service           | Description                     | Port (dev) | Port (prod) |
| ----------------- | ------------------------------- | ---------- | ----------- |
| **API**           | Backend principal               | 3000       | Interne     |
| **Front-Student** | Interface utilisateur étudiants | 5173       | 80          |
| **Scraper**       | Service de collecte de données  | Interne    | Interne     |
