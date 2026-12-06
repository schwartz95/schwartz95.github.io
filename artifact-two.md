---
layout: page
title: "Artifact Two — Pirate Intelligent Agent"
permalink: /artifact-two/
---

**Algorithms and Data Structures**

[Download the revised notebook, source code, and experiment data]({{ "/CS499_Artifact_Two_Pirate_Intelligent_Agent_Revised.zip" | relative_url }})

## Artifact and selection

I selected the Pirate Intelligent Agent from CS-370, Current and Emerging Trends in Computer Science. The project uses deep Q-learning to train a pirate to navigate an 8 × 8 maze and reach the treasure. An experience records the previous state, the selected move, the reward, the next state, and whether the game ended. The original agent drew training experiences uniformly. I chose this artifact because I could change how the agent stores and samples experiences, then measure how that design affects learning and training time.

## Design and implementation

I replaced the list that discarded its first element with a fixed-capacity circular buffer. Once the buffer fills, the write index wraps around and overwrites the oldest experience. In uniform mode, storing a new experience takes constant time. In prioritized mode, a sum tree stores a sampling weight for each occupied slot. Its internal nodes hold subtree totals. To sample an experience, the algorithm draws a value from the total priority and follows the corresponding branch to a leaf. Sampling one experience or updating one priority takes O(log N) time for a capacity of N, and the tree uses O(N) space.

After the model trains on a batch, the prioritized mode updates each sampled experience using the magnitude of its temporal-difference error plus a small positive constant. Taking the absolute error makes larger prediction discrepancies more likely to be replayed. Normalized importance-sampling weights reduce the bias that this unequal sampling introduces. I also corrected the terminal flag in both modes. A win or loss uses the immediate reward as the target, while an ongoing game uses the immediate reward plus the discounted value estimated for the next state.

The replay data structures are in `GameExperience.py`. The notebook defines the training and evaluation procedures and plots the recorded win rates.

## Submitted results

The original comparison used capacity 512 and 6,000 training steps per model. Each evaluation used the same 50 starting cells. Prioritized replay won 34 of 250 trials (13.6%), compared with 15 of 250 (6.0%) for uniform replay. Mean training time increased from 19.80 to 28.93 seconds, roughly 46%.

| Seed | Uniform wins / 50 | Prioritized wins / 50 | Uniform train (s) | Prioritized train (s) |
| ---: | ---: | ---: | ---: | ---: |
| 11 | 2 | 10 | 19.80 | 29.35 |
| 22 | 1 | 5 | 19.83 | 28.72 |
| 33 | 5 | 6 | 19.98 | 28.42 |
| 44 | 1 | 4 | 19.70 | 28.41 |
| 55 | 6 | 9 | 19.70 | 29.77 |

## Follow-up experiment

I repeated the submitted setting with separate timers and added three settings. At capacity 512, I tried 3,000 and 9,000 steps. At 6,000 steps, I quadrupled capacity to 2,048. Within each setting, both replay methods used the same five initialization seeds, batch size of 32, target-network synchronization interval of 50 steps, and 50 greedy evaluation starts. The four settings produced 40 trained models and 2,000 evaluated trials. Trials within a seed share a trained model, so the totals describe performance on this maze.

The five counts in each seed column follow the order 11, 22, 33, 44, and 55. Each seed has 50 starts.

| Capacity / steps | Uniform wins by seed | Prioritized wins by seed | Uniform total | Prioritized total | Difference |
| --- | --- | --- | ---: | ---: | ---: |
| 512 / 3,000 | 3, 1, 3, 5, 0 | 6, 3, 6, 7, 5 | 12/250 (4.8%) | 27/250 (10.8%) | +6.0 pp |
| 512 / 6,000 | 2, 1, 5, 1, 6 | 10, 5, 6, 4, 9 | 15/250 (6.0%) | 34/250 (13.6%) | +7.6 pp |
| 512 / 9,000 | 3, 2, 5, 8, 5 | 12, 6, 2, 7, 12 | 23/250 (9.2%) | 39/250 (15.6%) | +6.4 pp |
| 2,048 / 6,000 | 2, 2, 6, 1, 0 | 7, 9, 7, 6, 6 | 11/250 (4.4%) | 35/250 (14.0%) | +9.6 pp |

