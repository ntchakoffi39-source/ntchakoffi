<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<title>CV N'TCHA Koffi</title>



<style>
    /* =========================
   PAGE PRINT PROPRE
   
========================= */
@page {
  size: A4 landscape;
  margin: 1.27cm;
}

@media print {
  body {
    margin: 0;
    padding: 0;
  }
}

/* =========================
   GLOBAL
========================= */
body{
  font-family: Arial, Calibri, sans-serif;
  font-size:13pt;
  line-height:1.15;
  margin:1cm;
  color:#333;
}
/* =========================
   HARMONISATION FORMATION
========================= */
.card {
    font-size: 11px;
    line-height: 1.3;
}

.card p {
    margin: 0;
}

.card strong {
    font-size: 12px;
}
.qr-global {
    position: fixed;   /* 🔥 reste toujours en haut à droite même en scroll */
    top: 10px;
    right: 10px;

    width: 70px;
    height: 70px;

    background: white;
    padding: 5px;
    border: 2px solid black;

    border-radius: 0px;

    z-index: 9999;
}
/* force début en haut de page */
html, body {
margin: 0;
  padding: 0;
}


/* TITRES */
h2{
  color:#0B3D91;
  border-bottom:2px solid #c1c7c7;
  padding-bottom:4px;
  margin-top:10;
  margin-bottom:10px;
  font-size: 16px;
}


.intro {
    text-align: center;
    font-size: 11px;      /* 🔥 plus petit */
    font-style: italic;   /* 🔥 italique */
    line-height: 1.3;
    margin: 5px auto;
    max-width: 600px;
}

/* QR EN HAUT À DROITE */
.qr-global {
    position: absolute;
    top: 10px;
    right: 10px;

    width: 60px;
    height: 60px;

    background: white;
    padding: 4px;
    border: 2px solid black;
}

.hero img{
  width:140px;
  height:140px;
  border-radius:50%;
  object-fit:cover;
}

.btn-group {
    margin-top: 10px; /* 🔥 espace au-dessus des boutons */
}

/* PHOTO À GAUCHE */
.photo-wrapper {
    flex-shrink: 0;
}

/* PHOTO */
.photo-profil {
    width: 160px;
    height: 160px;
    border-radius: 50%;
}
.hero-text h1 {
    font-size: 22px;
    text-align: center;
    margin: 3px;
}


.hero {
    display: flex;
    align-items: flex-start;
    gap: 15px;
}

/* PHOTO */
.photo-wrapper {
    flex: 0 0 160px;
}

/* TEXTE */
.hero-text {
    flex: 1; /* 🔥 prend tout l’espace entre photo et QR */
    text-align: center;
}

/* QR */
.qr-box {
    flex: 0 0 80px;
}

.qr {
    width: 70px;
    height: 70px;
}

/* BOUTONS */
.btn{
  display:inline-block;
  background:#0B3D91;
  color:white;
  padding:6px 10px;
  border-radius:8px;
  text-decoration:none;
  margin-right:5px;
  font-size:10pt;
}

.btn:hover{
  background:#127475;
}
.btn-call {
  display: inline-block;
  background-color: #0B3D91; /* bleu nuit */
  color: white;
  padding: 6px 10px;
  border-radius: 8px;
  text-decoration: none;
}

.btn-call:hover {
  background-color: #127475;
}
/* FORMATION */
.grid-3{
  display:grid;
  grid-template-columns:1fr 1fr 1fr;
  gap:10px;
}

.card{
  border:1px solid #ccc;
  padding:5px;
  border-radius:8px;
  background:#f9f9f9;
}

