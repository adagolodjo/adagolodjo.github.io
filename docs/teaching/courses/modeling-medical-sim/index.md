---
layout: page
title: Robotique médicale
subtitle: Conception et contrôle de robots pour applications médicales
permalink: /teaching/courses/modeling-medical-sim/
image: /assets/images/projects/modeling-medical-sim.jpg
track: medical
---

<div class="course-hero">
  <div class="course-hero-content">
    <h1>{% include ph.html name="hospital" %} Robotique médicale</h1>
    <p class="subtitle">Conception et contrôle de robots pour applications médicales</p>
    <div class="hero-badges">
      <span class="hero-badge">{% include ph.html name="graduation-cap" %} Niveau Graduate</span>
      <span class="hero-badge">{% include ph.html name="calendar-blank" %} 2026-2027 · début le 27 novembre 2026</span>
      <span class="hero-badge">{% include ph.html name="robot" %} Robotique souple</span>
      <span class="hero-badge">{% include ph.html name="cube" %} SOFA · Emio</span>
    </div>
  </div>
</div>

<nav class="course-nav">
  <div class="nav-links">
    <a href="#presentation" class="nav-link active">{% include ph.html name="clipboard-text" %} Présentation</a>
    <a href="#objectifs" class="nav-link">{% include ph.html name="target" %} Objectifs</a>
    <a href="#programme" class="nav-link">{% include ph.html name="calendar-blank" %} Programme</a>
    <a href="#projets" class="nav-link">{% include ph.html name="wrench" %} Projets</a>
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

  <p class="lead">
    Ce cours porte sur la conception et le contrôle de robots pour applications médicales, avec un accent sur la <strong>robotique souple</strong> : robots continuum et parallèles, bio-inspiration, préhension, modélisation et simulation avec <strong>SOFA</strong>, contrôle, fabrication additive. Les notions sont mises en pratique dans un projet en équipe : concevoir un effecteur bio-inspiré, le simuler, l'imprimer en 3D et le tester sur la plateforme robotique <strong>Emio</strong>.
  </p>

  <div class="info-box">
    <h4>{% include ph.html name="chart-bar" %} Informations générales</h4>
    <p><strong>Code du cours :</strong> ROBOTIQUE-MEDICALE<br>
    <strong>Niveau :</strong> Graduate<br>
    <strong>Année :</strong> 2026-2027<br>
    <strong>Début :</strong> 27 novembre 2026<br>
    <strong>Évaluation :</strong> projet en équipe (prototype, simulation, rapport, soutenance)</p>
  </div>

  <div class="info-box">
    <h4>{% include ph.html name="wrench" %} Avant la première séance de TP</h4>
    <p>Installez SOFA et testez une première scène Python en suivant le <a href="{{ '/teaching/courses/modeling-medical-sim/installation-sofa/' | relative_url }}">tutoriel d'installation</a> (30 à 45 min).</p>
  </div>

  <h3>{% include ph.html name="check-circle" %} Prérequis</h3>

  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="calculator" %}</div>
    <div>
      <strong>Mathématiques</strong>
      <p>Algèbre linéaire, calcul différentiel, méthodes numériques.</p>
    </div>
  </div>
  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="lightning" %}</div>
    <div>
      <strong>Mécanique</strong>
      <p>Bases de mécanique et de comportement des matériaux.</p>
    </div>
  </div>
  <div class="prerequisite-item">
    <div class="prerequisite-icon">{% include ph.html name="code" %}</div>
    <div>
      <strong>Programmation Python</strong>
      <p>Les scènes SOFA s'écrivent en Python.</p>
    </div>
  </div>

  <div class="skills-tags">
    <span class="skill-tag">Robotique souple</span>
    <span class="skill-tag">Robots continuum</span>
    <span class="skill-tag">Bio-inspiration</span>
    <span class="skill-tag">Préhension</span>
    <span class="skill-tag">Simulation SOFA</span>
    <span class="skill-tag">Contrôle inverse</span>
    <span class="skill-tag">Impression 3D</span>
  </div>
</section>

<section id="objectifs" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="target" %}</div>
    <h2 class="section-title">Objectifs pédagogiques</h2>
  </div>

  <p class="lead"><strong>À l'issue de ce cours, les étudiants seront capables de :</strong></p>

  <div class="objectives-grid">
    <div class="objective-card">
      <h4>{% include ph.html name="hospital" %} Classer les robots médicaux</h4>
      <p>Robots rigides, continuum et souples ; robots actifs, semi-actifs et passifs.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="robot" %} Choisir matériaux et actionnement</h4>
      <p>Élastomères, thermoplastiques, composites ; actionnement pneumatique, par câbles, SMA, électroactif.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="dna" %} Concevoir par bio-inspiration</h4>
      <p>Abstraire un principe biologique (poulpe, trompe, main, gecko) plutôt que le copier.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="cube" %} Modéliser et simuler avec SOFA</h4>
      <p>Écrire une scène en Python et modéliser un robot souple avec le plugin SoftRobots.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="sliders" %} Contrôler un robot souple</h4>
      <p>Comparer contrôle direct, boucle fermée, inverse basé modèle et data-driven ; gérer la compliance.</p>
    </div>
    <div class="objective-card">
      <h4>{% include ph.html name="flask" %} Fabriquer et valider</h4>
      <p>Concevoir pour l'impression 3D, monter sur Emio, mesurer et comparer simulation et réel.</p>
    </div>
  </div>
