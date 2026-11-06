# Autonomous strategy

Goal: tip our alliance's hive for 20 points, try again if the first shot didn't
land, then leave/park for the rest of the points. Auto is only 30 seconds.

## Starting hive state (needs a final check against the manual)

Per the team's own look at the field, at the start of a match:

| Alliance | Cell | Starts... |
|---|---|---|
| Red | Audience | Tipped **up** - this is the receiving cell, shoot at it first |
| Red | Scoring | Tipped down |
| Blue | Scoring | Tipped **up** - this is the receiving cell, shoot at it first |
| Blue | Audience | Tipped down |

> **Not yet checked against the manual's own field diagram.** If this is backwards,
> every auto below watches the wrong AprilTag cluster. Confirm on the field before
> trusting it in a match.

## The routine (same shape for every starting position)

1. Look for the AprilTag cluster on the cell that should start up (see table above).
2. Tag in sight -> shoot our 4 preloaded POLLEN at it.
   * The up-facing cell already has 3 NECTAR pre-staged in it (not pollen - different
     element, but it counts toward the same tip). Our 4 plus those 3 should be enough.
3. Wait a couple seconds, then look again.
   * Tag no longer seen -> it tipped.
   * Tag still seen -> it didn't tip. Turn 90 degrees, drive forward 30 in with the
     intake on to pick up more pollen, drive back 30 in, turn back, find the tag
     again, and try shooting whatever we picked up.
4. Leave/park with whatever time is left.

Only the tag range and the turn direction change between positions - the shape of
the routine is the same for all four.

## The four opmodes

| OpMode | Alliance | Start position | Tag range to watch |
|---|---|---|---|
| `AutoRedClose` (built) | Red | Close | `TAG_RED_AUDIENCE_MIN/MAX` |
| `AutoRedFar` (not built yet) | Red | Far | `TAG_RED_AUDIENCE_MIN/MAX` - same hive, same up-cell, only the drive path differs |
| `AutoBlueFar` (built) | Blue | Far | `TAG_BLUE_SCORING_MIN/MAX` |
| `AutoBlueClose` (not built yet) | Blue | Close | `TAG_BLUE_SCORING_MIN/MAX` - same hive, same up-cell, only the drive path differs |

Both robots on the same alliance watch the same cell, since a hive only has one
cell up at a time. Close vs. Far only changes how each robot drives to get there,
and which way "90 degrees" points for the retry.

## Before this goes in a real match

* **Starting hive state above** - confirm against the manual's field diagram, not just this page.
* **Pollen vs. nectar:** the robot preloads 4 POLLEN (the legal max, G407). The 3
  pieces already sitting in the up-facing cell are NECTAR, a different element -
  don't mix the two up in code or telemetry labels.
* **Stay on our side (G402):** the retry drive (turn 90, out 30 in, back 30 in) has
  to stay within our alliance's own columns. Depending on which way "90 degrees"
  points for each of the 4 positions, that 30-inch trip could cross into the
  opponent's side, which is a MAJOR FOUL. Check this physically for every position.
* The manual doesn't give an exact number of elements needed to tip a cell, just
  "enough". The "4 pollen + 3 nectar should do it" plan is a good guess, not a
  guarantee - confirm on the real hive.