/* EXPERIENCE */
/* ========================= */
/* GRID PRINCIPAL 3 COLONNES */
/* ========================= */
.exp-container{
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.exp-note {
    font-size: 11px;      /* 🔥 plus petit */
    font-style: italic;   /* 🔥 italique */
    color: #666;          /* 🔥 plus discret */
    margin-left: 5px;
}

/* ========================= */
/* CARTE EXPERIENCE */
/* ========================= */
.exp-card{
  background: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  transition: 0.3s;
}

.exp-card:hover{
  transform: translateY(-3px);
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
}

/* TITRE */
.exp-card h3{
  font-size: 12px;
  color: #0B3D91;
  margin: 0;
}

/* ========================= */
/* SOUS-GRID (2 COLONNES) */
/* ========================= */
.exp-inner{
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

/* LISTES */
.exp-card ul{
  margin: 0;
  padding-left: 15px;
  font-size: 12px;
}

/* ========================= */
/* BOUTON */
/* ========================= */
.mail-btn{
  display: inline-block;
  margin-top: 8px;
  font-size: 11px;
  text-decoration: none;
  color: #0B3D91;
}

/* ========================= */
/* RESPONSIVE TABLET */
/* ========================= */
@media (max-width: 992px){
  .exp-container{
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ========================= */
/* RESPONSIVE MOBILE */
/* ========================= */
@media (max-width: 600px){
  .exp-container{
    grid-template-columns: 1fr;
  }

  .exp-inner{
    grid-template-columns: 1fr;
  }
}
.mail-btn, .btn{
  display: inline-flex !important;
  width: fit-content !important;
  padding: 6px 12px;
  background: #0B3D91;
  color: white;
  border-radius: 6px;
  text-decoration: none;
  border: 1px solid rgba(255, 166, 0, 0);
  align-self: flex-start !important;
}
/* =========================
/* =========================
/* =========================
   STYLE GLOBAL TITRES
========================= */
.skills-title,
.info-title,
.expres-title {
    grid-column: 1 / -1;
    text-align: left; /* 🔥 aligné à gauche */
    font-size: 18px;
    font-weight: bold;
    color: #0B3D91;
    border-bottom: 2px solid #ddd;
    padding-bottom: 5px;
    margin-bottom: 10px; /* 🔥 réduit espace */
}

/* =========================
   GRID COMPÉTENCES
========================= */
.skills-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px; /* 🔥 moins d’espace */
}

/* =========================
   CARTES (COMMUNES)
========================= */
.skill-card,
.info-card,
.expres-card {
    background: #ffffff;
    padding: 10px; /* 🔥 réduit */
    border-radius: 8px;
    border: 1px solid #ddd;

    display: flex;
    flex-direction: column;
    justify-content: flex-start;

    transition: 0.3s;
}

/* HOVER */
.skill-card:hover,
.info-card:hover,
.expres-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 5px 12px rgba(0,0,0,0.08);
}

/* =========================
   TITRES DES CARTES
========================= */
.skill-card h3,
.info-card h3,
.expres-card h3 {
    text-align: left; /* 🔥 aligné gauche */
    color: #0B3D91;
    font-size: 12px;
    margin: 0 0 5px 0; /* 🔥 réduit espace */
}

/* =========================
   LISTES
========================= */
.skill-card ul,
.info-card ul,
.expres-card ul {
    padding-left: 15px;
    margin: 0;
    font-size: 11px;
    line-height: 1.3; /* 🔥 interligne harmonisé */
}

/* =========================
   TEXTE SIMPLE
========================= */
.info-card p {
    margin: 0;
    font-size: 11px;
    line-height: 1.3;
}


/* =========================
   SECTION GLOBAL GRID (5 COLONNES)
========================= */
.global-container {
    display: grid;
    grid-template-columns: repeat(5, 1fr); /* 🔥 5 colonnes */
    gap: 15px;
    margin-top: 15px;
}

/* =========================
   TITRE PRINCIPAL (CHAPITRE)
========================= */
.global-title {
    grid-column: 1 / -1;
    text-align: left;
    font-size: 16px;
    font-weight: bold;
    color: #0B3D91;
    border-bottom: 2px solid #ddd;
    padding-bottom: 5px;
    margin-bottom: 5px;
}

/* =========================
   CARTES
========================= */
.global-card {
    padding: 6px;        /* 🔥 moins d’espace interne */
    font-size: 10px;     /* 🔥 texte plus compact */
    line-height: 1.2;
}

/* TITRE CARTE */
.global-card h3 {
    font-size: 11px;     /* 🔥 plus petit */
    margin-bottom: 3px;  /* 🔥 réduit espace */
}

/* LISTES */
.global-card ul {
    margin: 0;
    padding-left: 15px;
    font-size: 10px;
}

/* PARAGRAPHES */
.global-card p {
    margin: 2px 0;
    font-size: 10px;
}

/* BOUTONS */
.global-card .btn,
.global-card .mail-btn {
    margin-top: 6px;
    align-self: flex-start;
}

/* RESSOURCES CENTRÉES */
.ressource-box {
    display: flex;
    gap: 6px;
    margin-top: 5px;
}

/* =========================
   RESPONSIVE
========================= */
@media (max-width: 1100px){
    .global-container {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 700px){
    .global-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 500px){
    .global-container {
        grid-template-columns: 1fr;
    }
}


/* MISE EN VALEUR DES RESULTATS */
.exp-card table td:last-child {
    position: relative;
    background: linear-gradient(
        135deg,
        rgba(11, 61, 145, 0.08),
        rgba(255, 255, 255, 0.96)
    );
    border-radius: 8px;
    padding: 8px;
    box-shadow:
        0 0 12px rgba(11, 61, 145, 0.10),
        inset 0 0 8px rgba(11, 61, 145, 0.04);
}

/* CHIFFRES ET INDICATEURS */
.exp-card table td:last-child li {
    font-weight: 600;
    color: #173d70;
    margin-bottom: 4px;
}

/* EFFET AU SURVOL DE L'EXPERIENCE */
.exp-card:hover table td:last-child {
    background: linear-gradient(
        135deg,
        rgba(11, 61, 145, 0.14),
        rgba(255, 255, 255, 0.98)
    );
    box-shadow:
        0 0 18px rgba(11, 61, 145, 0.16),
        inset 0 0 10px rgba(11, 61, 145, 0.05);
    transition: all 0.3s ease;
}




/* TABLEAUX DES EXPERIENCES : LARGEURS ADAPTATIVES */
.exp-card table {
    width: 100%;
    table-layout: auto;
    border-collapse: collapse;
    border-spacing: 0;
}

.exp-card table td {
    width: auto;
    padding: 0;
    vertical-align: middle;
}

/* PETIT ESPACEMENT ENTRE MISSIONS ET RESULTATS */
.exp-card table td:first-child {
    padding-right: 5px;
}

.exp-card table td:last-child {
    padding-left: 5px;
}

/* PRESENTATION COMPACTE DES RESULTATS */
.exp-card table td:last-child ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(65px, 1fr));
    gap: 4px;
    text-align: center;
}

/* CHIFFRES */
.exp-card .result-number {
    display: block;
    font-size: 20px;
    font-weight: 800;
    color: #0B3D91;
    line-height: 1.1;
}

/* DESIGNATION DES CHIFFRES */
.exp-card .result-label {
    display: block;
    font-size: 9px;
    font-weight: normal;
    color: #555;
    margin-top: 3px;
    line-height: 1.15;
}


/* CARTES D'EXPERIENCES PLUS COMPACTES */
.exp-card {
    gap: 4px;
    padding: 10px;
}

/* TABLEAU ET LISTES */
.exp-card table {
    margin: 0;
    border-spacing: 0;
}

.exp-card table td {
    padding-top: 0;
    padding-bottom: 0;
    vertical-align: top;
}

.exp-card ul {
    margin-top: 0;
    margin-bottom: 3px;
}

/* BOUTON DE REFERENCE SOUS LES RESULTATS */
.exp-card table td:last-child .mail-btn {
    margin-top: 3px;
    margin-bottom: 0;
    padding: 3px 7px;
    font-size: 9px;
    align-self: flex-start;
}

/* EVITER DE COUPER UNE EXPERIENCE A L'IMPRESSION */
@media print {
    .exp-card {
        break-inside: avoid;
        page-break-inside: avoid;
    }

    .exp-container {
        gap: 10px;
    }
}


/* =========================================
   NOUVELLE ORGANISATION DE LA PARTIE FINALE
========================================= */

/* STRUCTURE GÉNÉRALE : DEUX COLONNES */

.end-layout {
    display: grid;
    grid-template-columns: 1.55fr 1fr;
    gap: 22px;
    align-items: stretch;
    margin-top: 12px;
    width: 100%;
    box-sizing: border-box;
}

/* =========================================
   ZONE GAUCHE : COMPÉTENCES
========================================= */

.skills-zone {
    min-width: 0;
}

.skills-heading {
    text-align: center;
    color: #0B3D91;
    font-size: 16px;
    font-weight: bold;
    margin: 0 0 12px;
    padding-bottom: 5px;
    border-bottom: 2px solid #c1c7c7;
}

/* GRILLE DES QUATRE CARTES */

.skills-grid {
    position: relative;
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 120px 120px;
    gap: 10px 18px;
    padding: 0 4px;
    box-sizing: border-box;
}

/* CARTES BLEUES */

.skill-panel {
    background: linear-gradient(
        145deg,
        #9bc2fa,
        #4b8bd6
    );
    color: white;
    border-radius: 20px;
    padding: 10px;
    box-shadow: 0 3px 4px rgba(0,0,0,0.25);
    display: flex;
    flex-direction: column;
    justify-content: center;
    min-width: 0;
    box-sizing: border-box;
}

.skill-panel h3 {
    font-size: 13px;
    text-align: center;
    margin: 0 0 5px;
    font-weight: normal;
    color: white;
}

.skill-panel ul {
    font-size: 9px;
    line-height: 1.25;
    margin: 0;
    padding-left: 12px;
}

.skill-panel li {
    margin-bottom: 2px;
}

/* =========================================
   BLOC CENTRAL ORANGE
========================================= */

.tools-overlay {
    position: absolute;
    z-index: 2;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 48%;
    min-height: 105px;
    box-sizing: border-box;

    background: #fbd5b5;
    border: 2px solid #d6a77f;
    border-radius: 22px;

    box-shadow: 0 2px 5px rgba(0,0,0,0.25);

    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;

    text-align: center;
    padding: 8px;

    color: white;
    font-size: 13px;
    line-height: 1.5;
}

.tools-overlay strong {
    font-size: 13px;
    margin-bottom: 3px;
}


/* =========================================
   ZONE DROITE : INFORMATIONS
========================================= */

.info-zone {
    border-left: 2px solid #4386d2;
    padding: 10px 0 5px 22px;

    display: flex;
    flex-direction: column;
    justify-content: space-between;

    min-width: 0;
    box-sizing: border-box;
}

.info-block {
    font-size: 11px;
    line-height: 1.5;
    margin-bottom: 14px;
}

.info-block strong {
    font-size: 12px;
}

.info-block .btn,
.info-block .mail-btn {
    font-size: 10px;
    padding: 4px 9px;
    margin-top: 4px;
}

/* SIGNATURE */

.signature {
    text-align: center;
    font-size: 12px;
    font-weight: bold;
    margin-top: auto;
    padding-top: 15px;
}

/* =========================================
   IMPRESSION : FORMAT A4 PAYSAGE
========================================= */

@media print {

    .end-layout {
        grid-template-columns: 1.55fr 1fr;
        gap: 18px;

        break-inside: avoid;
        page-break-inside: avoid;
    }

    .skills-grid {
        grid-template-rows: 115px 115px;
    }

    .skill-panel,
    .tools-overlay {
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
    }

    .skill-panel:hover {
        transform: none;
    }
}


/* =========================================
   AJUSTEMENT : DISPOSITION PLUS COMPACTE
========================================= */

/* Répartition générale : 70 % / 30 % */

.end-layout {
    grid-template-columns: 2.3fr 1fr;
    gap: 14px;
    margin-top: 8px;
}

/* TITRE DES COMPÉTENCES */

.skills-heading {
    font-size: 15px;
    margin-bottom: 8px;
    padding-bottom: 4px;
}

/* CARTES : DIMENSIONS RÉDUITES */

.skills-grid {
    grid-template-rows: 92px 92px;
    gap: 8px 12px;
    padding: 0 2px;
}

.skill-panel {
    background: #ffffff;
    color: #333333;
    border: 1px solid #bfc7d1;
    border-radius: 9px;
    box-shadow: none;
    padding: 7px 9px;
}

.skill-panel h3 {
    color: #0B3D91;
    font-size: 11px;
    margin-bottom: 4px;
}

.skill-panel ul {
    font-size: 8.5px;
    line-height: 1.2;
    padding-left: 12px;
}

.skill-panel li {
    margin-bottom: 1px;
}

/* BLOC CENTRAL : PLUS DISCRET ET PLUS PETIT */

.tools-overlay {
    width: 39%;
    min-height: 82px;
    padding: 6px;
    background: #ffffff;
    color: #333333;
    border: 1px solid #aeb8c5;
    border-radius: 12px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.10);
    font-size: 10px;
    line-height: 1.35;
}

