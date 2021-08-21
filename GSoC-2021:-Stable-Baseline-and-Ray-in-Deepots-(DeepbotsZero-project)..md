# Table of Contents

1.  [DeepbotsZero](#orgc00e8be)
    1.  [Project](#org405e004)
    2.  [Completed Work](#org46b6778)
    3.  [Enhancements / To be done / Optional](#org3bfffbf)
2.  [Weekly Update](#org617b26f)
3.  [Many, many thanks to my mentors!](#org310aa94)


<a id="orgc00e8be"></a>

# DeepbotsZero

Mentors: [@ManosMagnus](https://github.com/ManosMagnus), [@tsampazk](https://github.com/tsampazk), [@passalis](https://github.com/passalis)


<a id="org405e004"></a>
## Project

My objectives for this proposal were to implement two humanoid environments for the deepbots framework, using KONDO's [KHR-3HV](https://cyberbotics.com/doc/guide/khr-3hv) (17 degrees of freedom) and [Nao](https://cyberbotics.com/doc/guide/nao) (25 degrees of freedom) as agents. In both environments, I used [Robot-Supervisor](https://github.com/aidudezzz/deepbots#combined-robot-supervisor-scheme) scheme that exists on deeepbots framework, due to the reason for the high-dimensional observation space that exists on both robots. As the goal of each agent would be to maximize the simple objective of walking the largest possible distance.

I planned to use the Proximal Policy Optimization ([PPO](https://stable-baselines.readthedocs.io/en/master/modules/ppo2.html)) [Done] and the Twin Delayed DDPG ([TD3](https://stable-baselines.readthedocs.io/en/master/modules/td3.html)) [Futur-work]. Both are provided by the [stable-baseline](https://github.com/hill-a/stable-baselines/tree/master/stable_baselines/common) and [RLlib](https://docs.ray.io/en/master/rllib-algorithms.html) codebase. The choice of the algorithms is not arbitrary, the two algorithms belong to different families (policy gradient and actor-critic) which exploit different environment properties. Moreover, PPO doesn’t need to spend a lot of time on the hyperparameter tuning and it behaves better than any other on-policy gradient-based algorithm (REINFORCE, TRPO). While the TD3 is a better implementation of DDPG using Clipped Double Q-learning, which reduces the overestimation bias on the maximization of the Q value in the loss function.

Finally, since the purpose is to have a reusable environment I  dedicate a considerable amount of effort to documenting examples of usage and possible parameters that can be taken into account. I addition, I have created a docker image, allowing the user for greater ease of use of configuration enforcing consistency across different platforms. 

<a id="org46b6778"></a>
## Completed Work

- Make the cartpole example to be used with stable-baseline PPO [#43](https://github.com/aidudezzz/deepworlds/pull/43) -Merged. 
- Create a docker image for deepbot framework, which combine Stable-Baseline and Ray framework [#91](https://github.com/aidudezzz/deepbots/pull/91) - Merged.  
- Finalize the khr-3hv environment [#49](https://github.com/aidudezzz/deepworlds/pull/49), which 
   - Works with Ray and Stable-Baseline PPO, 
   - Logging on Wandb website, 
   - Having step-by-step documentation,
- Finalize the Nao environment [](), which
   - Works with Ray and Stable-Baseline PPO, 
   - Logging on Wandb website, 
   - Having step-by-step documentation,

<a id="org3bfffbf"></a>
## Enhancements / To be done / Optional
* Keep the same actions on the time frame of 10. Since the simulator is quite fast this might help the policy.
* Use TD3 which has a memory buffer. Then compare the results with the PPO.
* Extend the current API (i.e.,```gym.make("CartPole-v1")``` from [OpenAI gym](https://gym.openai.com/)) to allow other users to create new environments easily.
* Work on accumulative learning. Such as train a policy using lots of robots and evaluate it on all of them.
* Work on zero-shot learning. Such as train a policy on one robot and evaluate it on another.



<a id="org617b26f"></a>
## Weekly Update

- 19/05/21 - Initial Meeting
   - Replicate [panda](https://github.com/aidudezzz/deepworlds/tree/dev/examples/panda) example.
   - Initialize the [KHR-3HV](https://cyberbotics.com/doc/guide/khr-3hv) environment. 
- 26/05/21 - Catch up meeting
   - Make the cartpole example to be used with stable-baseline PPO [#43](https://github.com/aidudezzz/deepworlds/pull/43) -Merged.
   - Verify cartpole example is compatible with Stable-baselines [#43](https://github.com/aidudezzz/deepworlds/pull/43) -Merged.
   - Create a small script that moves the [KHR-3HV](https://cyberbotics.com/doc/guide/khr-3hv) hands [Done](https://github.com/aidudezzz/deepworlds/blob/95af837c896a859c95835e7b41e8b79acba94aae/examples/khr-3hv/controllers/supervisors_controller/supervisors_controller.py#L182). 
   - Get the list of all the devices names (i.e head, left arm) on [RobotUtil](https://github.com/aidudezzz/deepworlds/blob/dev/examples/khr-3hv/controllers/supervisors_controller/RobotUtils.py). 
   - Have a normalize/denormalize util function on [RobotUtil](https://github.com/aidudezzz/deepworlds/blob/dev/examples/khr-3hv/controllers/supervisors_controller/RobotUtils.py).

- 2/06/21 - Catch up meeting
  - Keep track observations and reward functions [file](https://docs.google.com/document/d/1PwvtkIyqDfvMVsCYMI78Xp7oSdgXGhj60iZ2E-s4PV4/edit?usp=sharing).
  - (Optional) Check webots-gym repo for vectorization and multiple workers.

- 9/06/21 - Catch up meeting
  - Add scale weight on reward for the battery, expirments on [file](https://docs.google.com/document/d/1PwvtkIyqDfvMVsCYMI78Xp7oSdgXGhj60iZ2E-s4PV4/edit?usp=sharing).
  - Add penalty on the reward function on the x-axis, expirments on [file](https://docs.google.com/document/d/1PwvtkIyqDfvMVsCYMI78Xp7oSdgXGhj60iZ2E-s4PV4/edit?usp=sharing).
 
- 16/06/21 - Catch up meeting
  - Run webots on docker [#91](https://github.com/aidudezzz/deepbots/pull/91) - Merged.  
  - Run experiments with different reward functions 
     - [Mujoco reward](https://wandb.ai/nickkok/Deepbots-Mujoco-Reward?workspace=user-nickkok),
     ```python
      reward = min(7, self.robot.getVelocity()[2]) - \
            0.005 * (np.power(self.robot.getVelocity()[2], 2) + np.power(self.robot.getVelocity()[0], 2)) - \
            0.05 *  self.robot.getPosition()[0] - \
            0.02 * np.power(np.linalg.norm(self.robot.getVelocity()),2) + 0.02   
      ``` 
     - [Custom reward 1term](https://wandb.ai/nickkok/Deepbots-Custom-Reward-1term?workspace=user-nickkok). 
     ```python
     r = 1.26 * self.robot.getPosition()[2] 
     ```
     - [Custom reward all terms](https://wandb.ai/nickkok/Deepbots-Custom-Reward-full?workspace=user-nickkok).
     ``` python
        reward = 1.26 * self.robot.getPosition()[2] - \
                0.02 * np.sum(np.power(self.actuators, 2)) - \
                0.05  *  math.pow(self.robot.getPosition()[0],2)
     ``` 
      - [Video reward](https://wandb.ai/nickkok/Deepbots-Video-reward?workspace=user-nickkok), the [video](https://www.youtube.com/watch?t=293&v=Wypc1a-1ZYA&feature=youtu.be) which illustrate this reward.
      ```python
        reward = self.robot.getVelocity()[2] + 0.0625 - \
                  50 * math.pow(self.robot.getPosition()[1],2) - \
                  0.02 * np.sum(np.power(self.actuators, 2)) - \
                  3 *  math.pow(self.robot.getPosition()[0],2)
      ```


  - Use Ray with Wandb for better logging of experiments [#49](https://github.com/aidudezzz/deepworlds/pull/49).

- 07/07/21 - Catch up meeting
  - Check actions output (if there are on the scale of -2.35 to 2.35 on the khr-3hv robot). Note: Both
Ray (tanh or relu) and SB output actions in the range of -2.35 to 2.35.
  - Use [keyboard wrapper](https://github.com/aidudezzz/deepbots/blob/dev/deepbots/supervisor/wrappers/keyboard_printer.py) for verification.
  - Change tanh to ReLU on the Ray.
  - Check the Ray with Cuda. Note: it is possible since the Master thread is using GPU for the SGD and slave thread 1 CPU for the environmental interactions. For more CPUs or GPUs there is an error from the environment.

- 14/07/21 - Catch up meeting 
  - Initialize [Nao](https://cyberbotics.com/doc/guide/nao)
  - Change the MLP to RNN. (Not possible at stable-baseline3 PPO the use of RNN instead of MLP policy)
  - Frame window on states [#49](https://github.com/aidudezzz/deepworlds/pull/49).
  - Add the velocity of the robot as a state. Velocity on axis z only [#49](https://github.com/aidudezzz/deepworlds/pull/49).
  - Add on reward term: current_pos - prev_pos,  [khr-3hv](https://wandb.ai/nickkok/Deepbots-khr3hv-SB-reward-weight,prev_pos,obs-x,y,z,vel-done-0.5-RNN-5,clip_range-0.2,lr-0.0001?workspace=user-nickkok), [Nao](https://wandb.ai/nickkok/Deepbots-Nao-SB-reward-weight,prev_pos-obs-x,y,z,vel-done-0.15-RNN-5,clip_range-0.2,lr-0.0001?workspace=user-nickkok)
 


<a id="org310aa94"></a>
  
## Many, many thanks to my mentors!

Thank you all for being so willingly giving me your time and guidance throughout our conversation.
