- To monitor the system, you can manually access the system and cheking status. See [[Systems Management]]

- Otherwise you can go to grafana dashboard at: [Grafana Dashboard](http://207.154.213.133:3000/dashboard/db/go-core?orgId=1&from=1509645000170&to=1509646800171)

-  Prometheus Server: http://207.154.213.133/

- docker run --name prometheus --net="host" -v /root/prometheus.yml:/etc/prometheus/prometheus.yml -d -p 9090:9090 prom/prometheus