.tools-overlay strong {
    font-size: 10px;
    color: #0B3D91;
}

/* ZONE DROITE : ESPACEMENTS RÉDUITS */

.info-zone {
    padding: 6px 0 4px 13px;
    gap: 8px;
}

.info-block {
    font-size: 10px;
    line-height: 1.35;
    margin-bottom: 5px;
}

.info-block strong {
    font-size: 11px;
}

.info-block .btn,
.info-block .mail-btn {
    font-size: 9px;
    padding: 3px 7px;
    margin-top: 3px;
}

/* SIGNATURE */

.signature {
    font-size: 11px;
    padding-top: 8px;
}

/* IMPRESSION */

@media print {
    .end-layout {
        grid-template-columns: 2.3fr 1fr;
        gap: 14px;
    }

    .skills-grid {
        grid-template-rows: 88px 88px;
    }

    .skill-panel,
    .tools-overlay {
        background: #ffffff !important;
        color: #333333 !important;
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
    }
}

/* =========================================
   ALIGNEMENT DES CARTES DE DROITE
========================================= */

/* Machine Learning & Data Science */
.skill-panel:nth-child(2) {
    text-align: right;
    padding-right: 12px;
}

.skill-panel:nth-child(2) h3 {
    text-align: right;
}

.skill-panel:nth-child(2) ul {
    text-align: right;
    padding-left: 0;
    padding-right: 12px;
    list-style-position: inside;
}

