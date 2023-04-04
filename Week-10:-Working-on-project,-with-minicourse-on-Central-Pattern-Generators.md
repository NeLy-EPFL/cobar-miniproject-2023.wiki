# Central Pattern Generators

## References on the topic
- [Crespi](https://moodle.epfl.ch/pluginfile.php/2323895/course/section/240509/Crespi-Salamandra_Robotica.pdf) et al (2013), "Salamandra Robotica II: An Amphibious Robot to Study Salamander-Like Swimming and Walking Gaits"
- [Ijspeert](https://moodle.epfl.ch/pluginfile.php/2323895/course/section/240509/Ijspeert2007.pdf) et al (2007) "From Swimming to Walking with a Salamander Robot Driven by a Spinal Cord Model"

## Concept

There is no precise definition of Central Pattern Generators (CPGs). However a common factor is that CPGs are a set of neurons that produce rhythmic outputs in the absence of rhythmic input. CPGs are often referred to in the study of spinal cord, where an input signal from the brain is converted in a rythm used for cyclic motion such as for instance walking, swimming, or flying.

It is hypothesised that the importance of CPGs over the explicit control by the brain increases when the stability of the locomotion decreases. A directly related open question is whether there are CPGs in humans (unstable locomotion). 

## Experimental evidence
There are multiple reported experiments where an oscillatory activity is measured in the spinal cord while only a constant input is given.
For instance, the isolated spinal cord of salamanders exhibits rythmic motor patterns when the whole circuit is stimulated chemically [(Delvolve et al., J. Neurophysiology, 1999)](https://journals.physiology.org/doi/full/10.1152/jn.1999.82.2.1074), figure below. Similarly, lampreys are reported to swim in response to the electrical stimulation of the mesencephalic locomotor region in the brain [(Sirota et al, EJN, 2008)](https://onlinelibrary.wiley.com/doi/full/10.1046/j.1460-9568.2000.00301.x). 

![image](https://user-images.githubusercontent.com/90772138/229758819-ab948e1b-72d9-4cfa-a805-7f2ecf5c1ea2.png)

The current findings show that CPGs can produce _fictive locomotion_, i.e. activity close to intact locomotion in the isolated preparations. CPGs can be activated by electrical signals seen as inputs to the locomotor system. Interestingly the motor patterns obtained can be different depending on the strength on the inputs. One example is found in cats, that can transition from walking to trotting and then gallop as the intensity of the electric stimulation is ramped up (Shik et al., 1966). Changing the drive to the CPGs is thus a way to control behaviour and select the desired motor program.

An other important mechanism for motor program selection is done through sensory feedback. The activity of CPGs can be triggered and modulated by local sensory inputs. One striking evidence for this is the example of a brainless cat put on a treadmill. In the work of Brown, a cat is held in place on top of a treadmill. If the treadmill runs slowly, the cat starts walking spontaneously. When the treadmill is accelerated, the cat transitions to running. However, the cat is decerebrated, which means that the control of this behaviour is possible through local CPGs and sensory feedback only. The brain is not involved here.

Finally, CPGs can be distributed throughout the spinal cord. For instance in [lampreys](https://academic.oup.com/icb/article/51/6/869/615711) we observe oscillations in each isolated segment of the spinal cord.

## Biological neuronal structure
The simplest neuronal structure one could think of for a CPG is made of two neurons that are excited by an input and mutually inhibit each other. More generally speaking, loops in the neural wiring are good candidates for CPGs. However, neural graphs tend to display high levels of recurrence in their wiring, which means that oscillations could also emerge in a more distributed fashion.
In the particular case of leeches some neuronal circuits have been identified as CPGs explicitely. One example of such a circuit from [Stent et al. (1978)](https://www.science.org/doi/10.1126/science.663615) is shown below.

<img width="389" alt="image" src="https://user-images.githubusercontent.com/90772138/229785763-e71bd441-7341-4e95-bcdb-6e47438e242f.png">


## Use in numerical models
The concept of CPGs is used in a more abstract manner to refer to the generation of oscillations by the nervous system, independently of the precise mechanisms. One good example of such an abstraction appears in the paper from [Ijspeert et al. (2007)](https://moodle.epfl.ch/pluginfile.php/2323895/course/section/240509/Ijspeert2007.pdf). In this paper the spinal cord of a salamander is modeled by multiple interacting CPGs controlled by the descending input from the brain. Such a simple models allows already to elicit interesting locomotion gaits, including swimming and walking. 
CPGs can be used at different levels of abstraction ; both to simulate entire portions of the body, or to control the contraction of flexors and extensors.

<img width="389" alt="image" src="https://user-images.githubusercontent.com/90772138/229780586-ebf987cc-b26e-4a8d-aabf-6875f052a52a.png">


## In _Drosophila Melanogaster_
There is currently no known specific set of neurons that could be defined as a CPG, although it is an active field of research. 
One numerical use of CPGs in _Drosophila_ is in the directly relevant paper from [Lobato-Rios et al. (2022)](https://onlinelibrary.wiley.com/doi/full/10.1046/j.1460-9568.2000.00301.x) presenting _NeuroMechFly_. In this model that you use for the course the neural controller is initially defined as a set of CPGs, one for each joint of each leg.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/90772138/229788353-8c00bae9-d7b7-4ccd-912b-6315d98ea13a.png">


