# Rotator system: as-found condition report

**Photo date:** November 29, 2026

**Report date:** November 30, 2026

**Scope:** One rotator, its controller, pigtails, and long cable assembly.

## Summary

The photographs document three rehabilitation priorities: **mixed ring, spade,
and bare-wire terminations at the rotator base; exposed 9-pin Molex-style
connectors; and plugs that require two hands to mate and unmate.** Preserve two
useful features: **the long cable's strain relief and the service length of the
pigtails.** Improve the connections without losing those practical advantages.

This is a photographic baseline, not a functional test or a diagnosis of the
Field Day failures. All 13 supplied images are included and individually
captioned below. The two-handed handling difficulty and favorable assessment
of pigtail length are the owner's observations; still photographs cannot
demonstrate mating effort or establish exact cable lengths.

Related work: [rotator rehabilitation issue #6](https://github.com/tsayles/field-day-2027/issues/6),
[repair and test records in issue #39](https://github.com/tsayles/field-day-2027/issues/39),
and [proposed rehabilitation plan and board deck in PR #56](https://github.com/tsayles/field-day-2027/pull/56).
The [2026 after-action review](../debrief/aar-mk-2026-field-day-discussion.md)
provides broader context; this photo set covers only one system.

## Findings and rehabilitation implications

| Finding | Evidence | Significance and follow-up |
|---|---|---|
| **Issue: mixed rotator-base terminations** | [Photo 2](#photo-2): `IMG20261129205722` shows insulated crimp terminals alongside bare conductor terminations. The owner identifies the mix as ring, spade, and bare wire. | Different attachment methods complicate consistent servicing and retention. Record the existing wiring before disturbing it, then use a consistent, manufacturer-compatible termination method with correct conductor capture, insulation, and strain relief. Do not select lugs or tightening torque from the photograph alone. |
| **Issue: exposed 9-pin Molex connectors** | Connector faces in photos [4](#photo-4), [5](#photo-5), and [10](#photo-10); uncovered wire-entry areas in photos [3](#photo-3) and [11](#photo-11). | The loose connectors are shown without protective caps, an enclosure, or visible sealing at their wire entries. This leaves opportunities for contamination, moisture exposure, and handling damage during outdoor use or storage. Provide a verified weather-resistant connection arrangement and protection when disconnected. No ingress-protection rating or actual water damage is established by these images. |
| **Issue: two-handed mating and unmating** | Owner's handling observation; the free cable-end housings are illustrated in photos [3](#photo-3), [4](#photo-4), [10](#photo-10), and [11](#photo-11). | Both halves must be supported and manipulated, making setup and teardown awkward when the cable or connector is hard to reach. Evaluate an accessible, mechanically supported mating point and an easy-to-operate locking connector. Confirm usability on the bench, including with work gloves, rather than assuming a replacement solves the problem. |
| **Good: long-cable strain relief** | [Photo 7](#photo-7) shows a wire-mesh cable grip, support loop, and snap hook. | The assembly provides a way to support the cable's weight separately from the electrical connector. Preserve this approach; inspect the grip, attachment hardware, jacket, and installed load path before reuse. The photo does not certify their load ratings or installed condition. |
| **Good: pigtail length** | Owner's assessment, with partial routing/slack visible in photos [3](#photo-3), [8](#photo-8), [9](#photo-9), and [11](#photo-11). | Useful service length lets the connection be reached and handled without working directly against the equipment terminals. Preserve that reach when rebuilding. Measure the actual lengths and check routing, bend radius, and support in the intended installation; no numerical length is inferred from these views. |

### Identification and limits of the evidence

The rotator base carries a stamping that appears to read **CD45 2 SER 1 AUG82**
([photo 1](#photo-1)). The controller rear label identifies **Telex / hy-gain**
and has a partly damaged model line with **H-IV/CD-45-II** visible
([photo 8](#photo-8)). These are identification leads to verify against the
equipment and its manuals, not proof of the exact rotator/controller pairing.

The controller label also shows **120 VAC, 50/60 Hz, 3.0 AMP**. That is a
controller input marking, not an established voltage or current rating for the
rotator cable or proposed replacement connectors.

The connectors called "9-pin Molex" here have **nine housing positions**.
The clear face views show eight populated positions and one apparently vacant
position. Do not treat the vacancy as a missing contact or infer its purpose
without tracing the circuit. Exact manufacturer, connector series, pin
assignments, contact ratings, and interchangeability remain unverified.

No continuity, insulation, contact-retention, voltage-drop, motor, brake, or
position-indication tests accompanied the photographs. Surface dirt, wear, and
discoloration are visible, but do not by themselves establish electrical
failure or its cause. [Photo 6](#photo-6) is motion-blurred;
[photo 12](#photo-12) has no usable equipment detail.

## Captioned photo record

The original filenames are retained for traceability. Select an image to view
its repository copy at full size.

<a id="photo-1"></a>
### Photo 1 - Rotator identification and base casting

[![Rotator base with stamped CD45-family identification and surface wear](images/rotator-as-found-2026-11-29/IMG20261129205643.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205643.jpg)

**`IMG20261129205643.jpg`** - Close-up of the cast rotator base, mounting features,
and identification stamping. Scratches and surface discoloration are visible.
The apparent CD45-family marking is useful for locating the correct service
manual; this exterior view does not show the internal mechanism.

<a id="photo-2"></a>
### Photo 2 - Mixed terminations at the rotator base

[![Rotator-base screw terminals with a mix of insulated lugs and bare conductors](images/rotator-as-found-2026-11-29/IMG20261129205722.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205722.jpg)

**`IMG20261129205722.jpg`** - The key as-found termination photo: ring and spade
connections are mixed with bare-wire connections on the rotator's screw-terminal
strip. Red-insulated crimp terminals and exposed conductor near the upper
connections are visible. This is the priority location for documenting the
pin map and standardizing the attachment method; screw tightness and crimp
quality require physical inspection.

<a id="photo-3"></a>
### Photo 3 - Rotator-side pigtail connector, wire-entry view

[![Rotator-side white connector and individual wires extending beyond the cable jacket](images/rotator-as-found-2026-11-29/IMG20261129205912.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205912.jpg)

**`IMG20261129205912.jpg`** - The rotator-side pigtail ends in a loose white
Molex-style housing. Individual insulated wires run from the jacket to
uncovered connector entries, without a visible sealed backshell. Preserve the
pigtail's useful handling reach while improving protection and jacket support
at the connector; the complete pigtail length is not shown.

<a id="photo-4"></a>
### Photo 4 - Rotator-side connector mating face

[![Three-by-three connector face with eight visible pin contacts and one vacant position](images/rotator-as-found-2026-11-29/IMG20261129205930.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205930.jpg)

**`IMG20261129205930.jpg`** - Face-on view of the rotator-side nine-position
housing, showing eight pin contacts and one apparently vacant cavity. The
unmated contact area is exposed, with no cap shown. The contact arrangement
should be recorded during tracing, not used as a pinout or proof that another
similar-looking plug can be connected safely.

<a id="photo-5"></a>
### Photo 5 - Long-cable connector mating face

[![Socket-contact connector held in front of the coiled gray cable](images/rotator-as-found-2026-11-29/IMG20261129205941.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205941.jpg)

**`IMG20261129205941.jpg`** - A socket-contact housing is held in front of the
long gray cable. Eight contacts and an apparently vacant ninth position are
visible. This is another example of the exposed, uncapped cable-end interface;
contact grip, cleanliness, and retention need inspection beyond a photograph.

<a id="photo-6"></a>
### Photo 6 - Cable-end side view, limited detail

[![Motion-blurred side view of a connector beside the coiled cable](images/rotator-as-found-2026-11-29/IMG20261129205952.jpg)](images/rotator-as-found-2026-11-29/IMG20261129205952.jpg)

**`IMG20261129205952.jpg`** - Motion blur limits this side view of the cable-end
housing and wire breakout. It provides context for the loose connector beside
the cable coil, but cannot support conclusions about individual crimps,
contacts, or latch condition. Retained as part of the complete source set.

<a id="photo-7"></a>
### Photo 7 - Long cable with separate mechanical support

[![Coiled gray cable with a wire-mesh support grip, loop, and snap hook](images/rotator-as-found-2026-11-29/IMG20261129210005.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210005.jpg)

**`IMG20261129210005.jpg`** - The long cable assembly includes a wire-mesh grip
and a support loop with a snap hook: a useful strain-relief arrangement worth
retaining. It offers an attachment point to carry cable weight rather than
loading the plug. Inspect and verify the hardware and attachment before
deployment; the coiled view does not establish installed routing or cable length.

<a id="photo-8"></a>
### Photo 8 - Controller rear panel and identification

[![Controller rear panel showing terminal strip, fuse holder, mains cord, and hy-gain label](images/rotator-as-found-2026-11-29/IMG20261129210041.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210041.jpg)

**`IMG20261129210041.jpg`** - Rear view of the controller records the terminal
strip, pigtail routing, fuse holder, mains-cord entry, and Telex / hy-gain label.
Handwritten color notes are present around the terminals. Preserve these as
as-found evidence, but verify the wiring against the correct manual and
continuity measurements before treating the notes as authoritative.

<a id="photo-9"></a>
### Photo 9 - Controller terminal strip and jacket clamp

[![Controller pigtail jacket clamped to the rear panel beside the wired terminal strip](images/rotator-as-found-2026-11-29/IMG20261129210047.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210047.jpg)

**`IMG20261129210047.jpg`** - Closer view of the controller terminations and a
metal clamp securing the gray cable jacket to the rear panel. Jacket support
is a useful feature to retain alongside the pigtail's service length. The
handwritten color references and visible wire routing aid documentation but
do not establish a verified electrical map.

<a id="photo-10"></a>
### Photo 10 - Controller pigtail connector mating face

[![Controller-side nine-position connector with socket contacts and a vacant corner cavity](images/rotator-as-found-2026-11-29/IMG20261129210057.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210057.jpg)

**`IMG20261129210057.jpg`** - The controller-side socket housing has an open
mating face, eight visible contacts, and an apparently vacant corner position.
No protective cap is shown. This records the controller end of the exposed
connector arrangement, not a demonstration of mating force or a verified
match to the cable-end pin assignments.

<a id="photo-11"></a>
### Photo 11 - Controller pigtail connector, wire-entry view

[![Controller pigtail with exposed individual insulated wires between jacket and connector housing](images/rotator-as-found-2026-11-29/IMG20261129210101.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210101.jpg)

**`IMG20261129210101.jpg`** - Side/rear view of the controller pigtail's white
housing shows individual wires beyond the jacket, with no visible protective
boot or sealed cable entry. The pigtail brings the connection away from the
controller for handling. Retain that reach while supporting the jacket and
protecting the wire-entry area.

<a id="photo-12"></a>
### Photo 12 - Unusable equipment view

[![Blurred frame dominated by clothing and fingers with no assessable rotator detail](images/rotator-as-found-2026-11-29/IMG20261129210104.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210104.jpg)

**`IMG20261129210104.jpg`** - This blurred frame shows clothing and fingers, with
no assessable rotator-system detail. It is retained and captioned for
completeness, but is not used as evidence for any condition finding.

<a id="photo-13"></a>
### Photo 13 - Controller front panel

[![Hy-gain controller front with direction meter, calibration knob, power control, and direction and brake controls](images/rotator-as-found-2026-11-29/IMG20261129210136.jpg)](images/rotator-as-found-2026-11-29/IMG20261129210136.jpg)

**`IMG20261129210136.jpg`** - The front panel records the direction meter,
calibration knob, power control, and clockwise, counterclockwise, and
brake-release controls. Dust and wear are visible. A static view of the meter
and controls does not demonstrate power, calibration, brake action, or
successful rotation.

## Follow-up before Field Day

Complete the repairs and bench verification before deployment; this report
does not mark the system ready for service.

1. Assign this system an equipment ID; confirm the rotator/controller models,
   manuals, pigtail lengths, and full cable length. Record each connector's
   orientation and trace every conductor with power disconnected.
2. Inspect and standardize the rotator-base terminations using
   manufacturer-approved hardware and procedures. Check the controller
   terminations, cable jacket, crimps, and mechanical support at both ends.
3. Replace or protect the exposed connector arrangement only after verifying
   conductor count, pinout, wire size, voltage, and operating/start-current
   requirements. Provide suitable sealing and disconnected-end protection;
   do not assume matching housings imply matching wiring.
4. Preserve useful pigtail lengths and the long-cable support grip. Evaluate
   a supported, accessible connection that addresses the reported two-handed
   handling problem without putting cable weight on contacts or terminals.
5. Test the complete repaired system and spare cables under the appropriate
   manufacturer's procedures. Record findings and results in
   [issue #39](https://github.com/tsayles/field-day-2027/issues/39).

## Image provenance

Source: the supplied `as_found_rotator_images` folder, containing 13 JPEGs.
Original capture metadata records November 29, 2026, from 20:56:43 through
21:01:36; no timezone is asserted. The originals were left unchanged.

Repository copies retain the full frame and aspect ratio, with orientation
applied before resizing. Each has a maximum edge of **2,000 pixels**, encoded
as an optimized progressive JPEG at quality 85. EXIF metadata was removed
from the copies. Total image storage decreased from **182.47 MB to 4.38 MB**
(decimal units). All filenames are preserved; no sharpening, retouching, or
generated visual content was added.
