# REDLINE: City Jazz (SENSTACK ARCADE)

## Add the background video
Put the video in the same folder as `index.html`, named exactly `3dvid1.mp4` (the name is case-sensitive on GitHub Pages).

    city-jazz/
      index.html
      3dvid1.mp4
      README.md

Use an H.264 MP4 so it plays on iPhone and Android. A short loop under about 10 MB loads best. Without the video, a gradient background shows and the game still plays.

## Deploy to GitHub Pages
1. Create a repository, for example `city-jazz`.
2. Upload the three files to the root of the `main` branch.
3. Open Settings, then Pages. Under Source choose "Deploy from a branch", then `main` and `/ (root)`, and save.
4. After a minute or two, open `https://YOUR-USERNAME.github.io/city-jazz/`.

## Test on a real device before launch
- [ ] Start, steer, fire, nitro, pause, restart
- [ ] Joystick (and arrow buttons) with nitro held, on iPhone and Android, with no page scrolling
- [ ] The video plays and loops
- [ ] Radio Play, Pause and volume
- [ ] Rotating the phone and resizing the window
- [ ] No errors in the browser console

iPhone does not let web pages set audio volume. Use the side buttons there; sliding to zero still mutes.
