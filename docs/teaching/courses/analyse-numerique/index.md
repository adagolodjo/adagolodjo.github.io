---
layout: page
title: Analyse numérique - Optimisation
subtitle: Méthodes numériques et d'optimisation pour l'ingénierie
permalink: /teaching/courses/analyse-numerique/
image: /assets/images/projects/analyse-numerique.jpg
track: maths
---


<div class="course-hero">
  <div class="course-hero-content">
    <h1>{% include ph.html name="chart-bar" %} Analyse numérique : Optimisation</h1>
    <p class="subtitle">Méthodes numériques et d'optimisation pour l'ingénierie</p>
    <div class="hero-badges">
      <span class="hero-badge">{% include ph.html name="graduation-cap" %} Niveau Graduate</span>
      <span class="hero-badge">{% include ph.html name="timer" %} 16h TP</span>
      <span class="hero-badge">{% include ph.html name="target" %} Optimisation</span>
      <span class="hero-badge">{% include ph.html name="hash" %} Méthodes numériques</span>
    </div>
  </div>
</div>

<nav class="course-nav">
  <div class="nav-links">
    <a href="#presentation" class="nav-link active">{% include ph.html name="clipboard-text" %} Présentation</a>
    <a href="#objectifs" class="nav-link">{% include ph.html name="target" %} Objectifs</a>
    <a href="#projet" class="nav-link">{% include ph.html name="flask" %} Projet</a>
    <a href="#planning" class="nav-link">{% include ph.html name="calendar-blank" %} Planning</a>
    <a href="#evaluation" class="nav-link">{% include ph.html name="chart-bar" %} Évaluation</a>
    <a href="#ressources" class="nav-link">{% include ph.html name="books" %} Ressources</a>
    <a href="#contact" class="nav-link">{% include ph.html name="phone" %} Contact</a>
  </div>
</nav>

<section id="presentation" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="clipboard-text" %}</div>
    <h2 class="section-title">Présentation du cours</h2>
  </div>
  
  <p style="font-size: 1.1rem; line-height: 1.7; color: #555; margin-bottom: 2rem;">
    Ce cours de travaux pratiques explore les méthodes d'analyse numérique et d'optimisation appliquées aux problèmes d'ingénierie. Les étudiants apprendront à résoudre numériquement des problèmes complexes, à implémenter des algorithmes d'optimisation et à analyser leur performance. Une approche pratique avec des applications concrètes permet de maîtriser les outils essentiels du calcul scientifique.
  </p>

  <div class="info-box">
    <h4>{% include ph.html name="chart-bar" %} Informations générales</h4>
    <p><strong>Durée :</strong> 16h de travaux pratiques<br>
    <strong>Volume de travail personnel estimé :</strong> 4-8 heures<br>
    <strong>Langue d'enseignement :</strong> Français<br>
    <strong>Évaluation :</strong> Note de Classe, Note de rapport</p>
  </div>

  <h3 style="color: var(--course-ink); margin-bottom: 1.5rem;">{% include ph.html name="check-circle" %} Prérequis</h3>
  
  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="ruler" %}</div>
    <div>
      <strong>Mathématiques avancées</strong>
      <p style="margin: 0; color: #666; font-size: 0.95rem;">Algèbre linéaire, calcul différentiel et intégral, équations différentielles</p>
    </div>
  </div>
  
  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="desktop" %}</div>
    <div>
      <strong>Programmation scientifique</strong>
      <p style="margin: 0; color: #666; font-size: 0.95rem;">Excel/Libre Office, MATLAB, manipulation de matrices, visualisation</p>
    </div>
  </div>

  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="hash" %}</div>
    <div>
      <strong>Méthodes numériques de base</strong>
      <p style="margin: 0; color: #666; font-size: 0.95rem;">Résolution d'équations, intégration numérique, approximation</p>
    </div>
  </div>

  <div class="skills-tags">
    <span class="skill-tag">Optimisation linéaire</span>
    <span class="skill-tag">Méthodes du gradient</span>
    <span class="skill-tag">Algorithmes génétiques</span>
    <span class="skill-tag">Analyse de sensibilité</span>
    <span class="skill-tag">MATLAB/Python</span>
  </div>
