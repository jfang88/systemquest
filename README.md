# Systems thinking quest

An interactive, game-styled tutorial that teaches kids systems thinking through Minecraft-style examples, with a bonus level of Factorio co-op challenges.

**Play it:** https://jfang88.github.io/systemquest/

Six levels, each with a small playable simulation:

1. **See the shape of time**: predict behaviour-over-time graphs
2. **Everything is connected**: a connection circle that finds feedback loops
3. **Loops that snowball, loops that push back**: grow a village
4. **Stocks and flows**: keep the wheat chest in the green
5. **Delays**: a potion-timing challenge
6. **Iceberg and leverage**: solve the case of the empty iron chest

Plus a **bonus level** of six Factorio co-op challenges, and a **"For the grown-up"** section on how to run the sessions.

## How to use it

Do one level per sitting (about 20 minutes): play the simulation on the page, try the in-game challenge together, then talk through the question. Tap **I earned it** to collect each badge.

Badges are saved in the browser's localStorage. That means each device and browser keeps its own progress, and clearing site data resets it.

## Hosting

The whole app is one self-contained `index.html`, with no build step. The only outside thing it loads is Google Fonts. The empty `.nojekyll` file tells GitHub Pages to serve the files as they are.

It's served by GitHub Pages from the `main` branch, at the repo root. To change it, edit `index.html` and push. Pages redeploys within a minute or two.

Levels follow the habits and tools of the Waters Center for Systems Thinking. Not affiliated with Mojang, Microsoft or Wube Software.
