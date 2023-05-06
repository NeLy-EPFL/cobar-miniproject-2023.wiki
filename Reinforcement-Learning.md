## Tutorial on Reinforcement Learning with Gym and PyTorch
`flygym` provides you with a standardized interface (Gym environment) that allows you to interface with it through standard machine learning libraries such as PyTorch.

## Package installation and setup
Gym and the `flygym` Gym environment should already be installed if you followed our earlier wiki page": [[Controlling NeuroMechFly in MuJoCo]].

To install PyTorch locally, you can follow the instructions [here](https://pytorch.org/get-started/locally/). To install it on Google Colab, simply run the following add the following code block in the beginning and run it:
```
!pip install torch torchvision
```

This syntax can also be used to install any other library that you may wish to use.

On Google Colab, you can connect to an instance with a GPU. This can significantly accelerate your training process. To do so, go to the "Runtime" menu, select "Change runtime type", select "GPU" in the pop-up window, then click "Save":
<img width="750" alt="image" src="https://user-images.githubusercontent.com/23410765/227914967-55dccdce-e041-480e-9544-00f33d1df1e0.png">

## External resources

- We strongly encourage you to familiarize yourself with the documentation of [Stable Baselines 3](https://stable-baselines3.readthedocs.io/en/master/), especially its [examples](https://stable-baselines3.readthedocs.io/en/master/guide/examples.html).
- For implementing your own Gym environment wrapping the underlying NeuroMechFly simulation, we refer you to the [Gym documentation](https://gymnasium.farama.org/), particularly the [specification on the environment](https://gymnasium.farama.org/api/env/) and the page on [implementing your own environments](https://gymnasium.farama.org/tutorials/gymnasium_basics/environment_creation/).
- For a general introduction to reinforcement learning with Gym and PyTorch, we refer you to this external tutorial titled [Introduction to Reinforcement Learning (RL) in PyTorch](https://medium.com/analytics-vidhya/introduction-to-reinforcement-learning-rl-in-pytorch-c0862989cc0e) by Harsh Panchal.

For a general 

## Tutorials

<a target="_blank" href="https://colab.research.google.com/github/NeLy-EPFL/flygym/blob/main/notebooks/reinforcement_learning.ipynb">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/>
</a>

(partly based on [this tutorial](https://github.com/araffin/rl-tutorial-jnrr19/blob/sb3/1_getting_started.ipynb))