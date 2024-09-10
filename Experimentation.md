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


## Différentes experimentations

- Modification de la dimension de la région d'intérêt 

- Modification des différents nombres de particules (N=50, N=100, N=200, N=300)

- Modification avec histogramme de couleurs RGB

- Modification avec histogramme de niveaux de gris
<br/>
<br/>




## Eperimentation 1 : Modification de la dimension de la région d'intérêt

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_detection_cible.png" /><br/>
  Capture d'écran du programme avec une petite et une grande fenêtre pour le suivi d'objet.<br/>
</p>
<br/>


**Commentaires**:

<p align='justify'>Plus la région grandit, plus le temps de calcul devient important. Ici, le nombre d'erreur augmente.</p><br/>

<p align='justify'>Mais théoriquement[2], l'inconvénient, quand on utilise l'histogramme de couleur, est que si un objet similaire est dans le champ de vision, celui-ci risque d'avoir des états similaires.</p><br/>

<p align='justify'>Dans cette vidéo, l'objet cible étant un visage et étant la seul personne, il y a peu de chance d'avoir le même état que l'objet cible.</p><br/>
<br/>
<br/>


## Experimentation 2  : Suivi avec différents nombres de particules

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_particules_number.png" /><br/>
  Capture d'écran du programme avec les différents nombres de particules pour la détection.<br/>
</p>
<br/>
<br/>


### Commentaires:

On peut constater que plus le nombre de particules augmente, plus le suivi devient précis.</p><br/>

<p align='justify'>Au départ avec 50 particules, il y a quelques erreurs quand l'objet est en mouvement et qu'il s'occulte. À 100 particules, le suivi devient un peu plus stable. À 300, les particules sont toutes sur les régions de peau.</p><br/>

<p align='justify'>On remarque également que lorsqu'il rencontre de grandes régions différentes mais uniformes, comme l'ordinateur dans cette vidéo, il reste quelques points qui ne sont pas sur leur cible avec très peu de particules.</p>
<br/>
<br/>





## Experimentatation 3: Histogramme couleur vs histogramme de niveaux de gris

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_histogram_coulor_and_gray.png" /><br/>
  Capture d'écran du programme avec un histogramme couleurs puis un avec niveau de gris.<br/>
</p>
<br/>


**Commentaire**:

<p align='justify'>Je peux constater qu'il y a une erreur au niveau de mon code mais théoriquement[1], l'histogramme de couleur améliore le suivi par état[1] car il donne plus d'informations contrairement au niveau de gris.</p>
<br/>
<br/>



## Discussion: Forces et faiblesse de la méthode

<p align='justify'>La méthode de filtre de particules est une bonne méthode de suivi car elle est résistante au bruit de l'arrière-plan et à l'occultation partielle des objets suivis.</p><br/>

<p align='justify'>L'histogramme de couleur permet de donner plus d'information sur l'objet mais aussi améliore le suivi par état quand il est utilisé avec les filtres à particules.</p><br/>

<p align='justify'>La pondération permet de réduire le nombre de particule nécessaire au suivi sans affecter la précision, bien au contraire.</p><br/>

<p align='justify'>Par contre, il est nécessaire d'avoir un nombre suffisament grand de particules pour que la précision soit bonne, ce qui entraine un coût au niveau du temps de calcul.</p><br/>
<br/>



## References

[1] Site web Researchgate, titre ''[Direction Based Modified Particle Filter for Vehicle Tracking](https://www.researchgate.net/publication/284431672_Direction_Based_Modfied_Particle_Filter_for_Vehicle_Tracking)" Novembre 2015
<br/>

[2] Site web Researchgate, titre ''[Assessment of Vision-Based Vehicle Tracking for Traffic Monitoring Applications](https://www.researchgate.net/publication/331858802_Assessment_of_Vision-Based_Vehicle_Tracking_for_Traffic_Monitoring_Applications)" , auteur : [Dale Joshua R. Del Carmen](https://www.researchgate.net/profile/Dale_Carmen) et [Rhandley Cajote](https://www.researchgate.net/profile/Rhandley_Cajote), Novembre 2018.<br/>
<br/>
<br/>




