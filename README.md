# MAZEBOT search lab

A 3D web app that shows how BFS and DFS search a maze. A small model of my MAZEBOT robot drives to every cell the search explores, so you can see what each algorithm costs on a real robot.

- **BFS** (queue) always finds the shortest path, but the robot ends up driving back and forth across the maze.
- **DFS** (stack) drives far less, but the path it finds is not always the shortest.

Press BFS or DFS, watch the frontier update live, then compare both runs in the results table.

Built with plain HTML and [three.js](https://threejs.org). No build step: open `index.html` or serve it with GitHub Pages.

Part of my ESP32-S3 maze solving robot project. By Phil Afriyie Jr., TechCamp Boot Camp.
