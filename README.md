# CET322 Course Notice Board

## Stage 4: Hybrid Architecture (VM + Containers + Kubernetes)

```text
[ User Browser (http://localhost:8080) ]
                   |
                   v
+----------------------------------------------------------+
|  Minikube Kubernetes Cluster (Stage 3)                   |
|                                                          |
|   [ Service: notice-board-service (Load Balancer) ]      |
|             |                        |                   |
|             v                        v                   |
|   +-------------------+    +-------------------+         |
|   | Pod 1 (Replica)   |    | Pod 2 (Replica)   |         |
|   | Container Image:  |    | Container Image:  |         |
|   | notice-board:v1   |    | notice-board:v1   |         |
|   | (Stage 2)         |    | (Stage 2)         |         |
|   +---------+---------+    +---------+---------+         |
|             +-----------+------------+                   |
|                         | ConfigMap (DB_HOST) + Secret   |
+-------------------------+--------------------------------+
                          | TCP/IP (192.168.56.101:3306)
                          v
+----------------------------------------------------------+
|  VirtualBox VM: cloud-server-01 (Stage 1)                |
|                                                          |
|   [ MySQL Database: notice_board_db ]                    |
+----------------------------------------------------------+