Prioritized replay had a higher total win rate in all four settings. At capacity 512, both methods recorded more wins as the training budget increased. At 6,000 steps, increasing the buffer to 2,048 entries corresponded to one additional prioritized win and four fewer uniform wins, so the wider gap mainly reflects uniform replay’s lower win count. Uniform replay won more starts in two of the 20 seed pairs.

### Path lengths from shared successful starts

I joined results by capacity, step budget, seed, and starting coordinates. Each row compares moves from the starts where both policies reached the treasure. The counts represent seed-and-cell pairs. Starting rows and columns are zero-indexed in the CSV.

| Capacity / steps | Shared wins | Uniform mean moves | Prioritized mean moves | Prioritized shorter / tied / longer |
| --- | ---: | ---: | ---: | ---: |
| 512 / 3,000 | 12 | 1.50 | 1.50 | 0 / 12 / 0 |
| 512 / 6,000 | 14 | 1.79 | 1.79 | 0 / 14 / 0 |
| 512 / 9,000 | 19 | 1.95 | 1.95 | 0 / 19 / 0 |
| 2,048 / 6,000 | 11 | 1.73 | 1.73 | 0 / 11 / 0 |

Both policies took the same number of moves on all 56 shared successes. In this experiment, differences in success showed up in which starts the agents could solve.

### Training and replay timing

Times below are mean seconds per training run across five seeds at capacity 512 and 6,000 steps. Sampling includes drawing the batch and obtaining sampling probabilities. In prioritized mode this includes sum-tree traversal. Target construction includes gathering transitions and computing the Q targets. The prioritized TD-error pass and the subsequent priority refresh have separate timers. The CSV has the same timing breakdown for every run and configuration.

| Operation | Uniform (s) | Prioritized (s) |
| --- | ---: | ---: |
| Sample batch | 0.117 | 0.262 |
| Build Q targets and assemble batch | 16.020 | 15.610 |
| Recalculate TD errors after training update | — | 7.897 |
| Refresh sampled priorities | — | 0.681 |
| Assign initial tree priority | — | 0.016 |
| Write circular buffer | 0.006 | 0.006 |
| Calculate importance weights | 0.041 | 0.038 |
| **Sum of timed replay operations** | 16.185 | 24.511 |
| **Full training run** | 20.549 | 28.797 |

At the repeated setting, the extra forward pass to recompute TD errors took 7.90 seconds per prioritized run. Sampling, new-leaf insertion, and sampled-priority refresh together took 0.96 seconds. Full training time also includes optimization, target synchronization, environment actions, and setup. Wall-clock times reflect serial runs on an Apple Silicon Mac with Python 3.11 and TensorFlow 2.20.

## Reproduce the evaluation

Install `requirements.txt` in a Python 3.11 environment and launch Jupyter from the `pirate-intelligent-agent` directory. Open `TreasureHuntGame_starterCode.ipynb` and run all cells to view the demo and chart using the saved CSVs. Set `RUN_COMPARISON = True` to retrain the 40 models and regenerate the CSVs. The notebook writes `replay_runs.csv` for per-seed results and timings, `replay_trials.csv` for every evaluation start, and `paired_paths.csv` for the shared successful starts.

## Course outcomes

- **Outcome 2.** The comparison chart and narrative explain the measured trade-off to readers who can review it without first reading the implementation.
- **Outcome 3.** The circular buffer and sum tree demonstrate my ability to choose data structures, analyze their costs, and test the design under matched conditions.
- **Outcome 4.** Integrating weighted replay into the existing TensorFlow training loop demonstrates my ability to apply a computing technique to a working learning system and evaluate its behavior.

## Reference

Schaul, T., Quan, J., Antonoglou, I., & Silver, D. (2016). *Prioritized experience replay.* https://doi.org/10.48550/arXiv.1511.05952
