Monitor System Resources Using NetdaTA

## Objective
Install and use Netdata to visualize system and application performance metrics in real-time.

## Steps Performed
1. Verified Docker installation and ensured it was running.
2. Pulled and ran the Netdata container:
   ```bash
   docker run -d --name netdata \
     -p 19999:19999 \
     --cap-add SYS_PTRACE \
     --security-opt apparmor=unconfined \
     netdata/netdata


Accessed the Netdata dashboard at http://localhost:19999.
