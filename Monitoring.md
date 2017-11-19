- To monitor the system, you can manually access the system and cheking status. See [[Systems Management]]

- Otherwise you can go to grafana dashboard at: [Grafana Dashboard](http://165.227.151.217:3000/dashboard/db/go-core?refresh=5s&orgId=1)

-  Prometheus Server: http://165.227.151.217:9090/

- docker run --name prometheus --net="host" -v /root/prometheus.yml:/etc/prometheus/prometheus.yml -d -p 9090:9090 prom/prometheus