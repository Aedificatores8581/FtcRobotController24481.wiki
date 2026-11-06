# Autonomous strategy

Goal: tip our alliance's hive for 20 points, try again if the first shot didn't
land, then leave/park for the rest of the points. Auto is only 30 seconds.

## Starting hive state (needs a final check against the manual)

> The opmodes below now watch the tags on their own side (see the table in "The four opmodes"),
> not only the cell listed here as starting up. Update this table if that turns out to be wrong.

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

1. Drive out 20 in and look for the AprilTag cluster on our own side's hive (see table below).
   The flywheel is already spinning, it starts at the beginning of auto.
2. Tag in sight -> back up 19 in, turn on the intake and shoot 3 pieces at it.
   * Before every shot the robot waits until the flywheel is back up to speed
     (`LauncherConfig.TARGET_VEL`, in ticks/sec) and has stayed there for 0.1 s.
     If it never gets there it fires after 2 s anyway ("TIMED OUT" shows in telemetry).
3. No tag after 8 s -> back up 8 in and skip the shooting.
4. Leave/park with the time left. Auto stops at exactly 30 seconds.

**Not built yet:** the retry (turn 90, drive out 30 in with the intake on, come back,
look again, shoot more). Also the Limelight tilt servo (`Vision.setTilt()`) is wired up
but nothing uses it yet.

## The four opmodes

Each opmode watches the tags on its **own** side of the field.

| OpMode | Alliance | Side | Tags watched | Park path | Status |
|---|---|---|---|---|---|
| `BlueScoring` | Blue | Scoring | `TAG_BLUE_SCORING` 42-45 | left, up, left into the loading zone | **Tested** |
| `RedScoring` | Red | Scoring | `TAG_RED_SCORING` 30-33 | mirror of BlueScoring (right, up, right) | Not tested |
| `BlueAudience` | Blue | Audience | `TAG_BLUE_AUDIENCE` 38-41 | 24 in, turn right 90, 41 in | Not tested, path is a guess |
| `RedAudience` | Red | Audience | `TAG_RED_AUDIENCE` 34-37 | 24 in, turn left 90, 41 in | Not tested, path is a guess |

Red is the left side of the field and Blue is the right, so the Red paths are the Blue
paths with the turns flipped.

The code lives in `TeamCode/.../opmodes/auto/`. `AutoBase` holds the shared steps
(`shootAtHive`, `shoot`, `waitForHiveTag`); each opmode only picks its tags and its park path.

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
