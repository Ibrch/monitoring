# dependencies
#
You need to install Docker on your Mashine.

Or just follow the Steps:
    - wget -q https://github.com/ibrch/monitoring/  /to download the repository on your machine 
    - chmod +x dependencies.sh / to give the script execution permession
    - ./dependencies.sh / to run the script


# Docker-Compose 
From inside monitoring run
docker compose up -d

Access:
- Prometheus → http://<VM-IP>:9090
- Grafana → http://<VM-IP>:3000
-   defautl Credentials:
        user: admin
        pass: admin

