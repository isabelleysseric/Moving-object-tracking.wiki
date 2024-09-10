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


## Different experiments

- Changing the size of the region of interest

- Changing the different numbers of particles (N=50, N=100, N=200, N=300)

- Changing with RGB color histogram

- Changing with grayscale histogram
<br/>
<br/>




## First Experiment : Changing the size of the region of interest

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_detection_cible.png" /><br/>
  Screenshot of the program with a small and a large window for object tracking.<br/>
</p>
<br/>


**Comments**:

<p align='justify'>The larger the region, the longer the computation time becomes. Here, the number of errors increases.</p><br/>

<p align='justify'>But theoretically[2], the disadvantage, when using the color histogram, is that if a similar object is in the field of view, it risks having similar states.</p><br/>

<p align='justify'>In this video, the target object being a face and being the only person, there is little chance of having the same state as the target object.</p><br/>
<br/>
<br/>


## Second Experimentation : Tracking with different numbers of particles

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_particules_number.png" /><br/>
  Screenshot of the program with the different numbers of particles for the detection.<br/>
</p>
<br/>
<br/>


### Comments:

We can see that the more the number of particles increases, the more precise the tracking becomes.</p><br/>

<p align='justify'>At the beginning with 50 particles, there are some errors when the object is moving and it occludes itself. At 100 particles, the tracking becomes a little more stable. At 300, the particles are all on the skin regions.</p><br/>

<p align='justify'>We also notice that when it encounters large different but uniform regions, like the computer in this video, there are still some points that are not on their target with very few particles.</p>
<br/>
<br/>


## Third Experimentatation : Color histogram vs. grayscale histogram

<p align='center'>
  <img src="https://github.com/isabelleysseric/Moving-object-tracking/blob/main/images/tracking_histogram_coulor_and_gray.png" /><br/>
  Screenshot of the program with a color histogram then one with grayscale.<br/>
</p>
<br/>


**Comment**:

<p align='justify'>I can see that there is an error in my code but theoretically[1], the color histogram improves state-based tracking[1] because it gives more information unlike the gray level.</p>
<br/>
<br/>



## Discussion : Strengths and weaknesses of the method

<p align='justify'>The particle filter method is a good tracking method because it is resistant to background noise and partial occultation of the tracked objects.</p><br/>

<p align='justify'>The color histogram allows to give more information on the object but also improves state-based tracking when used with particle filters.</p><br/>

<p align='justify'>Weighting allows to reduce the number of particles needed for tracking without affecting the precision, quite the contrary.</p><br/>

<p align='justify'>On the other hand, it is necessary to have a sufficiently large number of particles for the precision to be good, which entails a cost in terms of time calculation.</p>
<br/>
<br/>



## References

[1] ResearchGate website, article "[Direction Based Modified Particle Filter for Vehicle Tracking](https://www.researchgate.net/publication/284431672_Direction_Based_Modfied_Particle_Filter_for_Vehicle_Tracking)" published in 2015
<br/>

[2] ResearchGate website, article "[Assessment of Vision-Based Vehicle Tracking for Traffic Monitoring Applications](https://www.researchgate.net/publication/331858802_Assessment_of_Vision-Based_Vehicle_Tracking_for_Traffic_Monitoring_Applications)" , authors: [Dale Joshua R. Del Carmen](https://www.researchgate.net/profile/Dale_Carmen) and [Rhandley Cajote](https://www.researchgate.net/profile/Rhandley_Cajote), published in 2018.<br/>
<br/>
<br/>




