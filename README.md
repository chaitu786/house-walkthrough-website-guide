# Turn a floor plan into a 3D walkthrough website

By [ARQIVANTA](https://www.instagram.com/arqivanta/). This is how we made "This house is a website". You open it in a browser, slide from day to night, lift the roof off, and walk into any room.

**[Download this guide as a PDF](https://drive.google.com/file/d/1jlDIT55vUfQ0xw6aEmyrUrni8-fa9c4a/view)** (6 pages, with pictures)

You get every step in order, a prompt to copy for each one, and a check to pass before you move on. No source code is included.

> This is a design view, not a construction drawing. A qualified engineer or architect must check anything that will be built.

## What you need

| Item | Why |
|---|---|
| A clear floor plan with room names and sizes | Everything is built from it |
| An AI coding tool, such as Claude Code | It writes and runs the code |
| [Node.js](https://nodejs.org) 20.9 or newer | Runs the website on your computer |
| [Blender](https://www.blender.org), free | Makes the realistic room pictures |
| The owner's permission | Needed if it is a real home and you will show it |

## How it fits together

```
floor plan -> one data file -> live 3D house   -> website
                            -> Blender rooms   -> 360 pictures -> website
```

The one data file is the most important choice. Change a wall there and the 3D house, the pictures and the website all change with it.

## The steps

### Step 1. Turn the plan into data

**Goal:** one file that holds every room, wall, door and window.

```
Read the floor plan I attached. Put every room, wall, door, window and size in
ONE data file. The 3D model, the pictures and the website must all use it.
Say which way is north and which units you use.
List anything you cannot read and ask me. Do not guess sizes.
```

**Check:** ask for a simple 2D drawing made from the data file. Hold it next to your plan. Fix every difference now, because later steps copy the mistakes.

### Step 2. Build the live 3D house

**Goal:** a plain house you can orbit in the browser.

```
Set up a Next.js and React website, exported as a static site.
Use Three.js to build the walls, floors, doors, windows and roof from the data
file. Add a loading screen. Let me orbit and zoom with mouse and touch.
No furniture yet.
```

**Check:** walk around the outside. Every door and window should match the plan.

### Step 3. Add the outside and the time of day

**Goal:** a house that looks good at 5 PM and at 9 PM.

```
Add a garden, trees, a boundary wall, a road and a sky.
Add a time slider from afternoon to night. As it moves, blend the sky colour,
the sun position and the brightness. Turn on the porch and window lights after
sunset. Keep it smooth, with no sudden jumps.
```

**Check:** drag the slider slowly from end to end and look for flicker.

### Step 4. Lift the roof

**Goal:** the whole layout in one view.

```
Add a "Dollhouse" view. The roof lifts off and the camera rises to look down
into the house. Put a label on each room, and never let labels overlap.
Use GSAP so every camera move starts and stops gently.
```

**Check:** read every label on a phone-size screen.

### Step 5. Walk into the rooms

**Goal:** tap a room and arrive inside at eye level.

```
When I tap a room label, fly the camera above that room and then down to eye
level inside it. Let me drag to look around in every direction.
In each doorway, show the name of the next room so I can tap to go there.
Add a walk mode with keys on a computer and a touch pad on a phone.
I must not be able to walk through walls.
```

**Check:** visit every room using only the doorway labels.

### Step 6. Design the rooms

**Goal:** interiors that belong together.

```
Furnish every room from the data file. Keep it premium and simple, with
matching colours. Make the open kitchen the highlight.
Use only free licensed textures and 3D models, and keep a credits file that
lists each source and its licence.
Make three design styles I can switch between with one tap. The layout stays
the same. Only colours, wood, metal and lights change.
```

**Check:** switch styles in the same room. All three should look finished.

### Step 7. Make the realistic 360° pictures

**Goal:** rooms that look like photos.

```
Write Blender Python scripts that build each room from the same data file.
Render one 360 degree picture per room and style in Cycles, 3072 x 1536,
from the same eye point the website uses.
Use soft ceiling lights, real sunlight through the windows and a sky image.
Show me one small test picture per room before the full renders.
```

```
On the website, fade from the live 3D room to its 360 picture when I arrive.
If a picture is missing, keep showing the live 3D room.
```

**Check:** the room must not jump when the picture fades in. If it does, the eye points don't match.

### Step 8. Add the useful extras

```
Add a picture gallery grouped by room, material names I can tap to read,
a guided tour that plays by itself, and a booking form.
Mark the form as a demo until I connect it to a real inbox.
```

### Step 9. Test like a visitor

```
Open the site in a real browser at desktop and phone sizes.
Go through every view, room, style and time of day, and take a screenshot of
each. List what looks wrong, fix it, and show me before and after.
Check that it loads quickly and moves smoothly on a phone.
```

**Check:** then try it yourself on a real phone.

### Step 10. Publish

```
Before publishing, search the whole project for names, addresses, phone
numbers and keys, and list what you find. Then prepare it for Vercel.
Do not publish until I say yes.
```

## When something looks wrong

| What you see | What to ask for |
|---|---|
| The room jumps when the picture appears | "Use the same eye point and direction for the 3D view and the 360 picture" |
| It is slow on a phone | "Draw at lower sharpness while moving and full sharpness when still" |
| Room labels cover each other | "Move labels apart when they overlap" |
| Rooms look flat | "Add soft ceiling light, real sun through the windows and contact shadows" |
| Furniture looks too big or small | "Check each model against its real size in the data file" |
| You can walk through walls | "Block movement at every wall and open only at doors" |

## Final checklist

- [ ] Room sizes, doors and windows match the plan
- [ ] Every room opens from its label and its doorway
- [ ] All styles look finished, by day and by night
- [ ] It works by touch on a real phone
- [ ] Every texture and model has a licence that allows your use
- [ ] The owner agrees, and no name, address or phone number is visible

## Turn it into a reel

1. Record the site at a tall phone size, 1080 x 1920.
2. Open with the finished house and one short line of text.
3. Show one action every three seconds: night, roof, room, style.
4. End by telling people what to do next.

## Credits

Furniture and surfaces: [Poly Haven](https://polyhaven.com) (CC0). Trees and plants: [EZ-Tree](https://github.com/dgreenheck/ez-tree) by Daniel Greenheck (MIT).

Made with AI. Follow [@arqivanta](https://www.instagram.com/arqivanta/) for more.
