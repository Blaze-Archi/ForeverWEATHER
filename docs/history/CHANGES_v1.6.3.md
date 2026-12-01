# ForeverWEATHER 1.6.3

The drops are back on the cars and look like small dark lenses again, the simulations hold still while the game is
paused, no more mist cloud around parked cars, and the drops on the camera lens are out of focus like real ones. This
is the first tested release of the 1.6 line: it carries everything of 1.6.0 and 1.6.1 (glass fog, body mist, rain
sound, calmer puddles, two-layer glass drops).

## Drops on the cars: back on every paint

On many cars the hood, the roof and the doors got no drops at all, only the window frames and the grille did.

- **Why:** the drop pass left out every surface whose roughness in the game's G-buffer was above 0.65 (meant for tyres
  and rough trim). The game stores the roughness of the paint's *base* layer there, and a clear-coated paint (most of
  BeamNG's factory paints: base roughness 1 under a glossy clear coat) reads as rough as rubber. On those paints the
  whole body was left out. This was in the mod since 1.0; it showed or not depending on the car and its paint.
- **Now:** rough surfaces count as bodywork from 0.45 m above the ground. Every painted panel gets drops whatever its
  clear coat; the tyres and the rough trim of the underbody stay dry.

## Drops on the cars: dark little lenses with a crisp highlight

Under a bright sky the drops on a dark car were flat white specks. They are small dark lenses again, each with a sharp
little highlight on the side that faces the sky, scattered over the paint.

- **Light catch** for the drops on the cars: default **0.1** (was 0.5). At 0.5 the whole bead mirrored the bright sky
  on dark paint; at 0.1 only its rim does, and the bead shows the dark, upside-down view through the water.
- If you never changed it, your setting moves to 0.1. A value you picked stays. Glass drops keep their own setting.

## Paused game: the simulations hold still

While the game was paused (pause, photo mode) the simulated ripples, mist and glass water kept running with no time
passing. A ripple then kept moving at its last speed with nothing to slow it, three times a frame, until the puddles
were all veins; the mist had no drag and no evaporation, so its rounding noise piled up.

- Now these simulations do not run at all while the game is paused. Their grids stay where they were, so the water and
  the mist hold still on screen and go on exactly where they stopped when you unpause.

## No more mist cloud around parked cars

A thick cloud of tyre mist could build up around cars that stood still (seen in game: two parked cars, no wheel
turning). One car's front tyres carried an impossible tread speed in the mod's smoothed value (7e8 m/s); the mist took
it as 80 m/s of wheelspin and kept spraying.

- The smoothed tread speed can no longer exceed what the tyre can do (its ground speed + 60 m/s, at most 150 m/s), as
  the raw reading already could not.

## Drops on the camera lens: out of focus

A drop on the lens sits far closer than the camera focuses. The big ones were drawn sharp, with a hard edge and a sharp
upside-down picture inside, and read as solid grey balls standing in the scene.

- Their edge now fades out over the outer third, the view through them is blurred over a disc a third of the drop wide
  (nine samples, was a cross of five), their dark rim is softer and the scene shows through them a little.

## Also

- Version 1.6.3 is a tested release: no pre-release notice in the game's log, the settings panel or the zip.
- Settings version 31 (the light catch move above).

## How it was tested

In game: BeamNG.drive 0.40.5, DX12, West Coast USA. A black ETK 800 in a factory-style clear-coat paint and the
Scintilla, parked in rain by day, at dusk and at night. Checked: drops on the hood and roof (and the pass's own debug
views), the light catch from 0 to 0.5 against the reference look, the settings move from 0.5, a 20 s pause with the
ripples' debug view before, during and after, the mist cloud's cause (the tyres' values read from the running mod) and
its fix, the lens drops, and that the glass fog, the body mist and the rain sound run without errors (the sound by its
state, not by ear). No errors from the mod in `beamng.log`.

Not tested this time: driving at speed, Vulkan, a car with a rear wiper.
