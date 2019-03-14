## COMET -> Pathfinder (Ben, Nitzan)

| COMET FPGA | intermediate | COMET `J4/6` | COMET DB `J4/6` | intermediate | COMET DB `J4/6` | COMET `J4/6` | intermediate | COMET `J1/2` | consistent with mapping file (Y/N) |
|---|---|---|---|---|---|---|---|---|---|
| `IC3A-203` | `STV_DIFFIO_14_P -> FPGA_STVD_14_P` | `J4-16` | `J4-15` | `FPGA_STV_D_14_P -> Cx_PAIR_14_P` | `J4-16` | `J4-15` | `Cx_PAIR_14_P -> CE_PAIR_14_P/CW_PAIR_14_P` | `J1-65/J2-63` | Y |
| `IC3A-196` | `STV_DIFFIO_11_P -> FPGA_STVD_11_P` | `J4-34` | `J4-33` | `FPGA_STV_D_11_P -> Cx_PAIR_11_P` | `J4-34` | `J4-33` | `Cx_PAIR_11_P -> CE_PAIR_11_P/CW_PAIR_11_P` | `J1-47/J2-45` | Y |
| `IC3A-190` | `STV_DIFFIO_9_P -> FPGA_STVD_9_P` | `J4-46` | `J4-45` | `FPGA_STV_D_9_P -> Cx_PAIR_9_P` | `J4-46` | `J4-45` | `Cx_PAIR_9_P -> CE_PAIR_9_P/CW_PAIR_9_P` | `J1-35/J2-33` | Y |
| `IC3A-183` | `STV_DIFFIO_6_N -> FPGA_STVD_6_N` | `J4-62` | `J4-61` | `FPGA_STV_D_6_N -> Cx_PAIR_6_N` | `J4-62` | `J4-61` | `Cx_PAIR_6_N -> CE_PAIR_6_N/CW_PAIR_6_N` | `J1-19/J2-17` | Y |
| `IC3B-174` | `STV_DIFFIO_1_N -> FPGA_STVD_1_N` | `J4-86` | `J4-85` | `FPGA_STV_D_1_N -> Cx_PAIR_1_N` | `J4-86` | `J4-85` | `Cx_PAIR_1_N -> CE_PAIR_1_N/CW_PAIR_1_N` | `J1-20/J2-18` | Y |
| `IC3B-165` | `STV_DIFFIO_20_N -> FPGA_STVD_20_N` | `J6-82` | `J6-81` | `FPGA_STV_D_20_P -> Cx_PAIR_20_P` | `J6-100` | `J6-99` | `Cx_PAIR_20_P -> CE_PAIR_20_P/CW_PAIR_20_P` | `J1-98/J2-96` | Y |
| `IC3E-87` | `STVDIFFIO_22_P -> FPGA_STVD_22_P` | `J6-50` | `J6-49` | `FPGA_STV_D_22_N -> CX_Pair_22_N` | `J6-68` | `J6-67` | `CX_Pair_22_N -> CW_Pair_22_N/CE_Pair_22_N` | `J2-82/J1-84` | Y |
| `IC3D-116` | `STV_DIFF_IO_27_N -> FPGA_STV_D_27_N` | `J6-25` | `J6-26` | `FPGA_STV_D_27_N -> FPGA_RJ45_27_N` | N/A | N/A | N/A | N/A | N/A |
| `IC3H-5` | `STV_DIFFIO_16_P -> FPGA_STVD_16_P` | `J4-4` | `J4-3` | `FPGA_STV_D_16_P -> Cx_PAIR_16_P` | `J4-4` | `J4-3` | `CX_Pair_16_P -> CE_Pair_16_P/CW_Pair_16_P` | `J1-77/J2-93` | Y |
| `IC3E-98` | `STV_DIFFIO_26_P -> FPGA_STVD_26_P` | `J6-26` | `J6-25` | `FPGA_STVD_26_P -> FPGA_RJ45_26_P` | N/A | N/A | N/A | N/A | N/A |
| `IC3E-90` | `STV_DIFFIO_23_N -> FPGA_STVD_23_N` | `J6-46` | `J6-45` | `FPGA_STVD_23_P -> Cx_PAIR_23_P` | `J6-64` | `J6-63` | `Cx_PAIR_23_P -> CW_PAIR_23_P/CE_PAIR_23_P` | `J2-78/J1-80` | Y |
| `IC3H-5` | `STV_DIFFIO_16_P -> FPGA_STVD_16_P` | `J4-4` | `J4-3` | `FPGA_STVD_16_P -> Cx_PAIR_16_P` | `J4-4` | `J4-3` | `Cx_Pair_16_P -> CW_Pair_16_P/CE_Pair_16_P` | `J2-75/J1-77` | Y |

## Pathfinder -> DCB (Jorge, Raymond)


| COMET A/B Pin | COMET -> Pathfinder | (Location) DCB Pin | DCB -> GBTX | GBTX | consistent with mapping file (Y/N) |
|---|---|---|---|---|---|
| `A-J2-77 ` | ` CW_PAIR_16_N -> CWP16_N ` | `(JD10F-F38) DC1_ELK_CH10_P ` | `GBTX_ELK_CH10_P` | `U2_IC2A-P17` | Y |
| `B-J2-63 ` | ` CW_PAIR_14_P -> CWP14_P ` | `(JD10A-A24) DC3_ELK_CH1_P ` | `GBTX_ELK_CH1_P` | `U4_IC2A-V7` | Y |
| `B-J2-15 ` | ` CW_PAIR_6_P -> CWP6_P ` | `(JD10B-B6) DC5_ELK_CH2_P ` | `GBTX_ELK_CH2_P` | `U6_IC2A-A15` | Y |
| `A-J1-95 ` | ` CE_PAIR_19_P -> CEP19_P ` | `(JD10E-E47) DC0_ELK_CH9_N` | `GBTX_ELK_CH9_N` | `U1_IC2-E11` | Y |
| `B-J1-84 ` | ` CE_PAIR_22_N -> CEP22_N ` | `(JD10D-D26) DC3_ELK_CH7_P` | `GBTX_ELK_CH7_P` | `U3_IC2A-F7` | Y |

Raymond's Temporary Pathfinder --> DCB Mapping File: https://docs.google.com/document/d/1UEeXxjwVv9Kt5sN-6gMwhJ272XXrEOHfnx0d6_EMg5g/edit?usp=sharing