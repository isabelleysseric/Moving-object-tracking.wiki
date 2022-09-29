[Moving-object-tracking](https://github.com/isabelleysseric/Moving-object-tracking) (GitHub)
&nbsp; • &nbsp;[Wiki Moving-object-tracking](https://github.com/isabelleysseric/Moving-object-tracking/wiki) (Wiki)
&nbsp; • &nbsp;[isabelleysseric.com](https://isabelleysseric.com) (Portfolio)
&nbsp; • &nbsp;[isabelle-eysseric](https://www.linkedin.com/in/isabelle-eysseric/) (Linkedin)  
<br/>
<br/>


## Implémentation


### Etape 1

<p align='justify'>Dans un premier temps, on construit le modèle d'apparence en cherchant toute
l'information nécessaire pour décrire l'objet cible:</p><br/>
<ul>
  <li>On récupère le vidéo et ses information techniques (nombre de trames, hauteur, largeur, etc</li>
  <li>On récupère l'information de la première trame pour modéliser l'apparence de notre objet suivi:</li>
  <ul>
    <li>Cadre très étroit pour contenir l'objet du suivi et éliminer le plus d'arrière-plan</li>
    <li>Histogramme de couleur pour décrire l'information dans le cadre donc l'objet</li>
    <li><p align='justify'>On génère un nombre aléatoire pour notre filtre en fonction de la hauteur et de la largeur de notre cadre et du nombre de particules que l'on souhaite utiliser.</p></li>
  </ul>
</ul>
<br/>


### Etape 2

<p align='justify'>Dans un deuxième temps, on construit le modèle de mouvement pour prédire son emplacement dans les prochaines trames:</p><br/>
<ul>
  <li>On initialise le suivi par histogramme.</li>
  <li>Pour chaque trame, sans compter la première:</li>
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


## Discussion


### Forces de la méthode

<p align='justify'>La méthode de filtre de particules est une bonne méthode de suivi car elle est résistante au bruit de l'arrière-plan et à l'occultation partielle des objets suivis.</p><br/>

<p align='justify'>L'histogramme de couleur permet de donner plus d'information sur l'objet mais aussi améliore le suivi par état quand il est utilisé avec les filtres à particules.</p><br/>

<p align='justify'>La pondération permet de réduire le nombre de particule nécessaire au suivi sans affecter la précision, bien au contraire.</p><br/>
<br/>
<br/>


### Forces de la méthode

<p align='justify'>Par contre, il est nécessaire d'avoir un nombre suffisament grand de particules pour que la précision soit bonne, ce qui entraine un coût au niveau du temps de calcul.</p><br/>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_detection_cible.png" /><br/>
  Capture d'écran du programme avec une petite et une grande fenêtre pour le suivi d'objet.<br/>
</p>
<br/>
<br/>


### Commentaires

<p align='justify'>Plus la région grandit, plus le temps de calcul devient important. Ici, le nombre d'erreur augmente.</p><br/>

<p align='justify'>Mais théoriquement[2], l'inconvénient, quand on utilise l'histogramme de couleur, est que si un objet similaire est dans le champ de vision, celui-ci risque d'avoir des états similaires.</p><br/>

<p align='justify'>Dans cette vidéo, l'objet cible étant un visage et étant la seul personne, il y a peu de chance d'avoir le même état que l'objet cible.</p><br/>
<br/>
<br/>


## Suivi avec différents nombres de particules

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_particules_number.png" /><br/>
  Capture d'écran du programme avec les différents nombres de particules pour la détection.<br/>
</p>
<br/>
<br/>


### Commentaires:

<p align='justify'>On peut constater que plus le nombre de particules augmente, plus le suivi devient précis.</p><br/>

<p align='justify'>Au départ avec 50 particules, il y a quelques erreurs quand l'objet est en mouvement et qu'il s'occulte. À 100 particules, le suivi devient un peu plus stable. À 300, les particules sont toutes sur les régions de peau.</p><br/>

<p align='justify'>On remarque également que lorsqu'il rencontre de grandes régions différentes mais uniformes, comme l'ordinateur dans cette vidéo, il reste quelques points qui ne sont pas sur leur cible avec très peu de particules.</p>
<br/>
<br/>


## Histogramme RGB vs histogramme de niveaux de gris

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_histogram_coulor_and_gray.png" /><br/>
  Capture d'écran du programme avec un histogramme couleurs puis un avec niveau de gris.<br/>
</p>
<br/>
<br/>


### Commentaire:

<p align='justify'>Je peux constater qu'il y a une erreur au niveau de mon code mais théoriquement[1], l'histogramme de couleur améliore le suivi par état[1] car il donne plus d'informations contrairement au niveau de gris.</p>
<br/>
<br/>