## COMET: 
* `J1` is the connector that plugs into the pathfinder. There are 34 connections from `J4` to `J1`, and 14 from 
    `J6` to `J1`. This matches the COMET DB schematic, where there are a total of 48 (34+14) output connections from `J4, J6`.
* `IC3` is the FPGA. There are 34 connections from `J4` to `IC3`, and 36 from `J6` to `IC3`.
* After going into COMET DB then going out, there are a total of 48 connections between `J1` and `IC3`. This is the expected value.

## COMET DB
* The number 48 comes from the fact that on COMET DB, there are 60 connections that start with `FPGA_STV`, out of which 12 connections do not go out of the DB, because they are terminated by 2 RJ45 connectors.

## Pathfinder
* There are a total of 144 connections (_supposedly_ 72 pairs of differential connections, which is good) from `COMET_{A,B}_J{1,2}` to `JD10`:

  | connector name | number of connections to `JD10` |
  |---|---|
  | `COMET_A_J1` | 32 |
  | `COMET_A_J2` | 32 |
  | `COMET_B_J1` | 40 |
  | `COMET_B_J2` | 40 |

* Note that on Pathfinder, there are maximally 40 connections between a COMET connector and `JD10`, but there are 48 COMET FPGA connections coming out of each COMET `J1/J2` connector. This is because some of the FPGA signals are intended for SALT readout, thus are not going to the DCB testing slot `JD10`.

## DCB
* There are 156 connections between `J3` and all 6 data GBTxs. So we need to remove 12 connections. In the first filtering stage, I required that for DCB, we only keep compnents that are in nets with `_ELK_` as part of the netname. This correctly reduces the number of connections between `J3` and data GBTxs to 144.