/* Analyse spatiale & SIG */
.skill-panel:nth-child(4) {
    text-align: right;
    padding-right: 12px;
}

.skill-panel:nth-child(4) h3 {
    text-align: right;
}

.skill-panel:nth-child(4) ul {
    text-align: right;
    padding-left: 0;
    padding-right: 12px;
    list-style-position: inside;
}


/* =========================================
   CARTE CENTRALE : CONTOUR BLEU ET TEXTE BLEU
========================================= */

.tools-overlay {
    border: 2px solid #0B3D91 !important;
    color: #0B3D91 !important;
    background: #ffffff !important;
    box-shadow: 0 2px 5px rgba(11, 61, 145, 0.12);
    font-weight: 600;
}

.tools-overlay strong {
    color: #0B3D91 !important;
    font-weight: 700;
}


/* Titres et contenu des cartes de gauche */

.skill-panel:nth-child(1),
.skill-panel:nth-child(3) {
    text-align: left;
    padding-left: 12px;
    padding-right: 8px;
}

.skill-panel:nth-child(1) h3,
.skill-panel:nth-child(3) h3 {
    text-align: left;
}

.skill-panel:nth-child(1) ul,
.skill-panel:nth-child(3) ul {
    text-align: left;
    padding-left: 14px;
    padding-right: 0;
    list-style-position: outside;
}


