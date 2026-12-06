# Robotics Engineering from Scratch

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Lessons: 87](https://img.shields.io/badge/lessons-87-brightgreen)](ROADMAP.md)
![Languages: English and Korean](https://img.shields.io/badge/lang-EN%20%C2%B7%20KO-orange)
[![Read online](https://img.shields.io/badge/read-online-0a7ea4)](https://robotics-from-scratch.robotics-site.workers.dev)
[![GitHub stars](https://img.shields.io/github/stars/joey114132/robotics-engineering-from-scratch?style=flat)](https://github.com/joey114132/robotics-engineering-from-scratch/stargazers)

A free robotics course for anyone who can write a little Python. You build each idea yourself in a small program, and every motion you see on screen is computed by that lesson's own code. No robot and no robotics background needed.

![Six lesson clips playing at once: a three-ring gimbal whose reported angles flip at 90 degrees, two arms tracing tip loops of different width, two cars braking to a stop line (MPC overshoots less than clipped LQR), two drones riding out a gust, two grippers under the same twist (one box turns), and robots at a crossing (one group deadlocks, the other finishes)](docs/img/hero-clips.gif)

*Every motion here is computed by a lesson's own code.*

**[Start reading online](https://robotics-from-scratch.robotics-site.workers.dev)** with nothing to install, or open the first lesson, [What Is a Robot](phases/00-start-here/01-what-is-a-robot/docs/en.md), right here on GitHub. If the course helps you, a star helps other learners find it.

87 short lessons (about 15 minutes each) in 17 phases: robot arms, wheeled and walking robots, drones, cameras and sensors, path planning, robot learning, robot teams and safety, in English and Korean. Progress is saved in your browser. Full list: [ROADMAP.md](ROADMAP.md).

[![Read the course online at robotics-from-scratch.robotics-site.workers.dev: free, nothing to install, English and Korean](docs/img/banner-online.png)](https://robotics-from-scratch.robotics-site.workers.dev)

For the AI side (machine learning, LLMs, RAG, agents), see the sister course [AI Engineering from Scratch](https://github.com/joey114132/ai-engineering-roadmap-guide).

## Questions you will be able to answer

Each one is a 15-minute lesson with a small program you can run.

- [Why does a robot that is standing perfectly still think it is rolling away?](phases/07-state-estimation/03-imu-integration-and-drift/docs/en.md)
- [Why must a drone tilt before it can move sideways?](phases/10-legged-and-aerial/03-quadrotor-model/docs/en.md)
- [How does a walking robot know early that it is about to fall, and where to step?](phases/10-legged-and-aerial/01-inverted-pendulum-and-zmp/docs/en.md)
- [Why can a robot say it came home when it did not?](phases/08-mobile-robots/01-differential-drive-and-odometry/docs/en.md)
- [Why does a gearbox make a heavy load feel almost weightless to the motor?](phases/04-actuators-and-sensors/01-motor-and-gearbox/docs/en.md)
- [How does a lost robot find itself after someone picks it up and moves it?](phases/08-mobile-robots/02-particle-filter-localisation/docs/en.md)

New to all of this? Start with [What Is a Robot](phases/00-start-here/01-what-is-a-robot/docs/en.md).

## Who this is for

You have never studied robotics. You can write a little Python (variables, loops, functions). You remember high-school math. That is enough. Every new word is explained the first time it appears, and each lesson starts with a short story in everyday words before any math.

## How a robot works, in one picture

Every robot repeats three steps, many times a second:

1. **Sense**: read cameras and other sensors to learn what is happening.
2. **Think**: work out where it is and what to do next.
3. **Act**: send commands to motors so something moves.

The phases follow that loop. Phase 00 starts from zero: what a robot is, points, angles, joints and time steps, one small idea per lesson. Then you learn to describe where things are (phases 01 and 02), then how to make motors move a body (03 to 05), how to sense and estimate (06 and 07), how to drive, plan, walk and fly (08 to 11), and finally how to test, learn, work in teams and stay safe (12 to 16).

![Learning path: six stages from first ideas and math to robot teams, safety and projects](docs/img/roadmap.png)

<details>
<summary>See all 17 phases</summary>

![The 17 phases as toy-render covers: setup, math, kinematics, dynamics and control, actuators, software, perception, estimation, mobile robots, planning, legged and aerial, contact, simulation, learning, swarms, safety and capstones](docs/img/phases-gallery.jpg)

</details>

## Start in three steps

1. Open the [website](https://robotics-from-scratch.robotics-site.workers.dev) and read [lesson 00-01, What Is a Robot](phases/00-start-here/01-what-is-a-robot/docs/en.md). Nothing to install.
2. When you want to run the code, install Python 3.10 or newer, then:
   ```bash
   git clone https://github.com/joey114132/robotics-engineering-from-scratch
   cd robotics-engineering-from-scratch
   python3 -m venv .venv
   . .venv/bin/activate
   pip install -r requirements.txt
   python3 phases/00-start-here/01-what-is-a-robot/code/main.py
   ```
3. Go in order. Each lesson takes about 15 minutes and names the lessons it builds on. Stuck on a word? Check the [glossary](GLOSSARY.md).

## What a lesson gives you

| Part | What it is |
|---|---|
| In Plain Words | the idea as an everyday story, no math |
| Key Terms | the new words of the lesson, one plain line each |
| Clip | a short 3D animation computed by the lesson's code; the website plays it and `robo` shows its poster |
| The Problem, The Concept | what goes wrong, and pictures that show why |
| Build It | the code, small enough to read, with tests |
| Use It | the same thing done with a real library |
| Quiz | six questions to check yourself |

Every lesson runs in simulation only. Nothing here moves real hardware.

## Clips

The clips are computed, not drawn: the motion comes from each lesson's own code. Blue is the failing case, green the fix.

<table>
<tr>
<td width="50%"><img src="docs/img/clip-pid.gif" alt="Two toy cars drive to a stop line with the same PID; the blue one rolls past the line, the green one with anti-windup settles near it"></td>
<td width="50%"><img src="docs/img/clip-quadrotor.gif" alt="Two quadrotors: the blue one gets more thrust and only climbs, the green one gets a small pitch torque, tilts first and then moves sideways"></td>
</tr>
<tr>
<td><em>Lesson 03-04: a car that rolls past its stop line, and the small fix.</em></td>
<td><em>Lesson 10-03: a drone must tilt before it can move sideways.</em></td>
</tr>
</table>

## Read in the terminal

![The robo terminal home screen listing the 17 phases and the next lesson](docs/img/cli-home.png)

`python3 scripts/robo.py` opens the course in your terminal. `robo read 03-02` opens a lesson, `robo quiz 03-02` runs its quiz, `robo daily` gives five review questions. Add `--lang ko` for Korean. Here `robo` is short for `python3 scripts/robo.py`; to type it as written, run `alias robo='python3 scripts/robo.py'` in the repository folder.

The clips and figures are prebuilt and committed, so Blender, Node and a browser are needed only to rebuild them, never to read a lesson or run its code.

## Check the code

```bash
python3 -m pytest phases scripts/tests_robo -q
python3 scripts/check_lessons.py
```

## Limits

- The Korean text was drafted and checked with tooling. No native editor has reviewed it, so corrections are welcome.
- Two `robo` quiz processes at the same moment can undercount XP.

## Contribute

Forks and pull requests are welcome, from a typo to a whole new lesson. Run the two checks above and see [CONTRIBUTING.md](CONTRIBUTING.md).

## License and credits

MIT, see [LICENSE](LICENSE). The lesson shape follows [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) (MIT). The text, code and figures here are original. The Bolt mascot picture below, the 17 phase covers, the social card and banner background and the Bolt animation are AI-generated (Higgsfield), from the Bolt mascot. Models and prompts are in [docs/img/AI-ART.md](docs/img/AI-ART.md). The lesson figures are drawn in code, not generated.

To regenerate the pictures above, run `python3 scripts/readme_roadmap.py`, `node scripts/render_excalidraw.cjs docs/img/roadmap.excalidraw`, `node scripts/readme_shots.cjs cli home cli-home` and `node scripts/social_card.cjs` (the social card and the banner).

<img src="docs/img/hero-bolt.jpg" width="360" alt="Bolt, the course mascot, waves in a toy robotics workshop while a small arm lifts a hex nut and a drone drifts past">
