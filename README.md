# SENG 533 Final Report
## Contents
- Terminal logs for the 1 GB runs (low and high duplication), including the full YCSB commands
- Measurement data (CSV)
- Workload configuration files

## Running the 1 GB tests
YCSB 0.17.0, Java 17, from the Windows client:

```
bin\ycsb.bat run mongodb -s -P workloads/<workload> -p recordcount=856000 -p operationcount=100000 -threads <10|50|100|200> -p mongodb.url=mongodb://<server-ip>:27017/<database>
```

- `<workload>`: `workloada` (50/50), `workload90read10update`, `workload10read90update`
- `<database>`: `ycsb_1gb` (low duplication), `ycsb_1gb_highdup` (high)

## Not included
Scripts and commands for [list only what you really can't find] were not saved.