</style>
</head>

<body>

<div class="hero">

  <!-- PHOTO -->
  <div class="photo-wrapper">
    <img src="https://avatars.githubusercontent.com/u/273359670?v=4" class="photo-profil">
  </div>

  <!-- TEXTE -->
  <div class="hero-text">

    <h1 class="hero-title">N'TCHA Koffi</h1>

    <p class="subtitle">
      </i> EPIDEMIOLOGISTE & DATA SCIENTIST EN SANTÉ PUBLIQUE<br>
    </p>

    <p class="intro">
      Épidémiologiste évoluant vers la data science en santé publique. Expertise en épidémiologie, modélisation statistique, analyses 
      longitudinales et de survie, et exploitation de bases médico-administratives. Maîtrise avancée de Python, R et QGIS. Actuellement 
      en perfectionnement en automatisation des tâches, y compris sur Power BI, et sur DHIS2.
    </p>

    <div class="btn-group">
    <a class="btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=ntchakoffi39@gmail.com" target="_blank"><i class="fas fa-envelope" style="color: #f9f9f9; padding: 0.1em;"></i> Email</a>

    <a class="btn" href="tel:+2290196673357"><i class="fas fa-phone" style="color: rgb(231, 108, 8); padding: 0.1em;"></i> M'appeler</a>

    <a class="btn" href="https://orcid.org/0009-0006-5382-9842" target="_blank"><i class="fas fa-id-badge"></i> ORCID</a>

    <a class="btn" href="https://www.linkedin.com/in/koffi-n-tcha-9701123a3" target="_blank"><i class="fab fa-linkedin" style="color: rgb(255, 255, 255); padding: 0.1em;font-size: 1em;"></i> LinkedIn</a>

    </div>

  </div>

  <!-- QR -->
  <div class="qr-box">
    <img src="https://quickchart.io/qr?size=150&text=https://ntchakoffi39-source.github.io/ntchakoffi/" class="qr">
  </div>

