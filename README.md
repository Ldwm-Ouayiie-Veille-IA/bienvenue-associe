# Mode d'emploi — Veilles quotidiennes & podcast

> Bienvenue. Ce document t'explique comment lire, commenter et influencer les veilles que Claude produit chaque jour. Pas de jargon, pas de ligne de commande. Tout se fait depuis ton téléphone.

---

## 📑 Sommaire

1. [Ce que tu reçois chaque semaine](#1-ce-que-tu-reçois-chaque-semaine)
2. [Installation (3 minutes, une seule fois)](#2-installation-3-minutes-une-seule-fois)
3. [Lire une veille](#3-lire-une-veille)
4. [Réagir ou commenter une veille](#4-réagir-ou-commenter-une-veille)
5. [Corriger un fichier toi-même](#5-corriger-un-fichier-toi-même)
6. [Influencer les prochaines veilles 🎯](#6-influencer-les-prochaines-veilles-le-plus-important-)
7. [Règles du jeu](#7-règles-du-jeu)
8. [En cas de souci](#8-en-cas-de-souci)

> 💡 Tape sur une ligne du sommaire pour sauter directement à la section.

---

## 1. Ce que tu reçois chaque semaine

Chaque matin et chaque dimanche, une IA (Claude) produit automatiquement des textes courts sur l'actualité IA dans 8 domaines :

- 🎵 **Musique** — labels, streaming, voix clonée, droits d'auteur
- 🎨 **Art** — cinéma, vidéo, image, arts visuels
- 💼 **Travail** — emploi, syndicats, plans sociaux, nouveaux métiers
- 🏅 **Sport** — fédérations, performance, paris, diffusion
- 📰 **Médias & élections** — deepfakes, plateformes, presse, régulation
- 🎬 **Créateurs** — YouTube, TikTok, Twitch, monétisation
- 🔒 **Cybersécurité** — attaques, défense, IA offensive
- ⚔️ **Défense & guerre** — drones, ciblage, doctrines, conflits

**Rythme :**
- **8 veilles quotidiennes** chaque matin à 9h (Paris) → un petit texte par domaine, les 24h écoulées
- **8 synthèses hebdomadaires** le dimanche soir → ce qu'il faut retenir de la semaine
- **1 script podcast** le lundi matin → prêt à enregistrer, basé sur les 8 hebdos de la veille

Tout est stocké sur GitHub dans l'organisation **`Ldwm-Ouayiie-Veille-IA`**. Pense à GitHub comme à un Google Drive spécialisé : un dossier partagé où tout est daté et gardé.

---

## 2. Installation (3 minutes, une seule fois)

1. **Télécharger l'app GitHub** :
   - 📱 iPhone → App Store → chercher *"GitHub"* → installer
   - 📱 Android → Play Store → chercher *"GitHub"* → installer

2. **Se connecter** avec ton compte GitHub (si tu n'en as pas : créer un compte gratuit sur github.com).

3. **Accepter l'invitation** à rejoindre l'organisation `Ldwm-Ouayiie-Veille-IA` (l'invitation arrive par email).

4. **Activer les notifications** dans l'app (optionnel mais recommandé) → tu seras alerté à chaque nouvelle veille.

---

## 3. Lire une veille

1. Ouvre l'app GitHub 📱
2. Onglet **"Repositories"** en bas
3. Tout en haut, tape le filtre `Ldwm-Ouayiie` → tu vois les 10 repos
4. Choisis le domaine qui t'intéresse, par exemple `veille-musique-ia`
5. Tape sur le dossier **`veille/`** → puis l'année → puis le mois → puis **`journalier/`** (quotidien) ou **`hebdomadaire/`** (synthèse dimanche)
6. Tape sur le fichier du jour (ex: `2026-04-20_quotidien.md`)

💡 **Astuce** : les fichiers `.md` s'affichent comme du texte joliment formaté, pas du code.

---

## 4. Réagir ou commenter une veille

Deux options selon ce que tu veux faire.

### Option A — Lancer une discussion générale

1. Dans le repo, onglet **"Discussions"** (ou icône 💬)
2. Bouton **"New discussion"** (Nouvelle discussion)
3. Titre : `Veille AAAA-MM-JJ — [ton thème]` (ex: `Veille 2026-04-20 — ELVIS Act`)
4. Écris ton commentaire → **Submit**

👉 Utile pour : lancer un débat, proposer un angle d'épisode, poser une question large.

### Option B — Commenter UNE phrase précise

1. Sur l'écran du fichier, tape sur l'icône **"..."** (trois points) en haut à droite
2. Choisis **"View commits"** (voir l'historique)
3. Tape sur le dernier commit
4. Tape sur la ligne qui t'intéresse dans la diff
5. **"Add a line comment"** (ajouter un commentaire de ligne)

👉 Utile pour : corriger un fait, signaler une erreur, réagir à une phrase précise.

---

## 5. Corriger un fichier toi-même

Si tu vois une faute ou un fait erroné, tu peux corriger directement :

1. Ouvre le fichier
2. Tape sur l'icône **crayon ✏️** en haut à droite
3. Modifie le texte
4. En bas, **"Commit changes"** → écris un message court (ex: `fix: corrige nom PDG`) → valider

La modification est immédiatement visible par tous. Pas besoin d'approbation.

---

## 6. Influencer les prochaines veilles (le plus important 🎯)

Chaque repo contient un fichier spécial à sa racine : **`consignes.md`**. Claude le lit **avant chaque run** et applique tes directives en priorité.

**Comment l'utiliser** :

1. Ouvre le repo (ex: `veille-musique-ia`)
2. Dans la liste des fichiers à la racine, tape sur **`consignes.md`**
3. Icône crayon ✏️ en haut à droite
4. Ajoute ta directive sous la bonne rubrique :
   - *Sujets à éviter*
   - *Priorités actuelles*
   - *Corrections factuelles permanentes*
   - *Acteurs à surveiller*
   - *Sources à privilégier / écarter*
   - *Coordination podcast*
5. **Commit changes** → validé

**Exemples de directives efficaces** :

- Sous *Sujets à éviter* : `Ne plus couvrir les communiqués corporate d'UMG sans élément factuel nouveau.`
- Sous *Priorités actuelles* : `Remonter tous les signaux sur l'ELVIS Act cette semaine.`
- Sous *Corrections factuelles* : `Le PDG de Spotify s'appelle Daniel Ek, pas Ek Daniel.`
- Sous *Coordination podcast* : `Épisode "voix clonée" prévu le 15 mai — remonter signaux en priorité.`

👉 **Prise d'effet : dès le prochain run (le lendemain matin à 9h).**

---

## 7. Règles du jeu

- ✅ **Tu peux** : lire, commenter, corriger, éditer les consignes, ouvrir des discussions.
- ❌ **Évite** : supprimer des fichiers, renommer des dossiers, modifier `CLAUDE.md` (sauf si on en parle avant — c'est la config technique).
- 🧘 **Pas de panique** : tout est versionné, tout est réversible. Même une suppression se récupère.

---

## 8. En cas de souci

- Un texte bizarre, une date fausse, Claude qui répète la même info → écris-le dans `consignes.md`, ça sera corrigé au run suivant.
- L'app GitHub qui bug, une invitation perdue, un fichier introuvable → contacte :
  - 📧 **Email** : _(à renseigner)_
  - 📱 **SMS / WhatsApp** : _(à renseigner)_

---

*Tu n'as pas besoin de tout retenir. L'essentiel : **ouvrir l'app, lire, et éditer `consignes.md` quand quelque chose te dérange ou que tu veux pousser un sujet**. Le reste viendra naturellement.*