</section>

<section id="programme" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="calendar-blank" %}</div>
    <h2 class="section-title">Programme du cours</h2>
  </div>

  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-week">Partie 1</div>
      <div class="timeline-content">
        <h4>Introduction et classification</h4>
        <div class="timeline-details">Robots rigides, continuum et souples ; robots actifs, semi-actifs et passifs.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 2</div>
      <div class="timeline-content">
        <h4>Robotique souple</h4>
        <div class="timeline-details">Principes, avantages médicaux, matériaux et modes d'actionnement.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 3</div>
      <div class="timeline-content">
        <h4>Robots continuum et parallèles</h4>
        <div class="timeline-details">Paramétrage géométrique, espace de travail, robots parallèles souples ; l'exemple d'Emio.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 4</div>
      <div class="timeline-content">
        <h4>Bio-inspiration en robotique médicale</h4>
        <div class="timeline-details">Méthodologie et limites ; tentacules de poulpe, trompe d'éléphant, main humaine, gecko.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 5</div>
      <div class="timeline-content">
        <h4>Préhension et manipulation</h4>
        <div class="timeline-details">Constriction, enveloppement, adhésion, manipulation sans saisie ; estimation et contrôle de la force.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 6</div>
      <div class="timeline-content">
        <h4>Modélisation avec SOFA</h4>
        <div class="timeline-details">Installation, architecture d'une scène, scène minimale en Python, plugin SoftRobots.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 7</div>
      <div class="timeline-content">
        <h4>Contrôle et compliance</h4>
        <div class="timeline-details">Pourquoi contrôler un robot souple est difficile ; quatre approches de contrôle ; rigidité variable.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 8</div>
      <div class="timeline-content">
        <h4>Fabrication additive</h4>
        <div class="timeline-details">FDM et SLA/DLP ; conception pour l'impression : orientation, supports, épaisseurs, multi-matériaux.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 9</div>
      <div class="timeline-content">
        <h4>Plateforme Emio</h4>
        <div class="timeline-details">Architecture, modularité, workflow de la conception à la validation sur le robot réel.</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="timeline-week">Partie 10</div>
      <div class="timeline-content">
        <h4>Projets et méthodologie</h4>
        <div class="timeline-details">Les cinq projets, l'organisation sur 12 semaines, les livrables et l'évaluation.</div>
      </div>
    </div>
  </div>
</section>

<section id="projets" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="wrench" %}</div>
    <h2 class="section-title">Projets en équipe</h2>
  </div>

  <p class="lead">Chaque équipe conçoit un effecteur bio-inspiré, le simule dans SOFA, l'imprime en 3D et le teste monté sur Emio. Cinq sujets sont proposés :</p>

  <div class="objectives-grid">
    <div class="objective-card">
      <h4>1. Pince bio-inspirée</h4>
      <p>Tentacules, trompe, doigts. Préhension adaptative ; défi : contrôle d'une force atraumatique.</p>
    </div>
    <div class="objective-card">
      <h4>2. Bras modulaire</h4>
      <p>Pattes d'araignée, tentacules. Branches sur mesure ; défi : optimisation cinématique.</p>
    </div>
    <div class="objective-card">
      <h4>3. Multi-doigts</h4>
      <p>Main humaine, serre. Préhension enveloppante ; défi : coordination des doigts.</p>
    </div>
    <div class="objective-card">
      <h4>4. Trompe poussée</h4>
      <p>Éléphant, caméléon. Manipulation sans saisie ; défi : prédiction de trajectoire.</p>
    </div>
    <div class="objective-card">
      <h4>5. Adhésion contrôlée</h4>
      <p>Gecko, ventouses. Saisie d'outils ; défi : surfaces adhésives.</p>
    </div>
  </div>

  <div class="info-box">
    <h4>{% include ph.html name="calendar-blank" %} Organisation sur 12 semaines</h4>
    <ul>
      <li><strong>S1–S3 :</strong> bibliographie et benchmarking, concepts, choix du design et CAO détaillée.</li>
      <li><strong>S4–S6 :</strong> maillage et scène SOFA, matériaux et actionnement, contrôle inverse et prédiction des forces.</li>
      <li><strong>S7–S9 :</strong> impression 3D (plusieurs itérations), assemblage sur Emio, premiers tests.</li>
      <li><strong>S10–S12 :</strong> protocole de validation, mesures et vidéos, rapport, présentation et démonstration.</li>
    </ul>
  </div>