</div>
<!-- FORMATION -->
<h2>Formation</h2>

<div class="grid-3">

<div class="card">
<strong>Master Épidémiologie et santé publique (2019-2021)</strong><br>
FSS/Université d’Abomey-Calavi (Bénin)<br>
<strong>Moyenne :</strong>16,46 / 20 | <strong>Rang :</strong> 1er de promotion<br><br>

<a href="https://drive.google.com/file/d/1RfnrYdA4ua5UQ3OeEwH8XmdUqarLLh06/view?usp=drive_link" class="btn">Diplôme</a>
<a href="https://drive.google.com/file/d/1whWajKtt5ICxpYV6RdFhe9bdIIBEea_g/view?usp=drive_link" class="btn">Notes</a>
<a class="btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=helenerobin44@gmail.com" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i> 
Cont. réf.
</a>
</div>

<div class="card">
<strong>Licence épidémiologie et Santé Publique (2013-2016)</strong><br>
ENATSE/Université de Parakou (Bénin)<br>
<strong>Moyenne :</strong>15,81 / 20 | <strong>Rang :</strong> 2è de promotion<br><br>

<a href="https://drive.google.com/file/d/1FJmVMa9bqrTrTCDmXNUhMJA3zFvUilwg/view?usp=drive_link" class="btn">Diplôme</a>
<a href="https://drive.google.com/file/d/1qX4cm4ZuRRn42j0uNWezMZ7GY5sbQZMb/view?usp=drive_link" class="btn">Notes</a>
<a href="https://drive.google.com/file/d/1iBTMhg4pBxpFQwqyAfbFSND8TuaCLf2M/view?usp=drive_link" class="btn">Attestation de rang</a>
</div>

<div class="card">
<strong>Licence Sociologie-Anthropologie (2014-2017)</strong><br>
FLASH/Université de Parakou (Bénin)<br><br>

<a href="https://drive.google.com/file/d/1-dRk-U0C5_dyqemXuI5Ld-XY4gA3yGFw/view?usp=drive_link" class="btn">Notes</a>
</div>

</div>

<!-- ========================= -->
<!-- SECTION EXPERIENCES -->
<!-- ========================= -->

<h2>
  Expériences professionnelles 
  <span class="exp-note">
    (Certaines fonctions ont été exécutées cumulativement)
  </span>
</h2>

<div class="exp-container">

<!-- ================= 1 ================= -->
<div class="exp-card">
<h3>COORDONNATEUR SANTÉ | CROIX-ROUGE BENINOISE (CRB) | 2025</h3>

<table>
<tr>

<td class="tasks">
<ul>
<li>Coordination du département santé</li>
<li>Management d'équipe, suivi logistique & financier</li>
<li>Représentation institutionnelle</li>
<li>Gestion des partenariats</li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=audrey.adjai@croixrougebenin.org" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i> 
Réf CRB
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">06</span>
        <span class="result-label">Partenariats gérés</span>
    </li>
    <li>
        <span class="result-number">06</span>
        <span class="result-label">Staffs supervisés</span>
    </li>
    <li>
        <span class="result-number">500M</span>
        <span class="result-label">FCFA mobilisés</span>
    </li>
