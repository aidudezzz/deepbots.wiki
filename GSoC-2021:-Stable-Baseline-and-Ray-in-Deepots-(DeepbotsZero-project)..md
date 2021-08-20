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



<a id="org3bfffbf"></a>
## Enhancements / To be done / Optional
* Keep the same actions on the time frame of 10. Since the simulator is quite fast this might help the policy.
* Use TD3 which has a memory buffer. Then compare the results with the PPO.
* Extend the current API (i.e.,```gym.make("CartPole-v1")``` from [OpenAI gym](https://gym.openai.com/)) to allow other users to create new environments easily.
* Work on accumulative learning. Such as train a policy using lots of robots and evaluate it on all of them.
* Work on zero-shot learning. Such as train a policy on one robot and evaluate it on another.



<a id="org617b26f"></a>
## Weekly Update


<a id="org310aa94"></a>
## Many, many thanks to my mentors!

Thank you all for being so willingly giving me your time and guidance throughout our conversation.
