# Web Infrastructure Design

- **[0. Simple web stack](./0-simple_web_stack)**

  - Design a one-server web infrastructure hosting a website reachable via www.foobar.com (IP: 8.8.8.8) using Nginx, an application server, codebase, and MySQL.
  - Questions:
    - What is a server?
    - What is the role of the domain name?
    - What type of DNS record www is in www.foobar.com?
    - What is the role of the web server?
    - What is the role of the application server?
    - What is the role of the database?
    - What is the server using to communicate with the computer of the user requesting the website?
    - What are the issues with this infrastructure (SPOF, downtime, scaling limits)?

- **[1. Distributed web infrastructure](./1-distributed_web_infrastructure)**

  - Design a three-server web infrastructure featuring a load balancer (HAProxy), redundancy, and a database cluster.
  - Questions:
    - Why are we adding HAProxy, Server 3, and database replication?
    - What distribution algorithm is the load balancer configured with and how does it work?
    - Is the load-balancer enabling an Active-Active or Active-Passive setup? What is the difference?
    - How does a database Primary-Replica cluster work?
    - What is the difference between the Primary node and the Replica node in regard to the application?
    - What are the issues with this infrastructure (SPOFs, no firewall, no HTTPS, no monitoring)?

- **[2. Secured and monitored web infrastructure](./2-secured_and_monitored_web_infrastructure)**

  - Design a secured and monitored three-server web infrastructure serving encrypted traffic and hosting firewalls and log monitoring agents.
  - Questions:
    - Why are we adding firewalls, SSL, and monitoring clients?
    - What are firewalls for?
    - Why is traffic served over HTTPS?
    - What is monitoring used for and how does it collect data?
    - How do you monitor web server QPS?
    - What are the issues with this infrastructure (SSL termination at LB level, write database bottleneck, multi-service co-location)?

- **[3. Scale up](./3-scale_up)**

  - Design a horizontally scaled, multi-tier web infrastructure featuring a high-availability load balancer cluster and dedicated standalone server layers for the Web, Application, and Database components.
  - Questions:
    - Why are we adding a second load balancer configured as a cluster?
    - Why are we splitting components (web server, application server, database) onto their own dedicated servers?