</section>

<section id="objectifs" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="target" %}</div>
    <h2 class="section-title">Objectifs pédagogiques</h2>
  </div>

  <p style="font-size: 1.05rem; margin-bottom: 2rem; color: #555;">
    <strong>À l'issue de ce cours, les étudiants seront capables de :</strong>
  </p>

  <div class="objectives-grid">
    <div class="objective-card">
      <h4>{% include ph.html name="magnifying-glass" %} Analyser les problèmes d'optimisation</h4>
      <p>Identifier et formuler mathématiquement les problèmes d'optimisation en ingénierie.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="gear-six" %} Implémenter des algorithmes</h4>
      <p>Programmer et utiliser des méthodes d'optimisation (gradient, Newton, génétiques).</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="trend-up" %} Choisir les méthodes appropriées</h4>
      <p>Sélectionner l'algorithme optimal selon le type de problème et les contraintes.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="desktop" %} Utiliser des outils professionnels</h4>
      <p>Maîtriser MATLAB/Python et les bibliothèques d'optimisation (SciPy, cvxpy).</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="chart-bar" %} Analyser les performances</h4>
      <p>Évaluer la convergence, la stabilité et la robustesse des solutions.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="target" %} Résoudre des cas concrets</h4>
      <p>Appliquer l'optimisation à des problèmes réels d'ingénierie et d'industrie.</p>
    </div>
  </div>
</section>

