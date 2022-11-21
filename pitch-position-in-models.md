These are the different kinds of vertical coordinates:

## Pitch
The `Pitch `class represents pitches by a (`pitchClass`, `octave`, `accidental`) combination.

`pitchClass `is numbered from c (0) to b (7). `octave `is the octave part of scientific notation. `accidental `is 0 for natural, 1 for sharp, and -1 for flat. So C#4 is (0, 4, 1).

They also have a property `diatonicNumber` which is `pitchClass + 7 * (octave - 4)`, i.e. C4 is 0, C5 is 7, and C#3 is -7 (ignoring accidentals). This is a measure for the vertical position in a note staff.

## PitchClass

`PitchClass `objects represent pitches without octave information. C#3 and C#5 have the same pitch class. C#3 does not have the same pitch class as C3 or Db3.

They are defined like `Pitch`, except for octave information.

They also have a property `circleOf5Number`, where c is 0 and other notes are given by number of fifths from c. So g = 1, b flat = -2, f sharp = 6. Positive values indicate number of sharps in the major key on the note. Negative values indicate number of flats.

## View model Positions

Positions in the view model are calculated as pitches, mapped by the current clef. The middle line in a staff is numbered 0, the upper lines are 2 and 4; the lower lines are -2 and -4. So C4 in the alto (C) clef is numbered 0. A4 in the treble (G) clef is numbered -1 (since it is placed in the space below the middle line).

## Physical model Positions

The function `scaleDegreeToY `converts from view model positions to physical positions, which is number of pixels. Or more properly virtual pixels, since the renderer can choose to scale numbers up and down to get the final screen coordinate.

The function yToScaleDegree converts in the opposite direction.

The top line in the staff has y coordinate = 0; every scale degree you go down, the y value is increased by `metrics.scaleDegreeUnit` (usually 3 to match the Emmentaler font).

