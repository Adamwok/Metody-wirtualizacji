# 1.

bez --ignore-unfixed

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)


z --ignore-unfixed

breach-checker-frontend:prod (alpine 3.24.4)
============================================
Total: 13 (HIGH: 13, CRITICAL: 0)


bez --ignore-unfixed

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 54 (HIGH: 54, CRITICAL: 0)


z --ignore-unfixed

breach-checker-backend:prod (debian 13.8)
=========================================
Total: 1 (HIGH: 1, CRITICAL: 0)

# 2.

wynik docker compose up -f docker-compose.yml up -d --build

[+] up 5/5
 ✔ Image breach-checker-frontend       Built                                                                                                                                                            1.1s
 ✔ Image breach-checker-backend        Built                                                                                                                                                            1.1s
 ✔ Container breach-checker-db-1       Healthy                                                                                                                                                          0.4s
 ✘ Container breach-checker-backend-1  Error dependency backend failed to start                                                                                                                         1.1s
 ✘ Container breach-checker-frontend-1 not started: condition "service_healthy" of service "backend" not met                                                                                            0.2s
dependency failed to start: container breach-checker-backend-1 exited (255)



docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system



docker compose exec backend touch /tmp/test



docker compose exec backend grep CapEff /proc/1/status
CapEff:	0000000000000000
