## AI agents for engineering simulation

I build AI agents that edit engineering models, run simulations and check whether a design meets its requirements.

### Modex

I created [Modex](https://modexai.io/), a Modelica IDE where engineers and AI agents work on the same diagrams and plots. You can run simulations locally with OpenModelica and connect your own agent via MCP.

[Install for VS Code](https://marketplace.visualstudio.com/items?itemName=modexai.modex-vscode) · [See how MCP works](https://modexai.io/#mcp)

### SimuAgent

I built [SimuAgent](https://arxiv.org/abs/2601.05187) to create and edit Simulink models. To measure its performance, I co-developed SimuBench, a benchmark of 5,300 modelling tasks.

We trained Qwen2.5-7B in two stages using reinforcement learning. On the SimuBench test set, SimuAgent’s [success rate](https://arxiv.org/html/2601.05187v1#S3.T2) rose from **25.29% to 51.89%**.

### Tuning a motor controller from a sketch

In this [Modex demo](https://modexai.io/#demos), I sketch the target speed range for a motor after a load change. The agent tunes the controller and checks that the current stays within the limit.

[![A hand-drawn target for motor speed recovery above the corresponding current trace in Modex](https://modexai.io/assets/workspace-figures-plotting.jpg)](https://modexai.io/#demos)
