# Hi, I'm Elly 🪽

**Generative Modeling · Flow Models · World Models**

I'm an undergraduate researcher interested in building and understanding efficient generative models and the latent
world models that plan with them. Lately I have been asking what makes a flow map easy to learn, and how a world model
can plan toward goals that are not images.

<br>

### Research Interests

`Flow Matching` &nbsp; `Flow Maps` &nbsp; `Consistency Models` &nbsp; `JEPA` &nbsp; `Latent World Models` &nbsp; `Planning`

### Research Projects

| Project | Question | Finding |
| --- | --- | --- |
| [cfg-flow-complexity](https://github.com/twoye0/cfg-flow-complexity) | Does classifier-free guidance make the flow map itself simpler? | Yes in a 2D toy (complexity 1.25 → 0.76 at ω = 2), through the alignment of velocity gradient and accumulated deformation, not uniform contraction |
| [jepa-mean-collapse](https://github.com/twoye0/jepa-mean-collapse) | Does a JEPA predictor collapse to the mean? | No; collapse appears in the encoder when SIGReg is off |
| [jepa-state-tracking](https://github.com/twoye0/jepa-state-tracking) | Can a toy JEPA track an unobserved state? | The state is decodable, but an untrained GRU does it too |
| LeWorldModel reproduction *(private)* | Reproduce LeWM planning and explain its failures | Push-T 94%, Cube 72%; the latent cost often ranks the worse plan first |
| Property-based planning *(private, ongoing)* | Can a latent world model plan to a goal without an image? | 92% → 71% with a decoded pose; the gap is mostly in the cost, not the pose signal |

### Other

[marketsense-ai](https://github.com/twoye0/marketsense-ai) · KOSPI market regimes and volatility targeting, a team
project in financial mathematics with a Streamlit simulator.
