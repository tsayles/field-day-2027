# Rotator system: as-found condition report

**Inspection dates:** November 29 and 30, 2026

**Report date:** November 30, 2026

**Scope:** The 20 m rotator, its controller, pigtails, and long cable assembly.

**Method:** Visual and hands-on inspection, documented with photographs. No
electrical or functional tests were performed.

## Summary

The 20 m rotator is **mislabeled "VHF"** and **one of its four yellow mounting
standoffs is missing**. A black-taped spacer and separate bolt occupy that
position. The base has mixed ring, spade, and bare-wire terminations, and the
rotator-side pigtail has no strain relief where it enters the base. The
exposed Molex-style plugs take two hands to mate and unmate. The long cable
has separate strain relief, and the pigtails have adequate length for handling.

Related records: [rotator rehabilitation issue #6](https://github.com/tsayles/field-day-2027/issues/6),
[repair and test records in issue #39](https://github.com/tsayles/field-day-2027/issues/39),
and [rehabilitation plan and board deck in PR #56](https://github.com/tsayles/field-day-2027/pull/56).
The [2026 after-action review](../debrief/aar-mk-2026-field-day-discussion.md)
provides broader context; this inspection covers only one system.

## Findings

| Finding | Evidence | Observed condition |
|---|---|---|
| **Issue: mixed rotator-base terminations** | [Photo 2](#photo-2): `IMG20261129205722`. | Ring terminals, spade terminals, and bare-wire connections are used together on the rotator-base screw-terminal strip. Red-insulated crimp terminals and exposed conductor are present. |
| **Issue: exposed 9-pin Molex connectors** | Connector faces in photos [4](#photo-4), [5](#photo-5), and [10](#photo-10); wire entries in photos [3](#photo-3), [6](#photo-6), and [11](#photo-11). | The connectors hang free on the cable ends with no enclosure, protective caps, boots, or sealing at the wire entries. Mating faces and contacts are open when disconnected. |
| **Issue: two-handed mating and unmating** | Handling during inspection; free-hanging housings shown in photos [3](#photo-3), [4](#photo-4), [10](#photo-10), and [11](#photo-11). | Neither connector half is mounted or supported, so both halves must be held to mate or separate the plugs. |
| **Issue: no strain relief on rotator-side pigtail** | Photos [2](#photo-2), [14](#photo-14), and [15](#photo-15); compare the controller jacket clamp in [photo 9](#photo-9). | The black pigtail cable runs unsecured to the rotator-base terminal strip. No clamp, grommet, or tie anchors its jacket to the casting, so pulls on the pigtail are carried by the conductors and terminations. |
| **Issue: one original mounting standoff missing** | [Photo 14](#photo-14) shows the four positions; [photo 15](#photo-15) shows the substitute. | Three yellow standoffs remain. Each has a threaded stud at the casting end and a threaded hole at the free end. The fourth position has an unthreaded through-hole spacer wrapped in black tape, with a separate bolt through it. |
| **Issue: incorrect band label** | [Photo 13](#photo-13) shows the housing label. | This is the 20 m station's rotator. The yellow tape on its housing reads "VHF" repeatedly, not "20 m." |
| **Good: long-cable strain relief** | [Photo 7](#photo-7). | A wire-mesh cable grip with a support loop and snap hook provides an attachment point that carries cable weight independently of the electrical connector. |
| **Good: pigtail length** | Handling during inspection; routing and slack visible in photos [3](#photo-3), [8](#photo-8), [9](#photo-9), and [11](#photo-11). | The pigtails place the connectors far enough from the equipment terminals to be handled without working directly at the terminals. Lengths were not measured. |

### Identification

The rotator base carries a stamping that appears to read **CD45 2 SER 1 AUG82**
([photo 1](#photo-1)). The controller rear label identifies **Telex / hy-gain**
and has a partly damaged model line with **H-IV/CD-45-II** visible
([photo 8](#photo-8)). The controller label also shows **120 VAC, 50/60 Hz,
3.0 AMP**.

The connectors described as "9-pin Molex" have **nine housing positions**. On
each mating face examined, eight positions are populated and one is vacant.
The manufacturer, connector series, and pin assignments were not identified.

### Yellow mounting standoff: size estimates

These are tape estimates for a **remaining yellow standoff**, not the
black-taped substitute.

| Feature | Approximate size | Basis |
|---|---|---|
| Exposed body length, excluding stud | 7/8 to 1 in (22 to 25 mm) | In [photo 16](#photo-16) the hook is at the casting and the free end is near the 1-inch mark. The tape is beside the body, not on its centerline. |
| Body outside diameter | 5/8 in (16 mm) | In [photo 17](#photo-17) the hook is at one rim and the opposite rim is near the 5/8-inch tick. |
| Visible threaded opening | About 1/4 in across (6 mm) | In [photo 18](#photo-18) the opening spans roughly that distance on the adjacent scale. This is the visible opening, not a nominal thread size. |

The angled views and the offset between the tape and the part limit precision.
The stud is inside the casting; its length and diameter are not visible.
Neither thread pitch nor tapped-hole depth was determined.

### Not determined by this inspection

No continuity, insulation, contact-retention, voltage-drop, motor, brake, or
position-indication tests were performed. Screw tightness, crimp quality,
internal mechanism condition, conductor pinout, and cable and pigtail lengths
were not determined. Surface dirt, wear, and discoloration are visible; their
electrical significance was not assessed.

## Captioned photo record

The original filenames are retained for traceability. Select an image to view
its repository copy at full size.

<a id="photo-1"></a>
### Photo 1 - Rotator identification and base casting

[![Rotator base with stamped CD45-family identification and surface wear](images/rotator-as-found-2026-11-29/IMG20261129205643.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205643.jpg)

**`IMG20261129205643.jpg`** - Close-up of the cast rotator base, mounting
features, and identification stamping (apparently CD45 2 SER 1 AUG82).
Scratches and surface discoloration are visible.

<a id="photo-2"></a>
### Photo 2 - Mixed terminations at the rotator base

[![Rotator-base screw terminals with a mix of insulated lugs and bare conductors](images/rotator-as-found-2026-11-29/IMG20261129205722.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205722.jpg)

**`IMG20261129205722.jpg`** - Ring, spade, and bare-wire connections are mixed
on the rotator's screw-terminal strip. Red-insulated crimp terminals and
exposed conductor near the upper connections are visible.

<a id="photo-3"></a>
### Photo 3 - Rotator-side pigtail connector, wire-entry view

[![Rotator-side white connector and individual wires extending beyond the cable jacket](images/rotator-as-found-2026-11-29/IMG20261129205912.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205912.jpg)

**`IMG20261129205912.jpg`** - The rotator-side pigtail ends in a free-hanging
white Molex-style housing. Individual insulated wires run from the jacket to
open connector entries; no backshell, boot, or seal is present.

<a id="photo-4"></a>
### Photo 4 - Rotator-side connector mating face

[![Three-by-three connector face with eight visible pin contacts and one vacant position](images/rotator-as-found-2026-11-29/IMG20261129205930.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205930.jpg)

**`IMG20261129205930.jpg`** - Face-on view of the rotator-side nine-position
housing: eight pin contacts and one vacant cavity. The unmated contacts are
exposed; no cap is present.

<a id="photo-5"></a>
### Photo 5 - Long-cable connector mating face

[![Socket-contact connector held in front of the coiled gray cable](images/rotator-as-found-2026-11-29/IMG20261129205941.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205941.jpg)

**`IMG20261129205941.jpg`** - Socket-contact housing on the long gray cable,
with eight contacts and a vacant ninth position. The mating face is uncapped.

<a id="photo-6"></a>
### Photo 6 - Wire entries at both ends of the long cable

[![Both gray cable jackets stop short of the white connector housings](images/rotator-as-found-2026-11-30/IMG20261130191835.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191835.jpg)

**`IMG20261130191835.jpg`** - Both ends are held side by side, wire entries
toward the camera. Individual insulated conductors run from each gray jacket
to the white housing with no boot covering either bundle.

<a id="photo-7"></a>
### Photo 7 - Long cable with separate mechanical support

[![Coiled gray cable with both loose connectors at the front and a snap hook and wire loop to the left](images/rotator-as-found-2026-11-30/IMG20261130191809.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191809.jpg)

**`IMG20261130191809.jpg`** - Both connectors lie in front of the coil. To the
left, the mesh grip, wire loop, and snap hook provide a separate attachment
point for the cable weight.

<a id="photo-8"></a>
### Photo 8 - Controller rear panel and identification

[![Controller rear panel showing terminal strip, fuse holder, mains cord, and hy-gain label](images/rotator-as-found-2026-11-29/IMG20261129210041.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210041.jpg)

**`IMG20261129210041.jpg`** - Controller rear panel: terminal strip, pigtail
routing, fuse holder, mains-cord entry, and Telex / hy-gain label (partial
model line H-IV/CD-45-II; 120 VAC, 50/60 Hz, 3.0 AMP). Handwritten color notes
are present around the terminals.

<a id="photo-9"></a>
### Photo 9 - Controller terminal strip and jacket clamp

[![Controller pigtail jacket clamped to the rear panel beside the wired terminal strip](images/rotator-as-found-2026-11-29/IMG20261129210047.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210047.jpg)

**`IMG20261129210047.jpg`** - Closer view of the controller terminations, with
a metal clamp securing the gray cable jacket to the rear panel. Handwritten
color references are visible beside the wiring.

<a id="photo-10"></a>
### Photo 10 - Controller pigtail connector mating face

[![Controller-side nine-position connector with socket contacts and a vacant corner cavity](images/rotator-as-found-2026-11-29/IMG20261129210057.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210057.jpg)

**`IMG20261129210057.jpg`** - Controller-side socket housing with an open mating
face, eight contacts, and a vacant corner position. No protective cap is
present.

<a id="photo-11"></a>
### Photo 11 - Controller pigtail connector, wire-entry view

[![Controller pigtail resting on the case with colored wires visible at the open connector entries](images/rotator-as-found-2026-11-30/IMG20261130191620.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191620.jpg)

**`IMG20261130191620.jpg`** - The connector rests on the controller case.
Colored wires enter separate cavities in the back of the plug; the gray
jacket ends short of the housing.

<a id="photo-12"></a>
### Photo 12 - Controller front panel

[![Hy-gain controller front with direction meter, calibration knob, power control, and direction and brake controls](images/rotator-as-found-2026-11-29/IMG20261129210136.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210136.jpg)

**`IMG20261129210136.jpg`** - Front panel: direction meter, calibration knob,
power control, and clockwise, counterclockwise, and brake-release controls.
Dust and wear are visible.

<a id="photo-13"></a>
### Photo 13 - Incorrect VHF label on the 20 m rotator

[![Yellow tape marked VHF repeatedly on the rotator housing above a separate white direction label](images/rotator-as-found-2026-11-30/IMG20261130191638.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191638.jpg)

**`IMG20261130191638.jpg`** - The yellow band label below the mast clamp reads
"VHF" in alternating orientations. The white tape below it is a separate
north-direction marking.

<a id="photo-14"></a>
### Photo 14 - Three yellow standoffs and the open fourth position

[![Underside of the rotator with three yellow standoffs and an open hole at upper right](images/rotator-as-found-2026-11-30/IMG20261130191656.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191656.jpg)

**`IMG20261130191656.jpg`** - The whole base is visible. Three yellow
standoffs project from the casting; the fourth mounting hole, at upper right
in this view, is open. The black pigtail runs loose to the terminal strip with
no clamp on its jacket.

<a id="photo-15"></a>
### Photo 15 - Black-taped through-hole spacer in the fourth position

[![Three yellow standoffs and a white spacer wrapped in black tape with a bolt projecting through it](images/rotator-as-found-2026-11-30/IMG20261130191943.jpg)](images/rotator-as-found-2026-11-30/IMG20261130191943.jpg)

**`IMG20261130191943.jpg`** - With the substitute in place, the white end of
the unthreaded spacer is visible beneath the black tape. A separate hex-head
bolt passes through it. The three yellow standoffs have open threaded ends
instead.

<a id="photo-16"></a>
### Photo 16 - Standoff body length from casting to free end

[![Tape hook at the rotator base with the inch scale beside a yellow standoff](images/rotator-as-found-2026-11-30/IMG20261130192220.jpg)](images/rotator-as-found-2026-11-30/IMG20261130192220.jpg)

**`IMG20261130192220.jpg`** - The tape runs alongside the installed body.
The free end is close to the 1-inch mark; the stud inside the casting is not
part of this reading.

<a id="photo-17"></a>
### Photo 17 - Standoff outside diameter

[![Inch scale across the end of the yellow cylinder with the hook at the left rim](images/rotator-as-found-2026-11-30/IMG20261130192311.jpg)](images/rotator-as-found-2026-11-30/IMG20261130192311.jpg)

**`IMG20261130192311.jpg`** - With the hook against the left rim, the right
rim of the body falls near 5/8 inch on the upper scale.

<a id="photo-18"></a>
### Photo 18 - Threaded opening at the free end

[![Close view of internal threads just above the tape graduations](images/rotator-as-found-2026-11-30/IMG20261130192258.jpg)](images/rotator-as-found-2026-11-30/IMG20261130192258.jpg)

**`IMG20261130192258.jpg`** - Threads are visible inside the opening above
the tape. The blade partly covers the opening; the photo shows neither its
full depth nor the stud on the opposite end.

## Image provenance

Source: 25 JPEGs in `as_found_rotator_images`: 13 from November 29 and 12
from November 30. The photo record includes nine from each inspection. Copies
are grouped by date and retain their original filenames. Source images were
left unchanged.

Repository copies retain the full frame and aspect ratio, with orientation
applied before resizing. Each has a maximum edge of **2,000 pixels**, encoded
as an optimized progressive JPEG at quality 85. EXIF metadata was removed
from the copies. The 18 included copies total approximately **6.05 MB**
(decimal units). No sharpening, retouching, or generated visual content was
added.
