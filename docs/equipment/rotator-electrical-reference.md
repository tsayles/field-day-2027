# Rotator Electrical and Connector Reference

This note gathers the motor, cable, and connector-current information used
while planning the rotator rehabilitation. It is not a substitute for the
manufacturer's instructions or for the rating of the exact installed parts.

## Telex/Hy-Gain CD-45-II manual

[CD-45-II Rotator System Owner's Manual (PDF)](https://www.radiomanual.eu/schemi/ACC_rotator/Hy-gain_CD-45-II_user.pdf),
publication PN 801930-2, dated May 11, 1990. The controller label on the
inspected unit shows **120 VAC, 50/60 Hz, 3.0 A**; the manual's specifications
list the rotator motor as **24 VAC, 2.25 A, split phase**. These refer to
different parts of the system: the controller's AC input and the motor
specification. The manual does not identify a peak/stall motor current or give
an ampacity rating for the installed field cable.

The manual specifies maximum interconnect-cable resistance of **1.0 ohm for
terminal 1** and **2.5 ohms for terminals 3, 4, 5, 6, 7, and 8**. It says the
required cable gauge depends on the distance between controller and rotator.
These resistance limits do not state a cable ampacity; do not infer one from
the motor's 2.25 A specification.

## Existing nine-position Molex-style connector

For the current connector comparison, **assume the legacy plug is Molex
Standard .062-inch, nine-circuit, Series 1625**. This is a working assumption
based on the reported approximately 16 mm housing face and the three-by-three
contact layout. The as-found inspection did not establish a manufacturer part
number or inspect the contact markings.

Mouser's listing for the Molex 03-06-2092 nine-circuit plug housing identifies
it as **Series 1625**, **3.68 mm pitch**, and Standard .062-inch
([product listing](https://www.mouser.com/en/ProductDetail/Molex/03-06-2092)).
Molex Standard .062 product information specifies up to **5 A per circuit
with standard brass terminals**; Mouser repeats that rating on its
[Standard .062 connector-family page](https://www.mouser.com/new/molex/molex-standard-062-connectors/).
That is a family rating, not a confirmed rating for the old contacts or cable:
their exact terminal part numbers, wire gauge, condition, and loading have not
been verified.

The larger Standard .093-inch family has a different **5.03 mm pitch** and
different limits; its ratings vary with the terminal and housing. It is not
the working identification used here
([Molex nine-circuit .093-inch housing](https://www.molex.com/en-us/products/part-detail/03092092)).

## Proposed IP68 SP20/SP21 connectors

"SP20" and "SP21" alone do not identify a manufacturer or an exact connector
variant. Published current values differ by supplier, pin count, contact size,
and part number. For example, one seller's [SP20 panel-connector
listing](https://ampul.eu/en/circular-and-waterproof-connectors/6262-9670-sp20-panel-mount-ip68-waterproof-cable-connector)
lists **25 A** for 2–5-pin versions, **10 A** for 6–7-pin versions, and **5 A**
for 9–14-pin versions. A separate [SP21 series
catalog](https://docs.rs-online.com/ee85/0900766b815dd04f.pdf) lists multiple
contact configurations with ratings ranging from **5 A to 30 A**. These are
published figures for those catalog families, not a rating for a selected
rotator connector.

The proposed connector's applicable current rating remains **unconfirmed**
until its manufacturer, complete part number, pin count, and contacts are
selected and the manufacturer's data sheet is checked for contact rating,
wire-size range, and operating conditions. Do not apply a maximum for one
pin-count option to a different configuration, or treat a per-contact maximum
as an all-contacts-loaded rating without supporting data.

## References

- [Telex/Hy-Gain CD-45-II Owner's Manual, PN 801930-2](https://www.radiomanual.eu/schemi/ACC_rotator/Hy-gain_CD-45-II_user.pdf)
- [Molex 03-06-2092 nine-circuit housing listing](https://www.mouser.com/en/ProductDetail/Molex/03-06-2092)
- [Molex Standard .062 connector-family listing](https://www.mouser.com/new/molex/molex-standard-062-connectors/)
- [Molex 03-09-2092 nine-circuit housing](https://www.molex.com/en-us/products/part-detail/03092092)
- [Example SP20 IP68 family listing](https://ampul.eu/en/circular-and-waterproof-connectors/6262-9670-sp20-panel-mount-ip68-waterproof-cable-connector)
- [Example SP21 family catalog](https://docs.rs-online.com/ee85/0900766b815dd04f.pdf)
