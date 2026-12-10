# Lupine Bay

A kid-friendly open-world driving game set in a small Maine harbor town. It runs in the browser.

Play it: https://muellercodes.github.io/lupine-bay/

The newer version, built in Unity on the real map of Belfast, Maine, with touch controls for phones: https://muellercodes.github.io/lupine-bay/unity/

Every parked car in town is yours to borrow. There are 15 to try, including a monster truck, a school bus, a fire truck, a police cruiser, an ice cream truck and a go-kart. Nobody can get hurt: traffic stops for people and pedestrians jump out of the way.

## Things to do

- Deliver whoopie pies, lobster rolls and packages. Blue rings on the map are jobs. Fast and careful driving pays more.
- Find the 24 gold stars hidden around town.
- Jump the ramps in the Stunt Yard.
- Launch something off the ramp at the end of the pier.

## Controls

| Key | What it does |
| --- | --- |
| W A S D or arrows | Drive and walk |
| E | Get in or out of a car |
| Space | Handbrake, or jump on foot |
| Shift | Run |
| H | Horn, siren, or ice cream jingle |
| R | Put the car back on the road |
| C | Change the camera |
| M | Sound on or off |
| Drag | Look around |

On a phone or tablet, touch controls show up by themselves.

## How it is built

The whole game is one file, `index.html`. It uses three.js 0.160.1 loaded from a CDN, and nothing else. There is no build step. To run it locally, serve the folder with any static server and open the page.

Stars and money save in the browser on each device.
