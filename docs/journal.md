# Space Flight: how it was made

The exact prompts, replies and resulting builds. Typos and dictation slips are kept as sent.

---

## 1. First draft (2026-12-30)

### My prompt

I want to make an app where I am fluting through space, from my pov, holding my phone in front of me in landscape mode and turning it to steer left and right, and tilting it to go faster and slower. Let’s start with dinner simple objects tumbling in dice toward me that I have to avoid. Simple one color 3d shapes, outlines but no fills. My goal is to move forward and steer around the objects. If I hit one of them, I bounce backward for a moment before I can resume. May I see a draft build?

### Claude's response

I'll build you a first draft: tilt controls, outlined shapes tumbling toward you, and a bounce-back when you hit one.

The draft renders and runs in my test browser. I'm thinning out the shapes a little, then publishing it.

Here's build 1, your first draft. **Open it in Safari**, signed in to Claude, because tilt is blocked inside the Claude app:

https://claude.ai/artifact/57QrKDiHpxesDMMBZjgitj

1. Turn your phone sideways. If the screen doesn't rotate, turn off Portrait Orientation Lock.
2. Tap **Start with tilt** and allow motion access. It may ask you to tap Start a second time.
3. Turn the phone like a steering wheel to steer. Tip the top away to go faster, or toward you to slow down.

Cubes, pyramid-like tetrahedrons, octahedrons and icosahedrons tumble around you in outline, one color per shape. Hit one and you bounce backward with a red flash, then pick up speed again. **Re-center** makes your current holding angle the new neutral speed.

I tested the drawing and touch mode in a desktop browser, but not real tilt on an iPhone. When you try it, check:

- **Steering:** I read "turning" as a steering wheel motion. If you meant swinging the phone left and right in front of you, I can switch it.
- **Direction and feel:** tell me if either control is reversed, too twitchy or too sluggish.
- **Difficulty:** tell me if there are too many or too few shapes, or if they're too big.

### The build

- Code: [snapshots/build-1/index.html](../snapshots/build-1/index.html)
- Artifact: https://claude.ai/artifact/57QrKDiHpxesDMMBZjgitj

---

## 2. Free flight (2026-12-30)

### My prompt

And I realize now that I want to be able to navigate up and down by tilting the phone as well. So the objects coming at me should be not all in one plane like they are. They should be strewn all across the field of vision, and I want to be able to fly left, right, up and down anywhere. And that means I'm going to need another, maybe a little slider control in the lower right corner for me to use my thumb to speed up and slow down.

### Claude's response

Build 2 will have free flight in every direction, shapes all around you, and a thumb slider for speed. I'll make it a separate artifact so build 1 stays as it is.

Build 2 is ready at a new link, so build 1 stays as it was. Open it in Safari:

https://claude.ai/artifact/GmBWqM7YhTFzMaYC3PHESr

- **Steering:** turn the phone like a wheel for left and right. Tip the top toward you to climb, or away to dive.
- **Holding a direction:** tilt sets how fast you turn, so return to your starting position to fly straight.
- **Speed:** drag the thumb slider in the lower right. It stays where you leave it.
- **Obstacles:** shapes are now scattered through the whole view, in every direction you fly.

If up and down feel backward, pause and tap **Up/down: normal** to flip them. I checked the display and slider in a desktop browser, but real tilt still needs your iPhone.

### The build

- Code: [snapshots/build-2/index.html](../snapshots/build-2/index.html)
- Artifact: https://claude.ai/artifact/GmBWqM7YhTFzMaYC3PHESr
