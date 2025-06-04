## Get Started 

> An online [**CodePen Playground**](https://codepen.io/bluera/pen/dPoNNEz) is now available to help introduce you to making AI applications using **Universal Intelligence**! ⚡

Get familiar with the composable building blocks, using the default **community components**.

```sh
# Install the UIN package
npm add universalintelligence

# Log into Hugging Face CLI so you can download models
huggingface-cli login
```

#### 🧠 Simple model

```js
import { Model } from "universalintelligence" // (or in the cloud) RemoteModel [free], PaidRemoteModel [paid, higher perf]

const model = new Model() // (or in the cloud) new RemoteModel({ credentials: 'openrouter-api-key' })
const [result, logs] = await model.process("Hello, how are you?")
```

> Models may run locally or in the cloud.
> 
> See *Documentation>Community Components>Remote Models* for details.

#### 🔧 Simple tool

```js
import { Tool } from "universalintelligence"

const tool = new Tool()
const [result, logs] = await tool.printText({ text: "This needs to be printed" })
```

#### 🤖 Simple agent (🧠 + 🔧)

```js
import { Model, Tool, Agent, OtherAgent } from "universalintelligence"

const agent = new Agent(
  // {
  //    model: new Model(),                 // customize or share 🧠 across [🤖,🤖,🤖,..]
  //    expandTools: [new Tool()],          // expand 🔧 set
  //    expandTeam: [new OtherAgent()]      // expand 🤖 team
  // }
)
const [result, logs] = await agent.process("Please print 'Hello World' to the console", { extraTools: [new Tool()] })
```

### Playground

#### Online

An online [**CodePen Playground**](https://codepen.io/bluera/pen/dPoNNEz) is now available!

#### Local

A ready-made playground is available to help familiarize yourself with the protocols and components.

Start the playground:

```sh
npm install && npm run build && python3 playground/web/server.py  # Ctrl+C to kill
```

Open in Chrome: `http://localhost:8000/playground/web`