<section id="projet" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="flask" %}</div>
    <h2 class="section-title">TP-projet : audit d'un atelier de sauce blanche</h2>
  </div>

  <p class="lead">
    La direction du groupe CPrêtCBon constate une dégradation de la rentabilité de son atelier de produits à base de sauce blanche (crêpes au fromage, croque-monsieur, galettes courgettes, fromage de chèvre et pesto). À partir de la note d'audit du cabinet JeSaisTout, vous menez les études et les essais nécessaires pour répondre à ses remarques : améliorer la rentabilité de la production et mettre en œuvre les points d'amélioration proposés.
  </p>

  <div class="info-box">
    <h4>{% include ph.html name="clipboard-text" %} Informations pratiques</h4>
    <p><strong>Public :</strong> département Génie Biologique et Alimentaire, Polytech Lille<br>
    <strong>Durée :</strong> 2 séances de 4 h<br>
    <strong>Outil :</strong> simulateur d'essais sous tableur<br>
    <strong>À remettre :</strong> une note de synthèse de 2 pages maximum, avec ses annexes<br>
    <strong>Valeurs de votre groupe :</strong> la quantité de fibres <em>x</em>, le coefficient <em>y</em> et la graine du simulateur sont donnés par l'enseignant</p>
  </div>

  <h3>{% include ph.html name="target" %} Les points à étudier</h3>

  <div class="objectives-grid">
    <div class="objective-card">
      <h4>{% include ph.html name="factory" %} Rentabilité de la production</h4>
      <p>Trois produits, des capacités d'atelier, des limites commerciales et un effort marketing pour augmenter les ventes.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="flask" %} Recette de la sauce blanche</h4>
      <p>Porter les fibres alimentaires à <em>x</em> g pour 100 g en s'appuyant sur la sauce concurrente, sans toucher à la proportion de fécule.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="thermometer" %} Viscosité à 45 °C</h4>
      <p>Trouver les conditions de cuisson (température, durée) pour atteindre la cible de 25·10⁵ Pa·s.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="scales" %} Surdosage dans les crêpes</h4>
      <p>Supprimer le surdosage de sauce constaté sur un échantillon de 40 crêpes, en réglant la doseuse.</p>
    </div>
  </div>

  <h3>{% include ph.html name="list-checks" %} Démarche attendue</h3>

  <ol>
    <li><strong>Dépendances et planning :</strong> déterminer comment les résultats d'une étude influencent les autres, puis planifier les études en conséquence.</li>
    <li><strong>Formalisation :</strong> pour chaque étude, une fiche d'analyse (objectif, variables, données et contraintes, type de problème — équation, système ou optimisation —, outil du cours retenu, dépendances, essais prévus et coût).</li>
    <li><strong>Essais :</strong> les réaliser sur le simulateur et les consigner dans le registre.</li>
    <li><strong>Note de synthèse :</strong> démarche suivie, essais réalisés avec leur coût, résultats obtenus et actions envisagées.</li>
  </ol>

  <div class="info-box">
    <h4>{% include ph.html name="sliders" %} Les essais payants du simulateur</h4>
    <ul>
      <li><strong>Essai de cuisson (100 €) :</strong> vous saisissez la température et la durée de cuisson ; vous obtenez la viscosité de la sauce.</li>
      <li><strong>Réglage de la doseuse (50 €) :</strong> vous saisissez la pression ; vous obtenez le poids de sauce de 10 échantillons.</li>
      <li>L'essai de dosage utilise la viscosité du <strong>dernier essai de cuisson</strong>.</li>
      <li>Chaque essai est facturé, et les mesures varient naturellement d'un essai à l'autre.</li>
    </ul>
  </div>

  <p>
    <a href="    https://nextcloud.univ-lille.fr/index.php/s/FgANMpjp6zazjmf" target="_blank" rel="noopener noreferrer">{% include ph.html name="file-pdf" %} Sujet complet et documents du projet</a><br>
    <a href="https://nextcloud.univ-lille.fr/index.php/s/p9dwmqycoFy2PpT" target="_blank" rel="noopener noreferrer">{% include ph.html name="file-pdf" %} Version allégée (« lite ») du TP</a><br>
    <a href="#ressources">{% include ph.html name="chart-bar" %} Simulateur (Excel ou LibreOffice)</a><br>
    <a href="{{ '/teaching/courses/analyse-numerique/solveur-libreoffice/' | relative_url }}">{% include ph.html name="wrench" %} Tutoriel : ajouter un solveur à LibreOffice</a>
    <a href="{{ '/teaching/courses/analyse-numerique/solveur-libreoffice/' | relative_url }}">{% include ph.html name="wrench" %} Tutoriel : ajouter un solveur à LibreOffice</a>
  </p>
</section>

<section id="planning" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="calendar-blank" %}</div>
    <h2 class="section-title">Planning des travaux pratiques</h2>
  </div>

  <p class="lead">Le TP-projet se déroule sur <strong>2 séances de 4 h</strong>. L'ordre des études n'est pas imposé : c'est à votre groupe de le déterminer à partir de leurs dépendances.</p>

  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-week">Avant la séance 1</div>
      <div class="timeline-content">
        <h4>Préparation</h4>
        <div class="timeline-details">Lire le sujet, repérer les dépendances entre les études et établir votre planning. Commencer les fiches d'analyse et vérifier que le simulateur et le solveur fonctionnent sur votre ordinateur.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Séance 1 (4 h)</div>
      <div class="timeline-content">
        <h4>Formalisation et premières études</h4>
        <div class="timeline-details">Formaliser chaque problème (équation, système ou optimisation) et choisir les outils du cours. Mener les premières études de votre planning ; consigner chaque essai et son coût dans le registre.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Séance 2 (4 h)</div>
      <div class="timeline-content">
        <h4>Fin des études et synthèse</h4>
        <div class="timeline-details">Terminer les études, vérifier les résultats (contraintes respectées, valeurs réalistes) et définir les actions à proposer. Préparer la note de synthèse.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Rendu</div>
      <div class="timeline-content">
        <h4>Note de synthèse</h4>
        <div class="timeline-details">2 pages maximum : démarche, essais réalisés avec leur coût, résultats et actions envisagées, avec en annexes les fiches d'analyse et le registre des essais.</div>
      </div>
    </div>
  </div>
