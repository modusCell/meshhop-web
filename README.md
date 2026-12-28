# meshhop-web

The website of [MeshHop](https://meshhop.app), a messenger for MeshCore radios on iPhone, iPad and Mac.

Plain HTML and CSS, with a little JavaScript for the device switch and the drawing area. No build step, cookies or analytics. To look at it on your own computer:

```bash
python3 -m http.server 8080
```

The screenshots come from the app with its simulated radio. The people and messages in them are made up. The small drawings in `img/draw` are the ready-made pictures of the app.

The Mac app is in `download`. For a new version, add its DMG with the version in the name, then change the version, size, date and checksum in `download/index.html`. Keep the old files, because other places may link to them. Then change the version and checksum in the [Homebrew list](https://github.com/modusCell/homebrew-tap) too.
