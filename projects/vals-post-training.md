# LoRA post-training for a C++ coding agent

At the Vals AI Hackathon in San Francisco, our team adapted Qwen3.5-9B to solve
competitive programming problems with code-execution tools.

## Approach

We collected successful tool-use trajectories from the base model and selected
78 for the first supervised fine-tune. Each trajectory included the problem,
assistant code attempts, tool feedback, and completion behavior. The model
learned from assistant tokens while the problem and tool messages supplied
context.

We trained rank-32 LoRA adapters using Tinker. The historical recipe records
two epochs and a learning rate of 4.7e-4. LoRA updates a smaller set of adapter
parameters while keeping the base weights frozen.

The team also built a local C++20 judge using Modal, trajectory filtering and
export scripts, local evaluation, and adapters for the official agent interface.

## Recorded results

| Evaluation | Base Qwen3.5-9B | First LoRA fine-tune |
| --- | ---: | ---: |
| Event leaderboard score | 19.15 | 29.11 |
| Early local validation problems solved | 4/40 | 9/40 |

The event submissions used thinking disabled and an 8,192-token output limit.
The local comparison used its own problem set. Scores and solve counts have
different denominators. These are historical team results.

## What we learned

Later reinforcement-learning checkpoints improved on local evaluation while
scoring lower on the event leaderboard. We investigated tool formats, malformed
calls, stopping behavior, and sampling settings. The recorded notes leave the
underlying mismatch unresolved.

The best recorded submission came from supervised fine-tuning on the base
model's own successful trajectories. Teacher-data experiments were a separate
line of work.

## Code and project access

The full team experiment repository is private. This public case study
summarizes the approach and recorded aggregate results.

The [organizers' public evaluation harness](https://github.com/vals-ai/hackathon-post-training-agent)
shows the task, tools, and submission interface used by the event.
The [event page](https://www.vals.ai/hackathon) describes the post-training track.

For project discussion, contact [Harshvardhan Garude](https://www.linkedin.com/in/harshvardhan-garude).
