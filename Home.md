# Suivi d'objets en mouvement<br/>*Modele d'apparance et Modele de mouvement *
<br/>
<br/>

<p align='center'>
  <a href="https://github.com/isabelleysseric/Moving-object-tracking">Moving-object-tracking</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Moving-object-tracking/wiki">Moving-object-tracking</a> (Wiki)<br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn) <br/>
</p>
<br/>
<br/>


## Introduction

<p align="justify">Ce travail implémente un algorithme de suivi d'objets en mouvement selon l'approche de filtre de particules, plus précisemment, un algorithme de suivi par noyau selon l'approche du filtre à particules.</p><br/>

<p align="justify">Composantes:</p>
<ul>
  <li>Modèle d'apparence</li>
  <li>Modèle de mouvement</li>
</ul>
<br/>
<br/>


## Discussion

### Forces et faiblesse de la méthode

<p align='justify'><b>La méthode de filtre de particules</b> est une bonne méthode de suivi car elle est résistante au bruit de l'arrière-plan et à l'occultation partielle des objets suivis.</p><br/>

<p align='justify'><b>L'histogramme de couleur</b> permet de donner plus d'information sur l'objet mais aussi améliore le suivi par état quand il est utilisé avec les filtres à particules.</p><br/>

<p align='justify'><b>La pondération</b> permet de réduire le nombre de particule nécessaire au suivi sans affecter la précision, bien au contraire.</p><br/>

<p align='justify'>Par contre, il est nécessaire d'avoir un nombre suffisament grand de particules pour que la précision soit bonne, ce qui entraine un coût au niveau du temps de calcul.</p><br/>
<br/>



## References

[1] Site web Researchgate, titre ''[Direction Based Modified Particle Filter for Vehicle Tracking](https://www.researchgate.net/publication/284431672_Direction_Based_Modfied_Particle_Filter_for_Vehicle_Tracking)" Novembre 2015
<br/>

[2] Site web Researchgate, titre ''[Assessment of Vision-Based Vehicle Tracking for Traffic Monitoring Applications](https://www.researchgate.net/publication/331858802_Assessment_of_Vision-Based_Vehicle_Tracking_for_Traffic_Monitoring_Applications)" , auteur : [Dale Joshua R. Del Carmen](https://www.researchgate.net/profile/Dale_Carmen) et [Rhandley Cajote](https://www.researchgate.net/profile/Rhandley_Cajote), Novembre 2018.<br/>
<br/>
<br/>



