# Contracts — EDITORS.PortBuddy

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Bus input: the Interface Map

`APKSoftapp.interfaces()` subscribes the retained Interfaces table under `Gui/Interfaces/Map/…`; the app publishes nothing on the bus ([`vendor/apk-softapp/apk-softapp.js:974`](../../vendor/apk-softapp/apk-softapp.js#L974)).

## Block format

`{type: "port_terminal", id, portId, label, connector, direction, signalFormat, level, impedance, phantomPower, poeClass, opticalWavelength, pinout: [{pin, function, color}]}` ([`js/portModel.js:50`](../../js/portModel.js#L50)). The standalone file names are `port_<portId>.json` and `.ifc` ([`js/portHost.js:13`](../../js/portHost.js#L13)).

## IFC twin

One `IfcDistributionPort` on an `IfcDistributionElementType`, with `Pset_DistributionPortTypeCable`, `APK_Terminal` and `APK_PortTerminal` ([`js/portIfc.js:47`](../../js/portIfc.js#L47), [`js/portIfc.js:111`](../../js/portIfc.js#L111)). The reader takes the first port of any other IFC model.

## Exports

| Function | Use | Kept by |
|---|---|---|
| `levelOf(text)` | `+4 dBu` to value and unit | [`js/portIfc.js:31`](../../js/portIfc.js#L31) |
| `ohmsOf(text)` | impedance text to ohm | [`js/portIfc.js:39`](../../js/portIfc.js#L39) |
| `portFromInterface(row)` | Interface Map row to a port | [`js/portHost.js:39`](../../js/portHost.js#L39) |
| `savePort`, `openPort` | Save Model and Open Model | [`js/portHost.js:66`](../../js/portHost.js#L66) |


## Config

`config/connectors.json` lists `{value, label}`. Each value is a canonical id of the closed connector vocabulary ([`config/connectors.json:3`](../../config/connectors.json#L3)). `scripts/vendor-connectors.mjs` copies that vocabulary into `vendor/`.

## CAD block bridge: `cad.like.audio/host@1`

The app sends and receives window messages with the CAD that frames it. The block type is `port_terminal`.

| Direction | `type` | Fields | Kept by |
|---|---|---|---|
| to CAD | `editorReady` | `editor`, `blockType` | [`vendor/apk-softapp/apk-softapp.js:277`](../../vendor/apk-softapp/apk-softapp.js#L277) |
| to CAD | `blockChanged` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:281`](../../vendor/apk-softapp/apk-softapp.js#L281) |
| to CAD | `blockSave` | `editor`, `blockType`, `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:289`](../../vendor/apk-softapp/apk-softapp.js#L289) |
| to CAD | `editorClose` | `editor` | [`vendor/apk-softapp/apk-softapp.js:294`](../../vendor/apk-softapp/apk-softapp.js#L294) |
| from CAD | `load` | `block`, `meta` | [`vendor/apk-softapp/apk-softapp.js:257`](../../vendor/apk-softapp/apk-softapp.js#L257) |
| from CAD | `request` | none | [`vendor/apk-softapp/apk-softapp.js:262`](../../vendor/apk-softapp/apk-softapp.js#L262) |

The app takes a message only from `window.parent` at its own origin, with the same protocol string ([`vendor/apk-softapp/apk-softapp.js:254`](../../vendor/apk-softapp/apk-softapp.js#L254)). It never posts to `*`.

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/portApp.js:58`](../../js/portApp.js#L58)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| IEEE 802.3 PoE classes | PoE class field |
| dBu, dBV, dBm | level units written to IFC |
