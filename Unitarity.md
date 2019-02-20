* COMET: 
  * `J1` is the connector that plugs into the pathfinder. There are 34 connections from `J4` to `J1`, and 14 from 
    `J6` to `J1`. This matches the COMET DB schematic, where there are a total of 48 (34+14) output connections from `J4, J6`.
  * `IC3` is the FPGA. There are 34 connections from `J4` to `IC3`, and 36 from `J6` to `IC3`.
  * After going into COMET DB then going out, there are a total of 48 connections between `J1` and `IC3`. This is the expected value.

* COMET DB
  * The number 48 comes from the fact that on COMET DB, there are 60 connections that start with `FPGA_STV`, out of which 12 connections do not go out of the DB, because they are terminated by 2 RJ45 connectors.

* Pathfinder
  * There are a total of 145 connections from all 4 COMET connectors to the 11-th DCB slot (`JD10`). This is OK, because total elink number is 72, and 145 > 72.
  * Looking at a single COMET connector `COMET_A_J1`, there are a total of 32 connections to `JD10`. This is weird.