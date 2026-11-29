\documentclass[10pt,a4paper]{article}

% ---------- Packages ----------
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{lmodern}
\usepackage[french]{babel}
\usepackage[margin=1.3cm,top=1.1cm,bottom=1cm]{geometry}
\usepackage{titlesec}
\usepackage{xcolor}
\usepackage[hidelinks]{hyperref}
\usepackage{microtype}

\pagestyle{empty}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0pt}
\linespread{1.03}

% ---------- Colors ----------
\definecolor{accent}{HTML}{1F4E9C}
\definecolor{gris}{HTML}{555555}

% ---------- Sections ----------
\titleformat{\section}{\large\bfseries\color{accent}}{}{0pt}{}[\vspace{-6pt}\color{accent}\titlerule]
\titlespacing*{\section}{0pt}{7pt}{5pt}

% ---------- Custom commands ----------
% \project{Title}{Stack}
\newcommand{\project}[2]{%
  \textbf{#1}\hfill {\small\color{gris}#2}\par\vspace{1pt}}

% \bulletitem{Text}
\newcommand{\bulletitem}[1]{%
  \noindent\hangindent=1.3em\hangafter=1
  \hspace{0.4em}\textbullet\hspace{0.5em}#1\par}

% \skill{Label}{Content}
\newcommand{\skill}[2]{\noindent\textbf{#1 :} #2\par\vspace{1.5pt}}

\begin{document}

% ---------- Header ----------
\begin{center}
  {\Huge\bfseries Amira Bouabid}\\[4pt]
  {\small
  \href{mailto:amirabouabid34@gmail.com}{amirabouabid34@gmail.com} \,|\,
  \href{https://www.linkedin.com/in/amira-bouabid-2b80a3352/}{LinkedIn} \,|\,
  \href{https://github.com/TON-USERNAME}{GitHub} \,|\,
  +216 92 734 724 \,|\, Sousse, Tunisie}
\end{center}

% ---------- Profile ----------
\section{Profil}
Étudiante en 3\textsuperscript{e} année de Licence en Sciences Informatiques -- Génie Logiciel (ISSAT Sousse), à la recherche d'un PFE de 4 à 6 mois. Expérience concrète en agents IA et automatisation (n8n, Hermes Agent, LLMs, prompt engineering) acquise lors de deux stages chez Proxym. Intéressée par l'IA appliquée et la création d'agents intelligents à valeur métier.

% ---------- Experience ----------
\section{Expériences Professionnelles}
\project{Proxym -- Sousse \textbullet{} Stagiaire IA \& Automatisation (2 stages)}
{Juin--Juil. 2025 \,|\, Juin--Juil. 2026}
\bulletitem{\textbf{2025 :} conception d'un agent IA (n8n, Python, JavaScript) qui analyse les retours QA, classifie les bugs et alimente automatiquement leur suivi dans ClickUp.} % AJOUTE ICI TON RESULTAT CHIFFRE REEL
\bulletitem{\textbf{2026 :} workflow agentique avec Hermes Agent pour structurer et compléter les spécifications fonctionnelles (FSD) à partir des retours QA, avec optimisation des prompts et des tokens consommés.} % AJOUTE ICI TON RESULTAT CHIFFRE REEL

% ---------- Projects ----------
\section{Projets Académiques \& Personnels}

\project{OpportunityRadar -- Veille et scoring d'opportunités}
{Python \textperiodcentered{} FastAPI \textperiodcentered{} React \textperiodcentered{} Gemini API}
\bulletitem{Collecte automatique d'opportunités (appels d'offres, actualités technologiques) depuis des sources publiques, puis extraction des informations clés par LLM (entreprise, besoin, budget, échéance).}
\bulletitem{Scoring explicable de 0 à 100 selon un profil cible, avec dashboard web (graphiques, filtres, suivi des statuts) et API REST.}

\vspace{4pt}

\project{NutriScan AI -- Application mobile intelligente de nutrition}
{Flutter \textperiodcentered{} FastAPI \textperiodcentered{} Gemini API}
\bulletitem{Application mobile Full Stack analysant les repas par image : aliments, portions, calories et macronutriments.}
\bulletitem{Suivi quotidien et recommandations personnalisées via un backend IA (historiques, profils).}

\vspace{4pt}

\project{Smart Pharma -- Recherche pharmaceutique multimodale}
{CLIP \textperiodcentered{} Whisper \textperiodcentered{} Elasticsearch}
\bulletitem{Moteur de recherche de médicaments par texte, image et voix.}
\bulletitem{Indexation Elasticsearch et modèles multimodaux pour l'extraction et le classement d'informations pertinentes.}

\vspace{4pt}

\project{FireGuard -- Détection intelligente d'incendies}
{Python \textperiodcentered{} YOLO11 \textperiodcentered{} PyTorch \textperiodcentered{} React \textperiodcentered{} FastAPI}
\bulletitem{Application web de détection du feu, de la fumée et des personnes par vision par ordinateur (YOLO11, PyTorch), en temps réel.}
\bulletitem{Backend FastAPI et interface React pour l'analyse des flux vidéo et l'affichage des détections.}

\vspace{4pt}

\project{QueueFlow Clinic -- Files d'attente en temps réel}
{React \textperiodcentered{} NestJS \textperiodcentered{} TypeScript \textperiodcentered{} PostgreSQL \textperiodcentered{} Socket.io}
\bulletitem{Application web de gestion des files d'attente pour cliniques : borne patient, écran de salle et suivi mobile du patient.}
\bulletitem{Synchronisation temps réel (WebSockets), priorité des urgents et calcul de l'attente estimée.}

% ---------- Technical skills ----------
\section{Compétences Techniques}
\skill{IA \& Agents}{Agentic AI, LLMs, IA générative, Prompt Engineering, n8n, Machine Learning}
\skill{Développement}{Python, JavaScript, TypeScript, Java, React, Node.js, NestJS, FastAPI, API REST, Flutter, Dart}
\skill{Données}{SQL, PostgreSQL, Elasticsearch}
\skill{Outils \& Méthodes}{Git, GitHub, Docker, Postman, Agile (Scrum), Odoo}

% ---------- Soft skills ----------
\section{Compétences Personnelles}
\vspace{2pt}
{\normalfont Esprit d'analyse \hfill Collaboration \hfill Proactivité \hfill Adaptabilité et autonomie}

% ---------- Associations ----------
\section{Vie Associative}
\bulletitem{\textbf{HR Manager, IEEE ISSATSO SB (2026) :} recrutement et intégration des membres, coordination inter-équipes, organisation d'événements.}
\bulletitem{\textbf{Responsable d'unité, Scouts Kalaa Sghira :} encadrement de 15 Jeannettes, planification et animation d'activités éducatives.}

% ---------- Education ----------
\section{Formation}
\textbf{Licence en Sciences Informatiques -- Génie Logiciel} \hfill {\small\color{gris}2024 -- 2027}\\
ISSAT Sousse, Tunisie\\
\textbf{Modules clés :} Intelligence artificielle, Bases de données, Développement Web, Algorithmique.

% ---------- Languages ----------
\section{Langues}
Arabe : natif \quad Français : courant \quad Anglais : courant

\end{document}