</ul>
</td>
</tr>
</table>
</div>


<!-- ================= 2 ================= -->
<div class="exp-card">
<h3>RESPONSABLE SUIVI-ÉVALUATION | CROIX-ROUGE BENINOISE (CRB)| 2023-2024</h3>

<table>
<tr>

<td>
<ul>
<li>Planification et suivi des activités santé</li>
<li>Évaluation des projets du département santé</li>
<li>Digitalisation des outils des projets du département</li>
<li>Fiabilisation des données </li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=audrey.adjai@croixrougebenin.org" target="_blank"> <i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i>Réf CRB
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">120</span>
        <span class="result-label">Outils de suivi numérisés</span>
    </li>
    <li>
        <span class="result-number">95</span>
        <span class="result-label">Acteurs formés</span>
    </li>
    <li>
        <span class="result-number">74</span>
        <span class="result-label">FOSA évaluées</span>
    </li>
</ul>
</td>


</tr>
</table>
</div>


<!-- ================= 3 ================= -->
<div class="exp-card">
<h3>ÉPIDÉMIOLOGISTE | MINISTÈRE DE LA SANTÉ | 2020-2022</h3>

<table>
<tr>

<td>
<ul>
<li>Contribution à la gestion COVID-19</li>
<li>Dépistage et vaccination COVID-19</li>
<li>Suivi & gestion des données cliniques et biologiques</li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=anges_demon@yahoo.fr" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i>
Réf Ministère
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">70</span>
        <span class="result-label">Agents formés</span>
    </li>
    <li>
        <span class="result-number">15</span>
        <span class="result-label">Superviseurs encadrés</span>
    </li>
</ul>
</td>


</tr>
</table>
</div>


<!-- ================= 4 ================= -->
<div class="exp-card">
<h3>POINT FOCAL SANTÉ | CROIX-ROUGE BENINOISE (CRB) | 2024-2025</h3>

<table>
<tr>

<td>
<ul>
<li>Coordination avec UNICEF / CICR</li>
<li>Management équipe, suivi budgétaire & logistique</li>
<li>Analyse & reporting</li>
<li>Co-coordination santé/nutrition/WASH</li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=audrey.adjai@croixrougebenin.org" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i>
Réf CRB
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">90</span>
        <span class="result-label">Agents terrains formés</span>
    </li>
    <li>
        <span class="result-number">15210</span>
        <span class="result-label">Sensibilisés</span>
    </li>
    <li>
        <span class="result-number">73 | 140</span>
        <span class="result-label">Latrines réaliées | Puits traités</span>
    </li>
</ul>
</td>

</tr>
</table>
</div>

<!-- ================= 6 ================= -->
<div class="exp-card">
<h3>DATA MANAGER / MEMISA | 2020</h3>

<table>
<tr>

<td>
<ul>
<li>Rédaction protocole de recherche</li>
<li>Digitalisation outils</li>
<li>Analyse dépenses santé</li>
<li>Restitution résultats</li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=esambieni@yahoo.fr" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i>
Réf CP
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">1320</span>
        <span class="result-label">Ménages étudiés</span>
    </li>
    <li>
        <span class="result-number">2O</span>
        <span class="result-label">Agents formés</span>
    </li>
    <li>
        <span class="result-number">03</span>
        <span class="result-label">Outils numérisés</span>
    </li>
</ul>
</td>

</tr>
</table>
</div>


<!-- ================= 7 ================= -->
<div class="exp-card">
<h3>CHERCHEUR ASSOCIÉ | Cabinet R-SUD & LASDEL | Dépuis 2016</h3>

<table>
<tr>

<td>
<ul>
<li>Rédaction de protocoles de recherche</li>
<li>Supervision collecte de données</li>
<li>Fiabilisation & analyses statistiques</li>
<li>Communication scientifique</li>
</ul>
<!-- BOUTON MAIL DISCRET -->
<a class="mail-btn" href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=esambieni@yahoo.fr" target="_blank"><i class="fas fa-envelope" style="color: #f6de04; padding: 0.1em;"></i>
Réf CP
</a>
</td>

