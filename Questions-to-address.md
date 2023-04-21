## Brief background on the mini-project

Until now in BIOENG-456, we’ve focused on how to think about other people’s science through presentations and critique of primary literature. We’ve also practiced programming the behaviors of artificial agents in Webots using Python.

For this mini-project, we’d like to delve deeper into hands-on work, exploratory experiments, and synthesis of results through a mini-project in which you design motor controllers for a state-of-the-art neuromechanical simulation of an insect, the fly Drosophila melanogaster (see [Lobato-Ríos et al., Nature Methods, 2022](https://www.nature.com/articles/s41592-022-01466-7)). For more details see the Wiki [here](https://github.com/NeLy-EPFL/cobar-miniproject-2023/wiki). Briefly, we will be exploring controllers for walking based on (i) decentralized algorithms (see [Cruse et al., 2007](https://royalsocietypublishing.org/doi/full/10.1098/rsta.2006.1913)), (ii) central pattern generators (CPGs, see [Ijspeert et al., Science, 2007](https://www.science.org/doi/full/10.1126/science.1138353) and [Crespi et al., IEEE Robotics, 2013](https://ieeexplore.ieee.org/document/6416074)), and/or (iii) deep reinforcement learning (see [Arulkumaran et al., IEEE, 2017](https://ieeexplore.ieee.org/document/8103164) and [Peng et al., Robotics Science and Systems, 2020](https://roboticsconference.org/2020/program/papers/64.html)). These three represent dominant conceptual views on how to design and implement motor control. However, it is likely that some synthesis of these approaches can yield exciting and even more robust controllers! 

**Please address each of the following questions in your report over the next few weeks.** They will help you get up to speed on state-of-the-art algorithms. You will be at the frontiers of this science because you will be the first to implement and explore them in our insect model. **We also strongly encourage you to be creative in analyzing and exploring these controllers to potentially make new and exciting discoveries!**


## Part I: Getting to know NeuroMechFly in MuJoCo

**Task:** Familiarize yourself with the [mini-project wiki](https://github.com/NeLy-EPFL/cobar-miniproject-2023/wiki) and the [documentation](https://nely-epfl.github.io/flygym/) for the FlyGym package. In particular, follow the tutorial notebooks under “Interacting with an Environment MuJoCo Specifics” → “MuJoCo Specifics” → “Tutorials” in the documentation.

**Questions to address in your Mini-Project Report:**

1. NeuroMechFly
    1. In brief, why was the NeuroMechFly model developed?
    2. How was NeuroMechFly developed?
    3. What are some of the current limitations of NeuroMechFly?
2. Body segments and joints
    1. How many body segments are there in the NeuroMechFly biomechanical model?
    2. How many joints are there in the NeuroMechFly biomechanical model?
    3. Explain how a joint is different from a body segment, as well as how a joint is defined differently in the physics simulator compared to in the real fly.
3. Simplifying the biomechanical model
    1. Which body segments and joints were identified as most relevant for walking? How was this determined?
    2. Are you actuating all of these joints? If not, how did you select which ones to actuate?
4. Simulation timestep
    1. How does the simulation timestep Δt affect the results of your simulation? In other words, what happens if Δt is too big or too small?
    2. How did you choose an appropriate Δt?
5. Joint stiffness
    1. How does the joint stiffness affect the simulation? In other words, what happens if the joint stiffness is too high or too low?
    2. How did you choose an appropriate joint stiffness value?


## Part II: Decentralized (feedback-based) control

**Task:** Build a controller using the decentralized control approach explained in the course tutorial of Week 9.

**Questions to address in your Mini-Project Report:**

1. Coordination rules
    1. Which rules did you implement for the decentralized controller?
    2. Did you implement any rules that are not defined in Cruse et al. (2017)?
    3. What other rules can you think of?
    4. Why do you think the rules you selected are the most relevant?
2. Implementation
    1. How did you implement the rules in the simulation?
    2. How can different body parts “know” the state (e.g., stance or swing phase) of other body parts in silico (in the computer simulation)?
    3. How can they know the state of other body parts in vivo (in the real animal)?
3. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked best?
4. Descending modulation: How might a small number of descending neurons projecting from the brain to the motor center (VNC) modulate locomotor behaviors coordinated by these decentralized control rules?

## Part III: Centralized (CPG-based) control

**Task:** Build a controller using the centralized control approach explained in the course tutorial of Week 10.

**Questions to address in your Mini-Project Report:**

1. Implementation: How are CPGs and their coupling to one another modeled in your controller? Which mathematical tools/constructions did you use to implement them?
2. CPG configuration
    1. How many CPGs did you use and why?
    2. How might the CPG-only controller be improved by adding sensory feedback? Concretely explain how your implementation could be modified to incorporate sensory feedback.
3. Descending modulation: How can the brain, through a small number of descending neurons extending from the brain to the VNC, modulate the behaviors driven by these coupled CPGs?
4. CPG-based and non-CPG-based limb coordination
    1. CPGs are suited for rapid, cyclic movements that do not rely heavily on sensory feedback. If the fly is performing more complex motor behaviors such as gap crossing, do you hypothesize that the role played by the CPGs will change?
    2. If so, how can your implementation of the CPGs be adopted to accommodate both CPG-controlled and non-CPG-controlled motor behaviors using the same “hardware” (legs)? Note: “non-CPG” control strategies might include decentralized and rule-based as above, or more detailed descending drive from the brain.
5. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked?

## Part IV: Controller trained through reinforcement learning

**Task:** Build a controller using deep reinforcement learning as explained in the course tutorial of week 11.

**Questions to address in your Mini-Project Report:**

1. Reward function
    1. What is your reward function?
    2. Did you have to add any regularization, penalty, or other constraint in order to avoid unnatural limb movements during locomotion?
    3. How can multiple high-level objectives be combined, and how might this improve the performance of the model?
2. Neural network architecture
    1. What kind of neural network did you use?
    2. What are the inputs and outputs?
    3. In what ways is your neural network biologically realistic or unrealistic?
3. Degrees of freedom (DoFs)
    1. How many DoFs did you actuate?
    2. Discuss the effectiveness of RL-based optimization with different (i.e., smaller or larger) numbers of DoFs
4. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked?
5. Descending modulation: How can the brain, through a small number of descending neurons extending from the brain to the VNC, modulate the behaviors controlled by your neural network?
6. Multiobjective Optimization
    1. Research the concept of Multiobjective Optimization. How is this different from simply adding multiple reward terms together?
    2. Explain what a Pareto Front is and how it applies to optimizing a controller for fly locomotion.
    3. What are the advantages of population-based optimization over training a single controller with RL?

## Part V: Comparing approaches and building a more robust, hybrid controller

**Task 1:** Evaluate the three controllers you have built.

**Questions to address in your Mini-Project Report:**

1. For each of the three control principles we have explored thus far, explain its advantages and drawbacks compared with the other control principles.
2. Speed and stability metrics
    1. Explore speed (in terms of distance traveled in 1 second) and stability metrics for each of the three controller approaches. Which controller, optimized for speed or stability, is the most efficient for locomotion over simple terrain?
    2. Which controller, optimized for speed or stability, is the most robust (unlikely to fail) for locomotion over complex terrain?
3. Additional metrics
    1. The distance traveled in 1 second (i.e., speed) and stability are only two metrics for evaluating a controller. For real animals, what other behavioral attributes might evolution be selecting for?
    2. Propose three other metrics beyond speed and stability, explain your rationale.
    3. Implement one of your proposed new metrics. Descriptively and quantitatively compare your original speed-based controller with the one designed using the new metric you proposed.

**Task 2:** Build a novel "hybrid" controller that combines more than one of the control strategies above (i.e., decentralized & RL, or CPG & RL, or decentralized & CPG, or all three).

**Further questions to address in your Mini-Project Report:**

4. Explore and comment on the performance of each control approach—(i) decentralized, (ii) CPG-based, (iii) RL-based, and (iv) your hybrid approach—on each of the three provided terrain types (flat, gapped, blocks), both qualitatively and quantitatively using the metrics above (i.e., speed, stability, and your new metric).
5. In this mini-project, you briefly explored various concepts for controlling a simulated fly. Based on the insights gained from this exploration, how would you approach the project if given a fresh start? Specifically, address:
    1. Potential ways to combine the three control strategies to mitigate their limitations
    2. The types of biological experiments that can be executed to identify which of these control approaches might be used in the real fly (you can use optogenetic stimulation/inactivation, imaging of neural activity, ablation, etc.).
6. Real flies (and other insects) can use claws on the tips of their legs to walk on vertical walls and overhanging ceilings. How might your control strategies be modified to enable this kind of locomotion?## Brief background on the mini-project

Until now in BIOENG-456, we’ve focused on how to think about other people’s science through presentations and critique of primary literature. We’ve also practiced programming the behaviors of artificial agents in Webots using Python.

For this mini-project, we’d like to delve deeper into hands-on work, exploratory experiments, and synthesis of results through a mini-project in which you design motor controllers for a state-of-the-art neuromechanical simulation of an insect, the fly Drosophila melanogaster (see [Lobato-Ríos et al., Nature Methods, 2022](https://www.nature.com/articles/s41592-022-01466-7)). For more details see the Wiki [here](https://github.com/NeLy-EPFL/cobar-miniproject-2023/wiki). Briefly, we will be exploring controllers for walking based on (i) decentralized algorithms (see [Cruse et al., 2007](https://royalsocietypublishing.org/doi/full/10.1098/rsta.2006.1913)), (ii) central pattern generators (CPGs, see [Ijspeert et al., Science, 2007](https://www.science.org/doi/full/10.1126/science.1138353) and [Crespi et al., IEEE Robotics, 2013](https://ieeexplore.ieee.org/document/6416074)), and/or (iii) deep reinforcement learning (see [Arulkumaran et al., IEEE, 2017](https://ieeexplore.ieee.org/document/8103164) and [Peng et al., Robotics Science and Systems, 2020](https://roboticsconference.org/2020/program/papers/64.html)). These three represent dominant conceptual views on how to design and implement motor control. However, it is likely that some synthesis of these approaches can yield exciting and even more robust controllers! 

**Please address each of the following questions in your report over the next few weeks.** They will help you get up to speed on state-of-the-art algorithms. You will be at the frontiers of this science because you will be the first to implement and explore them in our insect model. **We also strongly encourage you to be creative in analyzing and exploring these controllers to potentially make new and exciting discoveries!**


## Part I: Getting to know NeuroMechFly in MuJoCo

**Task:** Familiarize yourself with the [mini-project wiki](https://github.com/NeLy-EPFL/cobar-miniproject-2023/wiki) and the [documentation](https://nely-epfl.github.io/flygym/) for the FlyGym package. In particular, follow the tutorial notebooks under “Interacting with an Environment MuJoCo Specifics” → “MuJoCo Specifics” → “Tutorials” in the documentation.

**Questions to address in your Mini-Project Report:**

1. NeuroMechFly
    1. In brief, why was the NeuroMechFly model developed?
    2. How was NeuroMechFly developed?
    3. What are some of the current limitations of NeuroMechFly?
2. Body segments and joints
    1. How many body segments are there in the NeuroMechFly biomechanical model?
    2. How many joints are there in the NeuroMechFly biomechanical model?
    3. Explain how a joint is different from a body segment, as well as how a joint is defined differently in the physics simulator compared to in the real fly.
3. Simplifying the biomechanical model
    1. Which body segments and joints were identified as most relevant for walking? How was this determined?
    2. Are you actuating all of these joints? If not, how did you select which ones to actuate?
4. Simulation timestep
    1. How does the simulation timestep Δt affect the results of your simulation? In other words, what happens if Δt is too big or too small?
    2. How did you choose an appropriate Δt?
5. Joint stiffness
    1. How does the joint stiffness affect the simulation? In other words, what happens if the joint stiffness is too high or too low?
    2. How did you choose an appropriate joint stiffness value?


## Part II: Decentralized (feedback-based) control

**Task:** Build a controller using the decentralized control approach explained in the course tutorial of Week 9.

**Questions to address in your Mini-Project Report:**

1. Coordination rules
    1. Which rules did you implement for the decentralized controller?
    2. Did you implement any rules that are not defined in Cruse et al. (2017)?
    3. What other rules can you think of?
    4. Why do you think the rules you selected are the most relevant?
2. Implementation
    1. How did you implement the rules in the simulation?
    2. How can different body parts “know” the state (e.g., stance or swing phase) of other body parts in silico (in the computer simulation)?
    3. How can they know the state of other body parts in vivo (in the real animal)?
3. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked best?
4. Descending modulation: How might a small number of descending neurons projecting from the brain to the motor center (VNC) modulate locomotor behaviors coordinated by these decentralized control rules?

## Part III: Centralized (CPG-based) control

**Task:** Build a controller using the centralized control approach explained in the course tutorial of Week 10.

**Questions to address in your Mini-Project Report:**

1. Implementation: How are CPGs and their coupling to one another modeled in your controller? Which mathematical tools/constructions did you use to implement them?
2. CPG configuration
    1. How many CPGs did you use and why?
    2. How might the CPG-only controller be improved by adding sensory feedback? Concretely explain how your implementation could be modified to incorporate sensory feedback.
3. Descending modulation: How can the brain, through a small number of descending neurons extending from the brain to the VNC, modulate the behaviors driven by these coupled CPGs?
4. CPG-based and non-CPG-based limb coordination
    1. CPGs are suited for rapid, cyclic movements that do not rely heavily on sensory feedback. If the fly is performing more complex motor behaviors such as gap crossing, do you hypothesize that the role played by the CPGs will change?
    2. If so, how can your implementation of the CPGs be adopted to accommodate both CPG-controlled and non-CPG-controlled motor behaviors using the same “hardware” (legs)? Note: “non-CPG” control strategies might include decentralized and rule-based as above, or more detailed descending drive from the brain.
5. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked?

## Part IV: Controller trained through reinforcement learning

**Task:** Build a controller using deep reinforcement learning as explained in the course tutorial of week 11.

**Questions to address in your Mini-Project Report:**

1. Reward function
    1. What is your reward function?
    2. Did you have to add any regularization, penalty, or other constraint in order to avoid unnatural limb movements during locomotion?
    3. How can multiple high-level objectives be combined, and how might this improve the performance of the model?
2. Neural network architecture
    1. What kind of neural network did you use?
    2. What are the inputs and outputs?
    3. In what ways is your neural network biologically realistic or unrealistic?
3. Degrees of freedom (DoFs)
    1. How many DoFs did you actuate?
    2. Discuss the effectiveness of RL-based optimization with different (i.e., smaller or larger) numbers of DoFs
4. Parameters and hyperparameters
    1. Which parameters or hyperparameters did you have to tune manually?
    2. Which configuration of these (hyper)parameters worked?
5. Descending modulation: How can the brain, through a small number of descending neurons extending from the brain to the VNC, modulate the behaviors controlled by your neural network?
6. Multiobjective Optimization
    1. Research the concept of Multiobjective Optimization. How is this different from simply adding multiple reward terms together?
    2. Explain what a Pareto Front is and how it applies to optimizing a controller for fly locomotion.
    3. What are the advantages of population-based optimization over training a single controller with RL?

## Part V: Comparing approaches and building a more robust, hybrid controller

**Task 1:** Evaluate the three controllers you have built.

**Questions to address in your Mini-Project Report:**

1. For each of the three control principles we have explored thus far, explain its advantages and drawbacks compared with the other control principles.
2. Speed and stability metrics
    1. Explore speed (in terms of distance traveled in 1 second) and stability metrics for each of the three controller approaches. Which controller, optimized for speed or stability, is the most efficient for locomotion over simple terrain?
    2. Which controller, optimized for speed or stability, is the most robust (unlikely to fail) for locomotion over complex (gapped, blocks) terrain?
3. Additional metrics
    1. The distance traveled in 1 second (i.e., speed) and stability are only two metrics for evaluating a controller. For real animals, what other behavioral attributes might evolution be selecting for?
    2. Propose three other metrics beyond speed and stability, explain your rationale.
    3. Implement one of your proposed new metrics. Descriptively and quantitatively compare your original speed-based controller with the one designed using the new metric you proposed.

**Task 2:** Build a novel "hybrid" controller that combines more than one of the control strategies above (i.e., decentralized & RL, or CPG & RL, or decentralized & CPG, or all three).

**Further questions to address in your Mini-Project Report:**

4. Explore and comment on the performance of each control approach—(i) decentralized, (ii) CPG-based, (iii) RL-based, and (iv) your hybrid approach—on each of the three provided terrain types (flat, gapped, blocks), both qualitatively and quantitatively using the metrics above (i.e., speed, stability, and your new metric).
5. In this mini-project, you briefly explored various concepts for controlling a simulated fly. Based on the insights gained from this exploration, how would you approach the project if given a fresh start? Specifically, address:
    1. Potential ways to combine the three control strategies to mitigate their limitations
    2. The types of biological experiments that can be executed to identify which of these control approaches might be used in the real fly (you can use optogenetic stimulation/inactivation, imaging of neural activity, ablation, etc.).
6. Real flies (and other insects) can use claws on the tips of their legs to walk on vertical walls and overhanging ceilings. How might your control strategies be modified to enable this kind of locomotion?