<p align='center'>
  <a href="https://github.com/isabelleysseric/Moving-object-tracking">Moving-object-tracking</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Moving-object-tracking/wiki">Moving-object-tracking</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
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