<td class="results">
<ul>
    <li>
        <span class="result-number">08</span>
        <span class="result-label">Projets contribués</span>
    </li>
    <li>
        <span class="result-number">150</span>
        <span class="result-label">Agents formés</span>
    </li>
    <li>
        <span class="result-number">20</span>
        <span class="result-label">Supervisions</span>
    </li>
    <li>
        <span class="result-number">O8</span>
        <span class="result-label">Bases analysées</span>
    </li>
</ul>
</td>


</tr>
</table>
</div>
</div>
<!-- ========================= -->

<!-- ========================= -->


<!-- =========================================
     ORGANISATION DE LA PARTIE FINALE DU CV
========================================= -->

<div class="end-layout">

  <!-- =====================================
       ZONE GAUCHE : COMPÉTENCES TECHNIQUES
  ====================================== -->

  <section class="skills-zone">

    <h2 class="skills-heading">Compétences techniques</h2>

    <div class="skills-grid">

      <!-- CARTE 1 -->
      <div class="skill-panel">
        <h3>Statistiques &amp; épidémiologie</h3>
        <ul>
          <li>Analyse de survie </li>
          <li>Modélisation statistique multivariée</li>
          <li>Analyse de données longitudinales</li>
          <li>Études de cohortes & analyses observationnelles</li>
        </ul>
      </div>

      <!-- CARTE 2 -->
      <div class="skill-panel">
        <h3>Machine Learning &amp; Data Science</h3>
        <ul>
          <li>Scikit-learn </li>
          <li>XGBoost</li>
          <li>Statsmodels et statsmodels.formula.api</li>
          <li>Développement de modèles prédictifs</li>
        </ul>
      </div>

      <!-- CARTE 3 -->
      <div class="skill-panel">
        <h3>Automatisation des tâches répétitives</h3>
        <ul>
          <li>Python + Kobocollect + Excel + Power BI + Word</li>
        </ul>
      </div>

      <!-- CARTE 4 -->
      <div class="skill-panel">
        <h3>Analyse spatiale &amp; SIG</h3>
        <ul>
          <li>Geopandas : analyse de données géospatiales</li>
          <li>Folium : cartographie interactive</li>
          <li>Création de heatmaps et analyses de densité</li>
        </ul>
      </div>

      <!-- BLOC CENTRAL DES LOGICIELS -->
      <div class="tools-overlay">
        <strong>Environnement technique</strong>
        Python<br>
        R<br>
        QGIS<br>
        Power BI (en initiation)<br>
        DHIS2 (en initiation)
      </div>

    </div>
  </section>


  <!-- =====================================
       ZONE DROITE : INFORMATIONS
  ====================================== -->

  <aside class="info-zone">

    <!-- LANGUES -->
    <div class="info-block">
      <strong>Langues parlées :</strong>
      Français | Anglais (basique) | Ditamari | Dendi | Lokpa | Yom
    </div>


    <!-- PUBLICATIONS -->
    <div class="info-block">
      <strong>Publications :</strong>
      7 publications
      <br>
      <a href="https://drive.google.com/drive/folders/1NQqr-PkpaMQSjKXZGOiM8TX8XOwjFfGD?usp=drive_link"
         class="btn"
         target="_blank">
        Voir PDF
      </a>
    </div>


    <!-- MÉMOIRES -->
    <div class="info-block">
      <strong>Mémoires co-dirigés :</strong>
      02 en santé publique, 2022
      <br>
      <a class="mail-btn"
         href="https://script.google.com/macros/s/AKfycby8iM2EWzAUJAV4qg4KKdaymjVvDjLHHQRtJhEjAYvNucsjdmXBP0f3qKyzVtdTqMQk5w/exec?ref=yessito_fr@yahoo.fr"
         target="_blank">
        Contact réf. administrative
      </a>
    </div>


    <!-- SIGNATURE -->
    <div class="signature">
      Signature
    </div>

  </aside>

</div>





