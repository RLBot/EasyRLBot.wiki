This code will drive the car forward. More details about the Controller object [here](https://github.com/SWZ-github/EasyRLBot/wiki/Game-data-objects#controller)

```js
const { Client, Manager, Controller } = require("EasyRLBot");

class ExampleBot extends Client {
  constructor(...args) {
    super(...args); // Do not change this except if you know what you are doing.
  }
  getOutput(gameTickPacket, fieldInfo, ballPrediction) {
    let controller = new Controller(); // Create a new controller

    // Drive forward
    controller.throttle = 1;

    // Send controller to RLBot
    this.controller.sendInput(controller);
  }
}

let manager = new Manager(
  ExampleBot,
  3215 // This is the default port used by EasyRLBotExample
);
```