</section>

<section id="evaluation" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="chart-bar" %}</div>
    <h2 class="section-title">Modalités d'évaluation</h2>
  </div>
  <div class="evaluation-grid">
    <div class="eval-item">
      <span class="eval-percentage">60%</span>
      <div class="eval-title">Note de rapport</div>
      <div class="eval-description">Comptes-rendus de TP, analyse des résultats, qualité des implémentations.</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">40%</span>
      <div class="eval-title">Note de Classe</div>
      <div class="eval-description">Participation active, qualité des solutions proposées, présentation des résultats.</div>
    </div>
  </div>
</section>

<section id="ressources" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="books" %}</div>
    <h2 class="section-title">Ressources et bibliographie</h2>
  </div>
  <div class="info-box">
    <h4>{% include ph.html name="wrench" %} Tutoriel : ajouter un solveur à LibreOffice</h4>
    <p>Activer le solveur non linéaire (DEPS, SCO) dans LibreOffice Calc et le tester sur un exemple guidé. <a href="{{ '/teaching/courses/analyse-numerique/solveur-libreoffice/' | relative_url }}">Ouvrir le tutoriel</a></p>
  </div>
  <div class="resources-grid">
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="folder" %}</div>
      <h4>Projet et TP</h4>
      <ul>
        <li><a href="https://nextcloud.univ-lille.fr/index.php/s/w7xYXzwrbnEccHP" target="_blank" rel="noopener noreferrer">{% include ph.html name="link" %} Documents du projet et des TP</a></li>
        <li><a href="https://nextcloud.univ-lille.fr/index.php/s/p9dwmqycoFy2PpT" target="_blank" rel="noopener noreferrer">{% include ph.html name="link" %} Version allégée (« lite ») du TP</a></li>
      </ul>
    </div>
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="chart-bar" %}</div>
      <h4>Simulateur</h4>
      <ul>
        <li><a href="https://nextcloud.univ-lille.fr/index.php/s/fyMq9X5c6dRPZMM" target="_blank" rel="noopener noreferrer">{% include ph.html name="link" %} Version Excel</a></li>
        <li><a href="https://nextcloud.univ-lille.fr/index.php/s/boNbTPeH5GBQGYP" target="_blank" rel="noopener noreferrer">{% include ph.html name="link" %} Version LibreOffice</a></li>
      </ul>
    </div>
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="book-open" %}</div>
      <h4>Ouvrages de référence</h4>
      <ul>
        <li><a href="#" target="_blank" rel="noopener noreferrer">Numerical Optimization - Nocedal & Wright</a></li>
        <li><a href="#" target="_blank" rel="noopener noreferrer">Convex Optimization - Boyd & Vandenberghe</a></li>
      </ul>
    </div>
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="desktop" %}</div>
      <h4>Outils logiciels</h4>
      <ul>
        <li>MATLAB Optimization Toolbox</li>
        <li>Python SciPy, NumPy, CVXPY</li>
        <li>Gurobi, CPLEX (solveurs)</li>
      </ul>
    </div>
  </div>
</section>

<section id="contact" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="phone" %}</div>
    <h2 class="section-title">Contact & encadrement</h2>
  </div>
  <div class="contact-info">
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="chalkboard-teacher" %}</span>
      <span><strong>Responsable du cours :</strong> Dr. Yinoussa Adagolodjo</span>
    </div>
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="envelope" %}</span>
      <span><strong>Email :</strong> Remplir formulaire de contact sur la page d'accueil</span>
    </div>
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="buildings" %}</span>
      <span><strong>Bureau :</strong> Bâtiment Polytech, Université de Lille</span>
    </div>
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="alarm" %}</span>
      <span><strong>Permanence :</strong> Sur rendez-vous (contact par email)</span>
    </div>
  </div>
</section>
