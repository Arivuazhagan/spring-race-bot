# Spring Race Bot – DK 900 RPM (Team Uvira, ARC KPRIET)

4-wheel-drive robo race bot with independent spring suspension on every wheel, driven by four 12 V 900 RPM DC geared (Johnson type) motors.

![DK 900 RPM bot](images/DK_900_RPM_BOT_iso.png)

## Repository contents

| Folder | File | What it is |
|---|---|---|
| `cad/` | `DK_900_RPM_BOT.f3d` | Full bot assembly (Fusion archive) |
| `cad/` | `updated_coupler_for_robo_race.f3d` | Wheel coupler assembly: motor + hexcoup + nut + wheel |
| `coupler/` | `hexcoup_TPU.stl` | Hex coupler (print in TPU) |
| `coupler/` | `nut_D20_TPU.stl` | Round retaining nut (print in TPU) |
| `images/` | `*.png` | Renders of the bot and coupler |

## Bot specifications

| Item | Value |
|---|---|
| Drive | 4WD, one motor per wheel |
| Motors | 4 × 12 V DC geared motor, 900 RPM, Ø6 mm shaft |
| Suspension | 4 × independent swing-arm spring suspension (DK 900 SUSPENSION), M6 pivots |
| Wheels | Rim OD 83 mm, tyre OD 116.9 mm, tyre width 47.8 mm |
| Wheel drive | 17 mm AF hex coupler into rim hex pocket |
| Overall size (L × W × H) | 270.8 × 267.5 × 125.7 mm |
| Track (side to side, wheel centres) | ≈ 154 mm |
| Wheelbase (front to rear axle) | ≈ 210 mm |
| Theoretical top speed | π × 0.117 m × 900 / 60 ≈ 5.5 m/s (no load) |

> Masses in the CAD file use default materials, so weigh the real bot for the final mass.

## Wheel coupler (updated for robo race)

![Coupler and nut](images/hexcoup_and_nut.png)

The old design used an M12 thread. Threads printed in TPU did not fit and were hard to print, so the thread was removed. The coupler is now a plain, support-free design locked by one M3 screw.

### Hexcoup (red)
- 17 mm across-flats hex drives the wheel through the rim's hex pocket (4 mm engagement).
- Plain Ø11.5 mm boss, Ø6 mm bore for the motor shaft.
- Ø3 mm cross hole for the M3 lock screw, lined up with the motor shaft's cross hole.

### Nut (green)
- Plain Ø20 mm round sleeve, 14.5 mm long, Ø11.8 mm bore (0.15 mm clearance on the boss).
- Two 0.5 mm flats on the M3 hole axis so the screw head and nut sit flat.
- Clamps the wheel against the hexcoup shoulder so it cannot slide off.

![Coupler on the wheel](images/coupler_wheel_assembly.png)

### Assembly
1. Slide the hexcoup onto the motor shaft, hex towards the motor.
2. Fit the wheel on the hex.
3. Slide the nut over the boss against the wheel hub.
4. Line up the holes and fit an **M3 × 22 bolt + M3 nyloc nut** through nut, hexcoup and motor shaft.

The single M3 bolt stops the wheel turning on the shaft and stops the nut coming off.

### Printing (Bambu A1 or similar, TPU)
- No supports needed.
- Hexcoup: print hex end down.
- Nut: print standing on either flat end.
- Use 4+ walls and about 60 % infill so the hex corners and screw holes hold up.

### Notes
- The hex end of the hexcoup currently reaches Y 12.9 and overlaps the motor's Ø12 boss. Cut a Ø12.2 pocket or shorten the hex to Y 7 before the final print.
- If the motor shaft has a D flat, add a matching flat in the bore so the flat takes the torque instead of the M3 bolt.
- The full bot assembly (`DK_900_RPM_BOT.f3d`) still shows the older M12 nut couplers. Use the STL files in `coupler/` for printing.

## Team
Team Uvira – AeRobotics Centre (ARC), KPRIET.
