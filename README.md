# Make your own drone light show video

One prompt. An AI assistant that can run Python writes the simulation, draws every frame, makes the sound and gives you an MP4 for Instagram Reels, YouTube or a feed post.
Made by [@fly.by.code](https://www.instagram.com/fly.by.code).

## Watch the video

[![Preview: 300 drones form a tree, Santa's sleigh and MERRY CHRISTMAS](preview.gif)](https://cdn.jsdelivr.net/gh/Fly-by-Code-Dev/drone-show-prompt@main/christmas-drone-show.mp4)

[**▶ Watch the full video with sound (32 s)**](https://cdn.jsdelivr.net/gh/Fly-by-Code-Dev/drone-show-prompt@main/christmas-drone-show.mp4) or [download it](https://github.com/Fly-by-Code-Dev/drone-show-prompt/raw/main/christmas-drone-show.mp4).

## How to use it

1. Open an AI assistant that can run Python and give you files, for example Claude with code execution turned on, or Claude Code on your computer.
2. Copy everything in the box below. Change the lines under **MY SHOW**.
3. Paste and send. Look at the still pictures it shows you, ask for changes, then tell it to make the full video with sound.

You need Python 3 with `numpy`, `scipy`, `pycairo` or `Pillow`, and `ffmpeg`. The assistant can check these for you.

## The prompt

```text
Make a drone light show video in Python, frame by frame. Write the code, run it, and give me the MP4.

MY SHOW (change these lines)
- Format: REEL   (choose REEL, FEED POST, SQUARE or LANDSCAPE, sizes below)
- Length: about 32 s
- Number of drones: 300
- Shapes, in order: Christmas tree, snowflake, Santa in his sleigh with one reindeer
- Final message in lights: MERRY / CHRISTMAS
- Opening line: "300 DRONES. ONE SANTA. ZERO COLLISIONS."
- Closing line: "MERRY CHRISTMAS"
- My handle, small at the bottom: @yourname
- Credit, small under my handle: "Prompt by @fly.by.code"
- Music: Jingle Bells (the 1857 tune, public domain) on synthetic bells

OUTPUT
- Use the size and text margins of the format I chose:
  REEL: 1080 x 1920 (9:16), for Instagram Reels, YouTube Shorts, TikTok and Facebook Reels. Keep text out of the top 250 px, bottom 420 px and right 150 px, where the app puts its buttons and caption.
  FEED POST: 1080 x 1350 (4:5), for an Instagram or Facebook feed post. Keep text 80 px from every edge.
  SQUARE: 1080 x 1080 (1:1). Keep text 80 px from every edge.
  LANDSCAPE: 1920 x 1080 (16:9), for a normal YouTube video or a TV. Keep text 100 px from every edge.
- If I ask for more than one format, make one video per format from the same sim.py. Set the size once at the top of render.py and lay out each format again. Do not crop or stretch one video into another.
- 30 frames per second, H.264, yuv420p, CRF 19, AAC stereo sound at 48 kHz, MP4 with faststart.
- Three files: sim.py (positions only), render.py (drawing only) and sound.py (audio only). Every number on screen must come from sim.py.
- Two finished videos for each format: one with music and effects, one with effects only.

STEP 1. BUILD THE SHAPES (sim.py)
- Units are metres. x is right, y is up, z is away from the viewer.
- Every shape is exactly N points, each with its own colour. N is the number of drones.
- No two points in one shape may be closer than 2.2 m. Add points in order of importance and skip any point that is too close to an earlier one.
- If a shape needs fewer than N points, place the rest evenly as something that belongs there (falling snow, a ring, a garland). If it needs more, simplify it. Never leave stray points.
- Start grid: flat on the ground, 2.6 m apart, in stripes of colour.
- Tree: one string of lights wound round a cone, 54 m tall, 21 m base radius, turns 4.2 m apart. Green, with every 7th light red and every 7th gold. Gold star on top, small brown trunk.
- Snowflake: six arms 40 m long in white, three pairs of side branches on each arm at 60 degrees in ice blue. Keep it exactly six-fold symmetric.
- Santa: side view, flying right and climbing at 11 degrees, about 100 m wide. Outline the sleigh in red with gold runners. Fill Santa's coat and hat solid red, beard white, face skin tone. Sack behind him, one arm forward holding gold reins. Reindeer in orange-brown with gold antlers, legs in a gallop, red nose. Fill solid areas with a hexagonal grid of points.
- Text: use a dot-matrix font 7 dots tall and 4 or 5 dots wide, one drone per dot, 2.3 m apart.
- For any other shape: draw it as a few simple outlines first, then fill only the parts people recognise it by.
- Draw all shapes in one test picture and check that each can be recognised at phone size. Fix them before going on.

STEP 2. DECIDE WHICH DRONE GOES WHERE
- For each change of shape, build the matrix of squared distances from every drone to every target.
- Solve it with scipy.optimize.linear_sum_assignment (the Hungarian algorithm).
- Each drone keeps its number for the whole show. Start each change from where the drones really are, including any rotation or drift during the last hold.

STEP 3. MOVE THEM
- Every drone flies a straight line. All start together and all arrive together.
- Timing for each change, with u going from 0 to 1 over 15 s: s = u^3 * (10 - 15u + 6u^2). Position = start + s * (target - start).
- While a shape is held, move it as one rigid body: turn the tree slowly about its vertical axis, turn the snowflake in its own plane, let the sleigh drift forward.
- Play the show 6 times faster than real time and say so on screen.

STEP 4. CHECK IT
- Every 0.02 s of show time, measure the distance between every pair of drones.
- Assert that the smallest distance is at least 1.5 m. If it fails, fix the shape spacing. Do not hide it.
- Also run the first change of shape with random targets, and count how many different pairs come closer than 1.5 m. Keep this number for the video.
- Print the smallest gap, the top speed and the random-target count.

STEP 5. DRAW EACH FRAME (render.py)
- For frame i, the time is t = i / 30. Work out all drone positions at t, project them, draw, and pipe the raw frame to ffmpeg. Do not save thousands of PNG files.
- Background, drawn once and reused: dark blue night sky with faint stars, low hills, pine trees, a few small houses with warm windows, a snow field below. Light snow falling in front.
- Camera: simple perspective. Look down at the grid during take-off, then move smoothly to face the shapes. Each shape should fill about 80 to 90% of the space left for the show, by width or by height, whichever fills up first, without being cut off.
- Each drone: a small bright dot with a nearly white centre. Add a glow by drawing all lights on a quarter-size layer, blurring it twice (small and wide), and adding it on top.
- Add a soft, blurred reflection of the lights on the snow. Add short light trails while drones move. Fade colours from one shape to the next during the move.
- Use a bold sans-serif font that can be read on a phone. No text on top of the shapes.
- REEL, FEED POST and SQUARE: title above the show, numbers below it. LANDSCAPE: title and numbers in a column on the left, show on the right.
- Show my handle small through the whole video, with the credit line "Prompt by @fly.by.code" just under it. Make the credit easy to read on the last screen.
- Always show the smallest gap so far, the number of pairs under 1.5 m, and a progress bar with the step names.

STEP 6. TIMELINE
- 0.0 to 2.3 s: the best shape is already flying. Opening line on screen.
- 2.8 to 4.8 s: cut to the ground, the grid lifts off. "STEP 1: LIFT OFF"
- 4.9 to 8.1 s: random targets. Drones that come closer than 1.5 m turn red, and a counter goes up. "PICK TARGETS AT RANDOM?"
- 8.1 to 8.8 s: rewind to the grid.
- 9.0 to 14.1 s: matched targets, first shape. "STEP 2: MATCH EACH DRONE TO A LIGHT", then the close-pair count at 0.
- 14.1 to 18.5 s: second shape. "STEP 3: STRAIGHT LINES, SAME TIMING"
- 18.5 to 24.3 s: third shape.
- 24.3 to 32.6 s: the message in lights, then the closing line, my handle and the credit line.
- Change these times if I asked for more or fewer shapes, or another length. Keep the best shape in the first second.

STEP 7. MAKE THE SOUND (sound.py)
- Make all sound in code with numpy, 48 kHz stereo. No downloaded samples and no copyrighted recordings.
- Take every cue time from the timeline in render.py, so sound and picture stay in step.
- Bell note: add sine waves at 1, 2, 3.01, 4.17 and 5.43 times the note frequency, with levels 1, 0.55, 0.28, 0.16 and 0.08. Each fades out exponentially at 3.2, 4.5, 7, 11 and 16 per second. 2 ms fade-in.
- Sleigh bells: a 0.16 s burst of noise between 5 and 12 kHz with a fast fade-out, on every beat, alternating left and right.
- Music: 2 bars of sleigh bells, then the Jingle Bells chorus in C major, 4 beats a bar. Set the tempo so the last note lands about 1 s before the video ends. Notes (note:beats):
  Line A: E4:1 E4:1 E4:2 | E4:1 E4:1 E4:2 | E4:1 G4:1 C4:1.5 D4:0.5 | E4:4
  Line B: F4:1 F4:1 F4:1.5 F4:0.5 | F4:1 E4:1 E4:1 E4:0.5 E4:0.5 | E4:1 D4:1 D4:1 E4:1 | D4:2 G4:2
  Line C: F4:1 F4:1 F4:1.5 F4:0.5 | F4:1 E4:1 E4:1 E4:0.5 E4:0.5 | G4:1 G4:1 F4:1 D4:1 | C4:4
  Play A B A C A C. Chords, one per bar: A = C C C C, B = F C D G, C = F C G C. Bass note on beats 1 and 3, chord on beats 2 and 4, quieter than the tune.
- If I named other music, use only a public domain tune or write a new one.
- Effects: a soft propeller hum that gets louder when the drones move faster, a whoosh at each change of shape, a short tick when a pair comes too close (at most 14 a second), a rewind sound, and three rising bell notes when each shape is complete.
- Keep the music in front and the hum quiet. Normalise with ffmpeg loudnorm to -14 LUFS, true peak -1.5 dB. Fade out over the last 0.8 s.
- Add the sound to the finished video with ffmpeg, without encoding the picture again.
- Check that the audio is as long as the video, is not silent and does not clip. Print the length, loudness and peak.

HOW TO WORK
1. Write sim.py, run it, and show me the printed numbers and the test picture of all shapes.
2. Write render.py and show me one still from each part of the timeline in a single picture. Fix anything cut off, overlapping or hard to recognise.
3. Wait for my OK, then make the full video, write sound.py, and give me the MP4 files.
4. Also write a short caption for my post. End it with: "Made with the free drone show prompt by @fly.by.code"
```

## Credit

The prompt is free to use and change. If you post a video made with it, please keep the line "Prompt by @fly.by.code" on screen or in your caption, and tag [@fly.by.code](https://www.instagram.com/fly.by.code) so we can see what you made.

## Why the drones never collide

If every shape keeps its lights a distance *d* apart, and drones are matched to lights by the smallest total squared distance, and all fly straight lines on the same timing, then no two drones get closer than *d* / √2. With *d* = 2.2 m that is 1.56 m. In our show the closest was 1.70 m. With random targets, 388 pairs came closer than 1.5 m.

The method is called CAPT: M. Turpin, N. Michael and V. Kumar, "CAPT: Concurrent assignment and planning of trajectories for multiple robots", International Journal of Robotics Research, 2014.

This is an animation, not a flight plan. It assumes perfect tracking, no wind and no downwash. Do not fly real drones from it.
