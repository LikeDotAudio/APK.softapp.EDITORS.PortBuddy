# Port Buddy — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to describe one physical port. You set the connector, direction, signal format, level, impedance, PoE class, optical wavelength, phantom power and pin map.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Port & Terminal Buddy**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

Inside the CAD, **Save** puts the block in the drawing. Standalone, **Save** writes files to your computer.

## The screen

![Port Buddy](../%F0%9F%93%B8Shots/port.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The sample port is a microphone input.*

| Area | Contents |
|---|---|
| Top bar | Open Model, Save & Return, close |
| Left card | Electrical and port specifications |
| Right card | Port drawing, pin table and the Interface Map table |

## Operate the app

### Describe a port

1. Type the port identifier and label.
2. Select the connector and direction.
3. Type the format, level and impedance.
4. Set the PoE class, wavelength and phantom power.

### Edit the pins

1. Select **+ Add Terminal Pin**.
2. Type the pin, function and conductor color.
3. To delete a pin, select the cross on its row.

### Use a real interface

1. Find the interface in the lower table.
2. Select **Use** on its row.

### Save and open

1. Select **Save & Return**.
2. Select **Open Model** to read a `.ifc` or `.json` file.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The Interface Map table is empty | No broker, or no retained map yet | Open the app through the portal. |
| A card says the file cannot be read | The file is not JSON, or is not a model of this app | Select a file that this app saved. |
| A connector is not in the list | `config/connectors.json` does not name it | Add an entry with a canonical connector id. |

## Limits

- One block describes one port.
- The app does not measure a level or an impedance. You type them.
- The IFC file reads a level or impedance only when the text has a unit that it knows.
