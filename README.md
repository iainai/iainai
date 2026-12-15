## Building AI Agents for Engineering

I develop tools that help engineers build models in Modelica and Simulink, run simulations and check whether a design meets its requirements.

### Modex

I created [Modex](https://modexai.io/), a Modelica IDE with a built-in AI agent and local simulation via OpenModelica. Here, the agent builds a closed-loop model of a DC motor drive from a text prompt.

[![Modex in VS Code with the Modelica library on the left, a fully wired DC motor drive in the centre and the agent’s instructions and response on the right](https://modexai.io/assets/build-with-ai.png)](https://modexai.io/#demo-diagram)

[Watch demo](https://modexai.io/#demo-diagram) · [VS Code extension](https://marketplace.visualstudio.com/items?itemName=modexai.modex-vscode) · [MCP tools](https://modexai.io/#mcp)

<details>
<summary>Tuning a controller from a sketch</summary>

In this [Modex demo](https://modexai.io/#demos), I sketch the target speed range for a motor after a load change. The agent tunes the controller and checks that the current stays within the limit.

[![A hand-drawn target for motor speed recovery above the corresponding current trace in Modex](https://modexai.io/assets/workspace-figures-plotting.jpg)](https://modexai.io/#demos)

</details>

### SimuAgent

I built [SimuAgent](https://arxiv.org/abs/2601.05187) to create and edit Simulink models. To measure its performance, I co-developed SimuBench, a benchmark of 5,300 modelling tasks.

We trained Qwen2.5-7B in two stages using reinforcement learning. On the SimuBench test set, SimuAgent’s [success rate](https://arxiv.org/html/2601.05187v1#S3.T2) rose from **25.29% to 51.89%**.
