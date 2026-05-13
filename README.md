# Karsa

Karsa is a Linux runtime observability and anomaly analysis toolkit powered by eBPF.

## Features

- Runtime process tracing
- Behavioral scoring
- Process lineage awareness
- Structured telemetry logging
- Suspicious activity classification

## Run

sudo bpftrace tracer.bt | tee logs/karsa-events.log

## Example Output

{"severity":"HIGH","pid":22985,"ppid":17328,"parent":"bash","target":"suspicious-test.xyz","score":8}
