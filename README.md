# Task 7 — Monitor System Resources using Netdata

## Steps Performed
1. Installed Docker on Amazon Linux EC2.
2. Opened port 19999 in AWS Security Group.
3. Ran Netdata container:
   ```bash
   docker run -d --name=netdata -p 19999:19999 netdata/netdata

