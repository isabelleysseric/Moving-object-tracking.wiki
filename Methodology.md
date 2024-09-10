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


## Implementation


### First Step: Appearance model

<p align='justify'>First, we build the appearance model by searching for all the information needed to describe the target object:</p><br/>
<ul>
  <li><b>Video information</b>: We retrieve the video and its technical information (number of frames, height, width, etc.)</li>
  <li><b>First frame information</b>: We retrieve the information from the first frame to model the appearance of our tracked object:</li>
  <ul>
    <li><b>The frame</b>: Very narrow frame to contain the tracked object and eliminate as much background as possible</li>
    <li><b>The color histogram</b>: Color histogram to describe the information in the frame, therefore the object</li>
    <li><p align='justify'><b>The particle filter</b>: We generate a random number for our filter based on the height and width of our frame and the number of particles we want to use.</p></li>
  </ul>
</ul>
<br/>


### Second Step: Motion model

<p align='justify'>Secondly, we build the motion model to predict its location in the next frames:</p><br/>
<ul>
  <li><b>Initialization</b>: We initialize the histogram tracking.</li>
  <li><b>For each frame</b>, not counting the first:</li>
  <ul>
    <li>Retrieve the frame and its color information</li>
    <li><p align='justify'>Activate the color histogram tracking that compares the frame with the previous frame (In my code independently unfortunately)</p></li>
    <li>Search for the same frame as in the previous state</li>
    <li>Generate new frames for the future frame</li>
    <li><p align='justify'>Then for each, check its similarity with the frame that is in the previous frame according to its state.</p></li>
    <li><p align='justify'>calculate the cumulative probabilities for each frame to determine the current state among them. It will be the one with the highest weight.</p></li>
    <li>Display the current state of each frame with a point.</li>
  </ul>
</ul>
<br/>
<br/>


