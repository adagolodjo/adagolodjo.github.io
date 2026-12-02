---
layout: page
title: Ajouter un solveur à LibreOffice Calc
subtitle: Tutoriel — Analyse numérique et optimisation
permalink: /teaching/courses/analyse-numerique/solveur-libreoffice/
track: maths
page_kind: course-tutorial
---

<div class="course-hero">
  <div class="course-hero-content">
    <h1>{% include ph.html name="wrench" %} Solveur LibreOffice</h1>
    <p class="subtitle">Activer le solveur non linéaire dans Calc, puis le tester pas à pas</p>
    <div class="hero-badges">
      <span class="hero-badge">{% include ph.html name="timer" %} 15 à 30 min</span>
      <span class="hero-badge">{% include ph.html name="desktop" %} Linux · macOS · Windows</span>
    </div>
  </div>
</div>

<p><a href="{{ '/teaching/courses/analyse-numerique/' | relative_url }}">← Retour au cours Analyse numérique : Optimisation</a></p>

## 0. De quoi a-t-on besoin ?

LibreOffice Calc contient déjà un solveur. Il propose plusieurs **moteurs** :

| Moteur | Pour quels problèmes |
|---|---|
| Solveur linéaire (LibreOffice / CoinMP) | Objectif et contraintes **linéaires** |
| **Algorithme évolutif DEPS** | Problèmes **non linéaires** |
| **Algorithme évolutif SCO** | Problèmes **non linéaires** |
| Solveur non linéaire Swarm (expérimental) | À éviter pour un compte rendu |

Les moteurs DEPS et SCO viennent de l'extension **Solver for Nonlinear Programming** (NLPSolver), qui a besoin de **Java**.

## 1. Vérifier ce qui est déjà installé

1. Ouvrir un classeur Calc.
2. Menu **Outils → Solveur…**
3. Cliquer sur **Options…** et ouvrir la liste **Moteur du solveur**.

Si **DEPS** et **SCO** apparaissent dans la liste, passez directement à la [section 4](#4-exemple-guidé). Sinon, suivez les sections 2 et 3.

## 2. Installer et activer Java

### 2.1 Installer Java

**Windows et macOS.** Télécharger un JDK, par exemple sur [adoptium.net](https://adoptium.net/), puis l'installer. La version de Java doit correspondre à celle de votre ordinateur et de votre LibreOffice :

| Ordinateur | Version à choisir |
|---|---|
| Mac Apple Silicon (M1, M2, M3, M4…) | macOS **aarch64** |
| Mac Intel | macOS **x64** |
| Windows 64 bits | Windows **x64** |

**Linux (Ubuntu / Debian).**

```bash
sudo apt update
sudo apt install default-jre libreoffice-java-common libreoffice-nlpsolver
```

### 2.2 Activer Java dans LibreOffice

1. Ouvrir les réglages :
   - macOS : **LibreOffice → Préférences** (ou **Réglages**) **→ LibreOffice → Avancé**
   - Windows et Linux : **Outils → Options → LibreOffice → Avancé**
2. Activer l'option **Utiliser un environnement d'exécution Java**.
3. Choisir la version de Java dans la liste, puis valider par **OK**.
4. **Quitter complètement** LibreOffice puis le relancer.

## 3. Installer l'extension si elle manque

1. Menu **Outils → Extensions** (gestionnaire des extensions).
2. Chercher **Solver for Nonlinear Programming** (le nom peut être traduit).

Si elle n'est pas dans la liste :

- **Linux** : installer le paquet `libreoffice-nlpsolver` (voir 2.1).
- **Windows et macOS** : l'extension est normalement fournie avec LibreOffice. Relancer le programme d'installation (sous Windows, choisir *Modifier* et cocher le composant s'il est proposé), ou réinstaller une version récente depuis [libreoffice.org](https://fr.libreoffice.org/download/telecharger-libreoffice/).

Redémarrer LibreOffice et refaire la vérification de la section 1.

## 4. Exemple guidé

**Problème :** fabriquer une boîte de conserve cylindrique contenant au moins 1000 cm³ avec le moins de métal possible. On cherche le rayon `r` et la hauteur `h`.

### 4.1 Préparer la feuille

| Cellule | Contenu |
|---|---|
| A1 / B1 | `Rayon r (cm)` / `3` |
| A2 / B2 | `Hauteur h (cm)` / `8` |
| A3 / B3 | `Volume (cm³)` / `=PI()*B1^2*B2` |
| A4 / B4 | `Surface (cm²)` / `=2*PI()*B1^2+2*PI()*B1*B2` |

### 4.2 Remplir le solveur

1. Menu **Outils → Solveur…**
2. **Cellule cible** : `B4`.
3. **Optimiser le résultat à** : **Minimum**.
4. **Par modification de cellules** : `B1:B2`.
5. **Conditions de limitation**, une ligne par condition :

| Référence de cellule | Opérateur | Valeur |
|---|---|---|
| `B1` | ≥ | `1` |
| `B1` | ≤ | `20` |
| `B2` | ≥ | `1` |
| `B2` | ≤ | `40` |
| `B3` | ≥ | `1000` |

{:start="6"}
6. Cliquer sur **Options…**, choisir **Algorithme évolutif DEPS** dans **Moteur du solveur**, puis **OK**.
7. Cliquer sur **Résoudre**. Quand le calcul est terminé, choisir de **conserver le résultat**.

### 4.3 Résultat attendu

| Grandeur | Valeur approximative |
|---|---|
| Rayon `r` | 5,42 cm |
| Hauteur `h` | 10,84 cm |
| Surface minimale | 553,6 cm² |
| Volume | 1000 cm³ |

On retrouve le résultat théorique `h = 2r`.

## 5. Bien utiliser DEPS et SCO

- **Bornez toutes les variables** (un minimum et un maximum), comme dans l'exemple.
- **Évitez les contraintes d'égalité** : ces algorithmes les gèrent mal et peuvent rendre un résultat non optimal, différent d'un essai à l'autre. Quand l'optimum se trouve sur la limite, remplacez `=` par `≥` ou `≤` (du bon côté), puis vérifiez que la contrainte est bien atteinte.
- **Relancez plusieurs fois** : ces méthodes utilisent du hasard. Si les résultats diffèrent, resserrez les bornes et gardez le meilleur.
- **Vérifiez toujours** le résultat : contraintes respectées, valeurs réalistes.
- Pour un problème **linéaire**, préférez le solveur linéaire.

## 6. Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| DEPS et SCO absents de la liste | Java inactif ou extension manquante | Sections 2 et 3 |
| Aucun Java proposé dans les réglages | Version de Java incompatible (par exemple x64 sur Apple Silicon) | Installer la bonne version, puis redémarrer LibreOffice |
| Résultats différents à chaque essai | Contrainte d'égalité ou bornes trop larges | Section 5 |
| Le solveur ne trouve pas de solution | Contraintes incompatibles, formule erronée, bornes mal choisies | Tester à la main un point qui respecte toutes les contraintes |
