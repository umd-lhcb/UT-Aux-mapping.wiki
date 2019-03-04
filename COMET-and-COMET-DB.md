## COMET
* On COMET, `IC3_{1,2}` are two doubly-degenerate FPGAs, and they are connected to `J{4,6}_{1,2}` accordingly. `J{4,6}_1` are then connected to `J1`, `J{4,6}_2` to `J2`. It seems that `J1` and `J2` are not really equivalent after all.

* COMET and COMET DB have special resistors `RNXX`. These resistors have 8 legs, instead of 2. However, they can be break into 4 equivalent resistors, thus making the existing net hopper usable.

* COMET has 6 pairs of special differential pairs. With default net hopper setting, each of the positive and negative pairs are connected. We list them below:

  | FPGA pin (`IC3`) | connector pin (`J4` or `J6`) |
  |---|---|
  | `IC3-112` | `J6-11` |
  | `IC3-113` | `J6-17` |
  | `IC3-114` | `J6-13` |
  | `IC3-115` | `J6-19` |
  | `IC3-116` | `J6-25` |
  | `IC3-117` | `J6-27` |
  | `IC3-159` | `J6-68` |
  | `IC3-160` | `J6-70` |
  | `IC3-161` | `J6-74` |
  | `IC3-163` | `J6-76` |
  | `IC3-164` | `J6-80` |
  | `IC3-165` | `J6-82` |

  These 6 pairs of differential lines are terminated by a R-C. By default, net hopper assumes capacitors to be wires. In this case, capacitors are assumed to be open to avoid connecting these differential lines together

  However, if we don't hop through capacitors, there's no direct connection between FPGA and `J4, 6`. In the end, these special cases are removed first (so that bijections can be created), then manually added back.

* On COMET, `J1` and `J2` pins have the following relation: `J2 pin x` <-> `J1 pin x+2`.

* On COMET, `J4` and `J6` odd `pin x` <-> COMET DB `pin x+1`, even `pin x+1` <-> COMET DB `pin x`.

## COMET DB
* COMET DB has weird differential connection pattern that connects basically every pin to `GND`, if we hop through capacitors. This useless net can be removed by requiring node `(J4, 5)` not in list.

* For COMET DB, even if we treat capacitors as open circuit, the net hopper still managed to connect most of `J4` and `J6` pins (both positive and negative legs) all together (all effectively in `DIFF_TERM_STV`). We need to exclude the following `RN` resistors in net hopping:
  ```
  RN5, RN6, RN9, RN12, RN15, RN18, RN21, RN24, RN27, RN39, RN30, RN33, RN36
  ```
  The following regular expression in Python would exclude `RN5, RN6, RN9`:
  ```
  r'^RN((?!5$|6$|9$)\d+)$'
  ```