# node-red-contrib-state

**node-red-contrib-state** provides shared logical state for Node-RED. A _shared-state_ config node holds a
named value that any flow can update with _set-shared-state_ and read or react to with _get-shared-state_.
Every state is also available in function nodes via `global.get("state")`, can keep a history of changes and
can optionally be persisted to disk so it survives a restart.

The main documentation is the README, on [GitHub](https://github.com/node-red-contrib-state/node-red-contrib-state#readme)
and [npm](https://www.npmjs.com/package/node-red-contrib-state). Ready-made example flows are available in
the Node-RED editor under **Import → Examples → node-red-contrib-state**.

## Wiki pages

* [[Recipes]] – short, practical patterns: MQTT to shared state, how long a state has lasted, upgrading to 1.7.
* [[Binary State with External Validation]] – a convention for representing binary states with a confidence value.

## Links

* [Issues](https://github.com/node-red-contrib-state/node-red-contrib-state/issues) – bug reports and questions
* [Releases](https://github.com/node-red-contrib-state/node-red-contrib-state/releases) – what changed in each version
