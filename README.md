# 📱 FridgeTemp Scanner — Guide d'installation et d'utilisation

Application PWA de relevé de températures pour frigidaires et congélateurs de cantine.  
**Données stockées en JSON sur GitHub Gist — aucun hébergeur requis.**

---

## 🚀 Installation rapide (PC / Android)

### Option A — Ouvrir directement dans le navigateur

1. Double-cliquer sur **`index.html`**  
   *(ou glisser-déposer le fichier dans Chrome/Firefox/Edge)*

> ⚠️ Pour que la caméra fonctionne, il faut servir le fichier via HTTP.  
> Utiliser l'**Option B** ci-dessous si la caméra ne s'active pas.

---

### Option B — Serveur local (recommandé pour la caméra + PWA)

**Avec Python (déjà installé sur la plupart des PC) :**

```bash
# Ouvrir un terminal dans le dossier fridgetemp/
python3 -m http.server 8080
# Puis ouvrir dans Chrome : http://localhost:8080
```

**Avec Node.js :**
```bash
npx serve .
```

**Avec VS Code :**  
Installer l'extension **"Live Server"** → clic droit sur `index.html` → *Open with Live Server*

---

### Option C — Installer en PWA sur Android

1. Ouvrir l'app via votre réseau local (ex: `http://192.168.1.X:8080`)  
   ou la déployer gratuitement sur **GitHub Pages** (voir ci-dessous)
2. Dans Chrome Android → menu ⋮ → **"Ajouter à l'écran d'accueil"**
3. L'icône apparaît comme une vraie app !

---

## ☁️ Déploiement gratuit sur GitHub Pages (accès Android partout)

1. Créer un dépôt GitHub (privé ou public)
2. Uploader tous les fichiers du dossier `fridgetemp/`
3. Aller dans **Settings → Pages → Deploy from branch → main**
4. URL générée : `https://votre-user.github.io/votre-repo/`
5. Ouvrir cette URL sur Android → Installer en PWA ✅

---

## ⚙️ Configuration initiale

### 1. Clé API Anthropic (détection automatique par IA)

1. Aller sur [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)
2. Créer une nouvelle clé API
3. La coller dans l'onglet **CONFIG** de l'app → champ *"Clé API Claude"*

### 2. GitHub Gist (stockage JSON des relevés)

1. Aller sur [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Nom : `FridgeTemp`
3. Expiration : choisir selon vos besoins
4. Permissions : cocher uniquement **`gist`**
5. Cliquer **Generate token** → copier le token `ghp_xxx...`
6. Coller dans l'onglet **CONFIG** → *"Token GitHub Personnel"*
7. Cliquer **Tester GitHub** pour vérifier
8. Laisser le champ *Gist ID* vide → un nouveau Gist sera créé automatiquement
9. Sauvegarder ✅

**Le Gist créé sera privé** et accessible sur [gist.github.com](https://gist.github.com)

---

## 📖 Utilisation

### Scanner une température

1. Onglet **SCANNER** → appuyer sur l'écran pour activer la caméra
2. Pointer vers l'afficheur du frigidaire (le numéro doit être visible)
3. Appuyer sur 📸 → l'IA détecte automatiquement :
   - La température affichée
   - Le numéro du frigidaire (1-5)
4. Vérifier / corriger les données si besoin
5. Renseigner le **local / emplacement**
6. Appuyer **✓ Enregistrer**

> Si l'IA ne détecte pas bien, saisir manuellement la température.

### Consulter les relevés

- Onglet **RELEVÉS** → liste chronologique avec filtres par appareil
- ⚠️ Les relevés hors norme apparaissent en orange/rouge

### Exporter les données

- Onglet **EXPORT** → statistiques + export Excel, CSV, ou partage
- Bouton **☁️ Sync GitHub Gist** → sauvegarde dans le cloud

---

## 🌡️ Seuils d'alerte

| Appareil | Seuil normal | Alerte |
|----------|-------------|--------|
| Frigidaires 1-4 | ≤ +4°C | > +6°C |
| Congélateur 5 | ≤ -15°C | > -15°C |

---

## 📂 Structure des fichiers

```
fridgetemp/
├── index.html          ← Application principale
├── manifest.json       ← Configuration PWA
├── sw.js               ← Service Worker (mode hors-ligne)
├── icons/
│   ├── icon-192.png    ← Icône PWA
│   └── icon-512.png    ← Icône PWA grande
└── README.md           ← Ce fichier
```

---

## 🔒 Confidentialité

- Votre clé API Anthropic et votre token GitHub sont stockés **uniquement dans votre navigateur** (localStorage)
- Les données sont envoyées à Anthropic uniquement pour l'analyse des photos
- Le Gist GitHub est **privé** par défaut
- Aucun serveur intermédiaire n'est impliqué

---

*FridgeTemp v2.0 — PWA · GitHub Gist Storage · Claude AI Vision*
