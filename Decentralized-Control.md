This week we will learn how a very simple biologically inspired controller can support locomotion. The readings will guide you through the basic concepts in decentralised control. A short introduction to those concepts will be given in class. The concept of decentralised control will be strengthened through exercises using the Neuromechanical model introduced in the readings.

# Required reading:
- [Cruse](https://moodle.epfl.ch/pluginfile.php/2323895/course/section/241288/cruse-insect_walking.pdf) et al (2007) "Insect walking is based on a decentralized architecture revealing a simple and robust controller"

# Main ressource for this Introduction:
- [Neveln](https://www.nature.com/articles/s41467-019-11613-y) et al (2019) "Information-based centralization of locomotion in animals and robots." Nature Communications

# Decentralised control:

To approach the complex subject of decentralised vs centralised control we are going to go through a series of examples and define their level of centralisation/decentralisation. In the end we will review the concept through an interesting formalism taken from information theory.

## Centralised/Decentralised controller in biological agents:


### Stick insects locomotion and Cruse rules:
Evidences of independent stepping modules exist in the stick insect. Indeed early experiment were one leg of the insect was coupled to a slower treadmill than the five other legs showed that the stepping rhythm could be different in different legs. Wether the leg was oscillating higher or lower frequencies, it remained coordinated with the others as reported by [Bässler et al](https://www.sciencedirect.com/science/article/pii/S016501739800006X?via%3Dihub) Fig.1.  Through further experiments on crayfish and stick insects, [H.Cruse](https://www.sciencedirect.com/science/article/pii/016622369090057H) hypothesised that the stick insect locomotion could be emerging from 6 separate leg controllers. Through a set of 6 rules, applied to the neighbouring legs, the arthropods could coordinate their stepping pattern and generate forward locomotion. You will get to learn those rules better as they are the subject of this week's tutorial. The rules directed toward the coupled legs are the following: Lift off is surpressed when one leg is in swing, step initiation is favoured upon leg touchdown, step initiation is enforced when reaching the end of the stance, posterior leg aim at the same foothold as anterior legs (following), stance is slowed down upon increased load and finally, when a leg steps on another readjustment is enforced. Based on the success of those rules it is highly likely that the stick insects are internally using them. H.Cruse could build a robust controller: [Walknet](https://link.springer.com/article/10.1007/s00422-013-0563-5) based on those rules. As long as the sensory signals used to retrieve the state of the leg is not processed centrally, this is a very good exemple of decentralised control.

<img align="center" width="300## " src="https://ars.els-cdn.com/content/image/1-s2.0-S016501739800006X-gr2.gif"><figcaption align = "center"><b>Fig.1 - Separated leg oscillate at a lower frequency when on a slower treadmill but remains coordinated</b></figcaption>

### Cockroach locomotion:


## Centralised/Decentralised controller in robots:


## Concept
What unifies concepts of centralisation is the amount of information a control signal shares about the global state of the system compared to the amount shared with the local state is greater for more centralized systems than the amount shared with the local state

## Advantages
### In biological agents

### In robots

# Tutorial on decentralised control:
We have built a tutorial making use of a decentralised controller to generate flat terrain locomotion. Your goal will be to build a more advanced decentralised controller that would be complex-terrain-proof.