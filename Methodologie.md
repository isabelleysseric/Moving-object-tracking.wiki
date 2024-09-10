<h2 align="center">    

  <!-- GitHub -->
  <a href="https://github.com/isabelleysseric/">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" >
  </a>  

  <!-- Project Repo -->
  <a href="https://github.com/isabelleysseric/Moving-object-tracking/">
    <img src="https://img.shields.io/badge/Repo-Moving_object_tracking-green?style=for-the-badge&logo={Moving-object-tracking}&logoColor=white" >
  </a>

  <!-- Wiki Project -->
  <a href="https://github.com/isabelleysseric/Moving-object-tracking/wiki/">
    <img src="https://img.shields.io/badge/Wiki-Moving_object_tracking-green?style=for-the-badge&logo={Moving-object-tracking}&logoColor=white" >
  </a><br>
    
  <!-- AI Page -->
  <a href="https://isabelleysseric.ai/">
    <img src="https://img.shields.io/badge/AI-Page-blue?style=for-the-badge&logo={AI-Page}&logoColor=white" >
  </a>
    
  <!-- Portfollio -->
  <a href="https://isabelleysseric.com/Resume.html">
    <img src="https://img.shields.io/badge/Portfollio-bfbfbf?style=for-the-badge&logo={Portfollio}&logoColor=white" >
  </a>
    
  <!-- LinkedIn -->
  <a href="https://www.linkedin.com/in/isabelleysseric/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" >
  </a>
  <!-- GMAIL -->
  <a href="mailto: isabelleysseric@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" >
  </a>
  
  <!-- Docker Hub -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=for-the-badge&logo={dockerhub}&logoColor=#2496ed" >
  </a>

  <!-- Gazebo Sim -->
  <a href="https://hub.docker.com/u/isabelleysseric">
    <img src="https://img.shields.io/badge/Gazebo_Sim-orange?style=for-the-badge&logo={gazebosim}&logoColor=#2496ed" >
  </a><br/>
  
</h2>
<br/>


## Implémentation


### Etape 1: Modèle d'apparence

<p align='justify'>Dans un premier temps, on construit le modèle d'apparence en cherchant toute
l'information nécessaire pour décrire l'objet cible:</p><br/>
<ul>
  <li><b>Informations de la vidéo</b>: On récupère le vidéo et ses information techniques (nombre de trames, hauteur, largeur, etc</li>
  <li><b>Informations de la première trame</b>: On récupère l'information de la première trame pour modéliser l'apparence de notre objet suivi:</li>
  <ul>
    <li><b>Le cadre</b>: Cadre très étroit pour contenir l'objet du suivi et éliminer le plus d'arrière-plan</li>
    <li><b>L'histogramme de couleur</b>: Histogramme de couleur pour décrire l'information dans le cadre donc l'objet</li>
    <li><p align='justify'><b>Le filtre à particules</b>: On génère un nombre aléatoire pour notre filtre en fonction de la hauteur et de la largeur de notre cadre et du nombre de particules que l'on souhaite utiliser.</p></li>
  </ul>
</ul>
<br/>


### Etape 2: Modèle de mouvements

<p align='justify'>Dans un deuxième temps, on construit le modèle de mouvement pour prédire son emplacement dans les prochaines trames:</p><br/>
<ul>
  <li><b>Initialisation</b>: On initialise le suivi par histogramme.</li>
  <li><b>Pour chaque trame</b>, sans compter la première:</li>
  <ul>
    <li>Récupérer la trame et son information au niveau de la couleur</li>
    <li><p align='justify'>Activer le suivi de l'histogramme de couleur qui compare la trame avec la trame précédente (Dans mon code indépendament malheureusement)</p></li>
    <li>Chercher le même cadre qu'à l'état précédent</li>
    <li>Générer des nouveaux cadre pour le futur cade</li>
    <li><p align='justify'>Puis pour chacun, vérifier sa similarité avec le cadre qui se trouve à la trame précédente en fonction de son état.</p></li>
    <li><p align='justify'>calculer les probabilités cumulatives pour chaque cadre pour déterminer l'état courant parmi ceux-ci. Ce sera celui avec le poids le plus élevé.</p></li>
    <li>Afficher l'état courant de chaque cadre avec un point.</li>
  </ul>
</ul>
<br/>
<br/>