</section>

<section id="evaluation" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="chart-bar" %}</div>
    <h2 class="section-title">Livrables et évaluation</h2>
  </div>

  <div class="info-box">
    <h4>{% include ph.html name="list-checks" %} Livrables</h4>
    <ol>
      <li><strong>Modèles CAO 3D</strong> : fichiers sources et STL, justification du design bio-inspiré.</li>
      <li><strong>Simulation SOFA</strong> : scène Python fonctionnelle, vidéos, prédictions (forces, trajectoires).</li>
      <li><strong>Prototype physique</strong> : effecteur imprimé monté sur Emio, fonctionnel et démontrable.</li>
      <li><strong>Résultats expérimentaux</strong> : mesures quantitatives, vidéos, analyse comparative.</li>
      <li><strong>Rapport technique</strong> (15 à 20 pages).</li>
      <li><strong>Présentation orale</strong> (20 min + 10 min de questions), avec démonstration sur le robot ; tous les membres présentent.</li>
    </ol>
  </div>

  <div class="evaluation-grid">
    <div class="eval-item">
      <span class="eval-percentage">20%</span>
      <div class="eval-title">Conception bio-inspirée</div>
      <div class="eval-description">Originalité, justification</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">25%</span>
      <div class="eval-title">Réalisation technique</div>
      <div class="eval-description">CAO, fabrication, intégration</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">15%</span>
      <div class="eval-title">Modélisation SOFA</div>
      <div class="eval-description">Scène, prédictions</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">15%</span>
      <div class="eval-title">Contrôle</div>
      <div class="eval-description">Algorithmes, performances</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">20%</span>
      <div class="eval-title">Validation expérimentale</div>
      <div class="eval-description">Rigueur, analyse</div>
    </div>
    <div class="eval-item">
      <span class="eval-percentage">5%</span>
      <div class="eval-title">Communication</div>
      <div class="eval-description">Rapport, présentation</div>
    </div>
  </div>
</section>

<section id="ressources" class="section-card">
  <div class="section-header">
    <div class="section-icon">{% include ph.html name="books" %}</div>
    <h2 class="section-title">Ressources</h2>
  </div>

  <div class="resources-grid">
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="wrench" %}</div>
      <h4>Installer SOFA</h4>
      <ul>
        <li><a href="{{ '/teaching/courses/modeling-medical-sim/installation-sofa/' | relative_url }}">Tutoriel d'installation (Linux, macOS, Windows)</a></li>
        <li><a href="https://github.com/sofa-framework/sofa/releases" target="_blank" rel="noopener noreferrer">Binaires SOFA (GitHub)</a></li>
        <li><a href="https://sofapython3.readthedocs.io/" target="_blank" rel="noopener noreferrer">Documentation SofaPython3</a></li>
      </ul>
    </div>
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="robot" %}</div>
      <h4>Robotique souple et Emio</h4>
      <ul>
        <li><a href="https://www.sofa-framework.org/" target="_blank" rel="noopener noreferrer">SOFA Framework</a></li>
        <li><a href="https://project.inria.fr/softrobot/" target="_blank" rel="noopener noreferrer">Plugin SoftRobots</a></li>
        <li><a href="https://compliance-robotics.com/" target="_blank" rel="noopener noreferrer">Compliance Robotics</a></li>
        <li><a href="https://docs-support.compliance-robotics.com/" target="_blank" rel="noopener noreferrer">Documentation Emio</a></li>
      </ul>
    </div>
    <div class="resource-card">
      <div class="resource-icon">{% include ph.html name="book-open" %}</div>
      <h4>Lectures</h4>
      <ul>
        <li>Rus &amp; Tolley (2015), <em>Design, fabrication and control of soft robots</em>, Nature</li>
        <li>Burgner-Kahrs et al. (2015), <em>Continuum Robots for Medical Applications: A Survey</em></li>
        <li>Faure et al. (2012), <em>SOFA: A Multi-Model Framework for Interactive Physical Simulation</em></li>
        <li>Coevoet et al. (2017), <em>Software toolkit for modeling, simulation and control of soft robots</em>, Advanced Robotics</li>
        <li>Taylor et al. (2016), <em>Medical Robotics and Computer-Integrated Surgery</em></li>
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
      <span><strong>Email :</strong> formulaire de contact sur la page d'accueil</span>
    </div>
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="buildings" %}</span>
      <span><strong>Bureau :</strong> Bâtiment Polytech, Université de Lille</span>
    </div>
    <div class="contact-item">
      <span class="contact-icon">{% include ph.html name="alarm" %}</span>
      <span><strong>Permanence :</strong> sur rendez-vous</span>
    </div>
  </div>
</section>
