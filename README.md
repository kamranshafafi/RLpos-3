# RLpos-3 — training an agent to place assets by letting it try

A framework for developing and validating reinforcement-learning agents against a live network
simulation. A deep Q-network learns where to position an aerial asset to maximise delivered
throughput, by interacting with the simulator rather than by optimising a model of it.

## The problem

Model-based placement methods assume you can write down how coverage behaves. In real environments
with buildings, reflections and moving users, that model is either wrong or too expensive to solve
in time. Reinforcement learning can learn the behaviour directly — but only if the agent trains
against something realistic enough that the policy survives outside the training loop.

The gap this closes is the plumbing: connecting a network simulator that runs in C++ to an agent
written in Python, in a loop fast and stable enough to train for thousands of episodes, with enough
logging to tell whether the policy actually learned anything.

## Approach

Three components, connected through a standard interface:

- **Network simulation** (ns-3.38, C++) — users, assets, buildings, propagation, and TCP or UDP
  traffic. It reports observations and measured throughput.
- **Gym interface** — bridges the simulator to Python, translating agent actions into asset
  movements and simulator state into observations.
- **DQN agent** (TensorFlow Agents) — a Q-network with configurable fully-connected layers, trained
  with Adam on an element-wise squared TD-error loss. Exploration is epsilon-greedy with polynomial
  decay; transitions are stored in a uniform experience replay buffer. Movement in three dimensions
  is constrained by the scenario configuration.

Every observation, action, reward and throughput reading is logged, so a run can be inspected after
the fact rather than judged from a final score.

## Results

Policies are evaluated against the same simulator used for training, with CDF and CCDF plots of
throughput across episodes. Two modes are supported: training a new policy from scratch, and
evaluating a saved policy without further learning, which is what makes before-and-after comparison
possible.

The framework also serves as a baseline harness — the DQN agent here was reused as a learned
comparison point in [TAPRA](https://github.com/kamranshafafi/TAPRA), where it is measured against
optimisation-based methods on the same objective.

## Repository structure

| Folder / file | What it is |
|---|---|
| `start_script.py` | Entry point — builds the run directory, launches training or evaluation |
| `config/input.json` | Scenario geometry, traffic, movement limits and agent hyperparameters |
| `rl/agent.py` | DQN agent, replay buffer, training and evaluation loops |
| `rl/gym.cc`, `rl/gym.h` | Gym environment on the simulator side — observations, actions, reward |
| `rl/utilgym.cc`, `rl/utilgym.h` | Helpers shared between the environment and the simulation |
| `sim.cc` | The ns-3 simulation program: nodes, mobility, propagation, traffic |
| `lib/simconf.*` | Reads `input.json` and configures the scenario |
| `lib/traffic.*` | Traffic generators (TCP and UDP flows) |
| `lib/simlogs.*` | Per-step logging of observations, actions, rewards and throughput |
| `lib/myutils.*`, `lib/json.hpp` | Geometry helpers and JSON parsing |
| `lib/setuplogfile.sh` | Prepares the log directory for a run |
| `script.sh`, `logPath.py` | Build and run helpers, log path resolution |
| `CDF.py`, `CCDF.py` | Throughput distribution plots from the logged runs |
| `spheres.py` | 3D plot of the movement region and visited positions |
| `install/` | Dependency list and setup script |
| `docs/installation.md` | Step-by-step environment setup |

## Running it

Requires Ubuntu 22.04, Python 3.8.5, TensorFlow 2.10.1 and ns-3.38. Around 8 GB of RAM and 5 GB of
disk.

```bash
git clone https://github.com/kamranshafafi/RLpos-3.git
cd RLpos-3
conda create -n rlpos3 python=3.8.5 && conda activate rlpos3
pip install -r install/requirements.txt
bash install/install_script.sh -i
```

Then:

```bash
python start_script.py                                   # default configuration
python start_script.py --simType train --dir my_run      # train a new policy
python start_script.py --simType eval  --dir my_run      # evaluate a saved policy
```

Scenario geometry, traffic model, movement constraints and agent hyperparameters are all set in
`config/input.json`. See [docs/installation.md](docs/installation.md) for a step-by-step setup.

## Stack

Python, TensorFlow, TF-Agents, OpenAI Gym, ns-3.38, C++.

## Reference

The framework is published, peer-reviewed, at *IEEE PIMRC 2025*
([DOI](https://doi.org/10.1109/PIMRC62392.2025.11275099)).

## License

MIT — see [LICENSE](LICENSE).
