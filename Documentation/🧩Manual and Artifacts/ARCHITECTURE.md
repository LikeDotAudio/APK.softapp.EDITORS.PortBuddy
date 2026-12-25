# Architecture — EDITORS.PortBuddy

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/portApp.js` | screen and Interface Map table |
| `js/portModel.js` | the port and its block |
| `js/portHost.js` | CAD bridge, interface pick, save and open |
| `js/portIfc.js` | block to IFC and back |
| `js/ifcSpine.js`, `js/ifcConnector.js` | IFC writer and connector words |

## Flow

A CAD `load` or an opened file fills the model. Each edit posts `blockChanged`. Save writes the block, or the `.json` and `.ifc` pair.

## Tests

`npm test` runs node's test runner. The tests are in `tests/`: model, host bridge and IFC round trip.
