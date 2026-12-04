# Testing and verification

| Check | Recorded result |
| --- | --- |
| HQ operations | All 11 destinations opened in Firefox. The ten registered module health endpoints responded. Retired workspaces were absent from active navigation, Overview and search. |
| Responsive UI | Firefox verified layout at 1920, 1440, 1280, 768 and 390 pixels. Measured controls intended to align were within one pixel in the focused alignment test. |
| Regression testing | 32 HQ Python tests, four Command Centre tests and four JavaScript suites passed during the runtime security maintenance check. |
| CVSS | Compared 4,096 generated vectors per version against FIRST calculators. The CVSS 4.0 tests also matched 270 MacroVectors and 41,270 scored vectors in the pinned FIRST validation data and rejected 25,028 identifiable invalid vectors. |
| HQ recovery | An isolated restore matched 849 files and passed 26 SQLite integrity checks. The live monitor accepted the matching receipt. |
| PostgreSQL | An isolated restore and post-cutover checks matched all 16 table fingerprints. Authenticated loopback access passed. |
| Monitoring | TLS certificate and endpoint validation passed. Effective permission inspection showed only audit grants. Node, storage and guest observations were fresh. |

These are recorded lab and production acceptance results with sensitive details removed. They are not an independent audit. The optional traffic display and study web application were stopped during the runtime maintenance acceptance. Lab detection findings need a dedicated synthetic fixture and repeatable validation record before publication.
