# Holberton School System Engineering & DevOps

This repository was created for education purpose.

## Table of Contents

### 0. [Web infrastructure design](./web_infrastructure_design) :

    - Simple web stack
        - What is a server
        - What is the role of the domain name
        - DNS record type of www in www.foobar.com
        - Role of the web server
        - Role of the application server
        - Role of the database
        - Communication protocols used between server and user browser
        - Architectural issues (SPOF, maintenance downtime, scaling limits)
    - Distributed web infrastructure
        - Purpose of HAProxy load balancer and redundant servers
        - Round Robin distribution algorithm mechanics
        - Active-Active vs. Active-Passive setups
        - Database Primary-Replica cluster replication mechanics
        - Application read/write differences between Primary and Replica
        - Inherent SPOFs, security issues, and lack of monitoring
    - Secured and monitored web infrastructure
        - Rationale for Firewalls, SSL, and monitoring
        - How firewalls filter network packets
        - Why traffic is served over HTTPS
        - Telemetry collection models (push vs. pull)
        - How to monitor Nginx QPS
        - Issues with LB SSL termination, write bottlenecks, and service co-location
    - Scale up
        - High-availability HAProxy cluster (Active-Passive with Keepalived)
        - Performance and security advantages of splitting Web, Application, and Database layers onto standalone servers