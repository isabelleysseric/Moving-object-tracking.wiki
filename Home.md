<h1 align="center">Tracking Moving Objects<br><i>Appearance Model and Motion Model</i></h1>
<br/>
<br/>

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


## Introduction

<p align="justify">This work implements a moving object tracking algorithm based on the particle filter approach, more precisely, a kernel tracking algorithm based on the particle filter approach.</p><br/>

<p align="justify">Components:</p>
<ul>
  <li>Appearance model</li>
  <li>Motion model</li>
</ul>
<br/>
<br/>


## Discussion

### Strengths and weaknesses of the method

<p align='justify'><b>The particle filter method</b> is a good tracking method because it is robust to background noise and partial occlusion of the tracked objects.</p><br/>

<p align='justify'><b>The color histogram</b> allows to give more information about the object but also improves state tracking when used with particle filters.</p><br/>

<p align='justify'><b>Weighting</b> allows to reduce the number of particles needed for tracking without affecting the precision, quite the contrary.</p><br/>

<p align='justify'>On the other hand, it is necessary to have a sufficiently large number of particles for the precision to be good, which entails a cost in terms of computation time.</p><br/>
<br/>



## References

[1] ResearchGate website, Article "[Direction Based Modified Particle Filter for Vehicle Tracking](https://www.researchgate.net/publication/284431672_Direction_Based_Modfied_Particle_Filter_for_Vehicle_Tracking)" published in 2015
<br/>

[2] ResearchGate website, Article "[Assessment of Vision-Based Vehicle Tracking for Traffic Monitoring Applications](https://www.researchgate.net/publication/331858802_Assessment_of_Vision-Based_Vehicle_Tracking_for_Traffic_Monitoring_Applications)" , author: [Dale Joshua R. Del Carmen](https://www.researchgate.net/profile/Dale_Carmen) et [Rhandley Cajote](https://www.researchgate.net/profile/Rhandley_Cajote) published in 2018.<br/>
<br/>
<br/>



