## Scientific Background

Animals are capable of highly dexterous and adaptive behaviors unmatched by even the most advanced robots. However, mechanisms underlying such agile body coordination remain largely obscure. Understanding these mechanisms can both improve our fundamental understanding of neurobiology and facilitate advances in robotics and artificial intelligence.

We hope to probe into these principles by reverse-engineering limb coordination circuits in *Drosophila melanogaster*, the fruit fly. *Drosophila* is a widely used animal model in biological research that benefits from being highly genetically tractable, a feature that allows researchers to target and study specific neurons repeatedly. With a smaller nervous system (~100k neurons), the fly nervous system may also be easier to model in its entirety.

In this project, you will be tasked to develop an **artificial controller** to control the **walking** of a virtual fly in a physics simulator ([MuJoCo](https://mujoco.org/)). The simulated fly has an accurate body morphology that was reconstructed from a micro CT scan of a real animal. For more details about this fly model, you can read [Lobato-Rios et al, 2022](https://doi.org/10.1038/s41592-022-01466-7). Controlling the behavior of a simulated fly serves as an intermediate step toward the ultimate goal of building a fly-inspired robot.

<p align="center">
<img width="500" alt="Screen Shot 2023-03-24 at 12 18 05" src="https://user-images.githubusercontent.com/23410765/227507750-2042c5d8-9aca-4f3c-a1e9-8ab12f54b120.png">
</p>

You will use one (or more) of three control strategies to mimic neural computations in the Ventral Nerve Cord (VNC) — the fly’s motor system which is functionally equivalent to the vertebrate spinal cord. The VNC is responsible for limb coordination and other behaviors. You will explore the following three control approaches:

1. **Rule-based control:** A controller can be built on principles like “when the left foreleg lifts (swing phase), the right foreleg stays in on the ground (stance phase).” This approach is fundamentally limb sensory feedback-driven and decentralized (relying on indirect communication between different body parts via the environment, rather than through top-down coordination).
2. **Coupled oscillators:** The intuition here is that an oscillator can control a single muscle, degree-of-freedom (DoF), or joint. Different oscillators can be coupled together to coordinate a leg or multiple legs. Drive signals or properties of the oscillators can be modulated to achieve behavioral diversity. These more abstract oscillators are meant to mimic the function of biological Central Pattern Generators (CPGs) in the nervous system.
3. **Artificial Neural Networks (ANNs):** One can surrogate the neural computations performed by the VNC using a black-box artificial neural network trained using Reinforcement Learning and gradient-based optimization methods. This kind of black-box model should not be treated as an alternative to rule-based control and centralized pattern generation, but rather may represent an indirect implementation of either or both of these.

All three approaches above are biologically (un)realistic to some extent. CPGs and sensory feedback are both, generally speaking, essential to generating behavior, although the exact mechanism is unknown in *Drosophila* and our implementation here is a highly simplified one. Critically, how distributed sensory feedback modulates centralized control is not well understood. Connectionist artificial neural networks are closer to biology than alternative artificial systems such as symbolic AI, but artificial neurons remain very different from real neurons. In building a biologically inspired controller, you will decide which biological features to skip and which features to keep.

Recall that this course is titled “Controlling Behavior in Animals and Robots.” We hope that this miniproject will provide you with a hands-on experience in applying biologically-inspired control principles to artificial systems.

## Miniproject Logistics

**Task:** We will provide you with three environments ('flat', 'gapped', and 'blocks', see [documentation](https://nely-epfl.github.io/flygym/terrain/index.html)) in the physics simulator. You can test your controller by having the fly walk in these environments.

**Groups:** You will work in groups of 3. You can suggest teammates that you want to work with, but we will ultimately assign groups to ensure a balanced background within each group.

**Class organization:** The second half of the course (after the Midterm Exam) is entirely dedicated to this miniproject. Each class (except the last one) will start with a TA presentation on one of the three control strategies introduced above. You will then work in groups to carry out the project.

**Evaluation:** Each group will hand in the code, a written report, and give a presentation on their project. The code, the report, and the presentation will be evaluated holistically and together will account for 40% of your final grade.

**Deadlines:**
- The written report is due on **23.05.2023 at 23:59**.
- The code is due on **29.05.2023 at 23:59**.
- The presentation will take place on **30.05.2023 in the class**.
- The presentation slides must be uploaded by **30.05.2023 at 23:59**.

**Contest:** We will put your controller to the test on the day of the presentation! Beyond the three environments provided to you, we will add another environment with rugged terrain. The fly to walk the longest forward distance in all 4 environments (subject to common-sense constraints) will win. This contest will not affect your grade.