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

## Proposed 9-pin IP68 SP20/SP21 connectors

The comparison here is limited to nine-pin versions. One seller's [SP20
panel-connector listing](https://ampul.eu/en/circular-and-waterproof-connectors/6262-9670-sp20-panel-mount-ip68-waterproof-cable-connector)
lists **5 A** for its 9-14-pin versions, including the nine-pin option. A
[Renhotec SP21 nine-pin datasheet](https://assets.renhotec.com/SP-Series-Connector/SP2112-S9+SP2110-P9.pdf)
for part numbers SP2112-S9 and SP2110-P9 lists a **5 A rated current**. These
are source-specific ratings, not confirmation of the connector selected for
the rotator.

The proposed connector's applicable current rating remains **unconfirmed**
until its manufacturer, complete part number, and contacts are selected and
the manufacturer's data sheet is checked for contact rating, wire-size range,
and operating conditions. Do not assume the listed rating applies to every
contact simultaneously without supporting data.

## References

- [Telex/Hy-Gain CD-45-II Owner's Manual, PN 801930-2](https://www.radiomanual.eu/schemi/ACC_rotator/Hy-gain_CD-45-II_user.pdf)
- [Molex 03-06-2092 nine-circuit housing listing](https://www.mouser.com/en/ProductDetail/Molex/03-06-2092)
- [Molex Standard .062 connector-family listing](https://www.mouser.com/new/molex/molex-standard-062-connectors/)
- [Example nine-pin SP20 IP68 listing](https://ampul.eu/en/circular-and-waterproof-connectors/6262-9670-sp20-panel-mount-ip68-waterproof-cable-connector)
- [Renhotec SP21 nine-pin datasheet, SP2112-S9 and SP2110-P9](https://assets.renhotec.com/SP-Series-Connector/SP2112-S9+SP2110-P9.pdf)
