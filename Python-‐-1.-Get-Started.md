## Get Started

> An online [**Google Colab Playground**](https://colab.research.google.com/drive/19RasWzFIZkbHeWDLGk9s2Tq8_Ws2G4O_?usp=sharing) is now available to help introduce you to making AI applications using **Universal Intelligence**! ⚡

Get familiar with the composable building blocks, using the default **community components**.

```sh
# Choose relevant install for your device
pip install "universal-intelligence[community,mps]" # Apple
pip install "universal-intelligence[community,cuda]" # NVIDIA

# Log into Hugging Face CLI so you can download models
huggingface-cli login
```

#### 🧠 Simple model

```python
from universal_intelligence import Model # (or in the cloud) RemoteModel [free], PaidRemoteModel [paid, higher perf]

model = Model() # (or in the cloud) RemoteModel(credentials='openrouter-api-key')
result, logs = model.process("Hello, how are you?")
```

> Models may run locally or in the cloud.
> 
> See *Documentation>Community Components>Remote Models* for details.

Preview:

- *Local Model*

![uin-model-demo](https://fasplnlepuuumfjocrsu.supabase.co/storage/v1/object/public/web-assets//model-demo.png)

- *Remote Model (cloud-based)*

![ui-remote-model-demo](https://fasplnlepuuumfjocrsu.supabase.co/storage/v1/object/public/web-assets//remotemodel-demo.png)

#### 🔧 Simple tool

```python
from universal_intelligence import Tool

tool = Tool()
result, logs = tool.print_text("This needs to be printed")
```

Preview:

![uin-tool-demo](https://fasplnlepuuumfjocrsu.supabase.co/storage/v1/object/public/web-assets//tool-demo.png)

#### 🤖 Simple agent (🧠 + 🔧)

```python
from universal_intelligence import Model, Tool, Agent, OtherAgent

agent = Agent(
  # model=Model(),                  # customize or share 🧠 across [🤖,🤖,🤖,..]
  # expand_tools=[Tool()],          # expand 🔧 set
  # expand_team=[OtherAgent()]      # expand 🤖 team
)
result, logs = agent.process("Please print 'Hello World' to the console", extra_tools=[Tool()])
```

Preview:

![uin-agent-demo](https://fasplnlepuuumfjocrsu.supabase.co/storage/v1/object/public/web-assets//simple-agent-demo.png)

### Playground

#### Online

An online [**Google Colab Playground**](https://colab.research.google.com/drive/19RasWzFIZkbHeWDLGk9s2Tq8_Ws2G4O_?usp=sharing) is now available!

#### Local

A ready-made playground is also available locally to help familiarize yourself with the protocols and components.

```sh
python -m playground.example 
```
