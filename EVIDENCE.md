# What was found: Simulated people

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
Good evidence of the general pain. Investors put over $12 million into Safeworld, and Gritt Robotics is named as a partner, though not described as a paying customer (https://aiinsiders.net/article/safeworld-raises-dollar12-million-to-test-robots-on). The OECD incident monitor lists injuries linked to delivery robots in Los Angeles, in an AI-generated summary (https://oecd.ai/en/incidents/2026-05-25-47f9). NPR reports a Chicago petition to ban them (https://www.npr.org/2026/02/09/nx-s1-5703601/sidewalk-delivery-robots-are-colonizing-city-sidewalks-and-raising-concerns). No evidence was found that buyers want it done with a world model.

## Who might pay
Makers of delivery, warehouse, hospital and humanoid robots, their safety teams, and possibly insurers.

## What the second check changed
The status holds and the case for SafeWorld is stronger. A December 2026 release says it combines plain-language scenarios with reactive human movement models, is launching a public benchmark with NVIDIA, and is developing ways to calibrate robot behaviour against real operation. The claim that only papers exist for world models, mainly for driving, is wrong: NEC, Helm.ai and the indoor paper NavThinker were missed. Promise drops from 3 to 2 because a funded company with NVIDIA's support serves the main buyers without needing a world model, and the prediction half is being worked on too.

## Closest matches
- [SafeWorld and NVIDIA collaboration](https://www.roboticstomorrow.com/news/2026/12/01/safeworld-and-nvidia-collaborate-to-advance-robot-safety-with-benchmark-leaderboard-and-openshell-integration-/27456/) (company, near): Company release: SafeWorld runs large numbers of simulated tests of robots around people using reactive human movement models in NVIDIA Isaac Sim, and is introducing a public safety benchmark.
- [NEC affective robot control](https://www.nec.com/en/global/rd/technologies/202513/index.html) (in house, near): NEC describes its own human-centred world model that predicts how people move, taking the robot and surroundings into account, so an autonomous forklift can slow down or change path before it worries someone; it is presented as technology in development.
- [NavThinker](https://arxiv.org/abs/2603.15359) (paper, same): An indoor world model that predicts, in an internal feature space and not pixels, how the scene and nearby people will move for each robot action; it was tested among simulated pedestrians and then run on a real Unitree Go2 robot.
- [Helm.ai WorldGen-1](https://helm.ai/products/worldgen-1) (company, near): A generative driving simulator offered to carmakers that predicts the behaviour of pedestrians and vehicles in several possible futures; the page does not say people react to the tested car or were checked against real behaviour.
- [PeRoI and NeuRoSFM](https://arxiv.org/abs/2503.16481) (paper, near): Records how real pedestrians at two outdoor sites behave with no robot, a still robot and a moving robot, and builds a model of those reactions that predicts movement better.
- [Safeworld](https://aiinsiders.net/article/safeworld-raises-dollar12-million-to-test-robots-on) (company, near): Builds a digital copy of a work site in a physics engine such as Genesis or MuJoCo, loads the customer's real robot software and sends thousands of simulated people past it, including people who trip or carry boxes; it raised over $12 million. Its own site, safeworld.ai, was also opened and confirms the safety-testing product for robots around people.
- [Inverted AI](https://www.inverted.ai/) (company, near): Sells simulated road users learned from real data that react and vary like humans, for self-driving and, by its own list, autonomous robots; its documentation says the service covers vehicles and pedestrians.
- [ReactDrive](https://arxiv.org/abs/2611.27024) (paper, near): A driving world model that works out how surrounding road users will respond to the car's chosen action and generates video of it, without being told their future paths.
- [GROVE](https://arxiv.org/abs/2606.25504) (paper, near): Turns a text prompt into simulated pedestrians who interact with a robot, inside ordinary robot simulators such as Isaac Sim and Gazebo; it is not a learned world model.
- [EleNav](https://arxiv.org/abs/2612.07016) (paper, near): Trains a robot to share lifts politely in worlds written as code with simulated pedestrians, then succeeds in 56 of 60 trials among people in a real lift lobby.
- [PEDRA](https://arxiv.org/abs/2510.20182) (paper, loose): Tests whether general video models generate realistic groups of pedestrians, and finds plausible group behaviour but also people who merge or vanish.

## Turned out not to match
- The statement that only papers exist for world models, mainly for driving, is wrong: NEC and Helm.ai are companies, and NavThinker is indoors.
- PEDRA only tests whether general video models draw believable crowds; it does not provide simulated people for testing robots.
- GROVE is not a learned world model, as the first answer already said.

## World model companies whose pages mention it
- [Waabi](https://waabi.ai/insights/mixed-reality-testing-pushes-the-boundaries-of-av-safety) (does it in house): Its tests add simulated aggressive drivers, distracted pedestrians and crowds that react to a real truck on a track; separate Waabi research compares its simulated traffic with a public benchmark built on real driving data.
- [Waymo](https://waymo.com/blog/2025/12/demonstrably-safe-ai-for-autonomous-driving/) (does it in house): It says part of its foundation model predicts how other road users will behave, and that other road users can be controlled in its simulations; no check of simulated people against real behaviour is described on this page.
- [whereable.ai](https://www.prnewswire.com/news-releases/whereableai-raises-us2-26-million-in-pre-series-a-funding-to-advance-world-model-based-autonomous-driving-302949106.html) (announced only): Only the 'predicting nearby people' half fits: it is developing a world model meant to learn how vehicles and workers interact at a site and predict changes around the vehicle to guide driving; it does not offer simulated people for testing.

## LLM companies it came from
Primitive Labs, humans&, Auxos, Keyframe Labs, Speko, Talp, Reload (site now redirects to Firedrill), Electric Twin
