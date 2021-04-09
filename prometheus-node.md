## Prometheus node configuration

[Prometheus](https://prometheus.io/) is an open-source systems monitoring and alerting toolkit.

OpenIPC has prometheus node exporter as a package. The result output can be viewed as a plaintext:

http://192.168.1.10:9100/metrics

Or visualized if you install [proemetheus server and graphana](https://prometheus.io/docs/visualization/grafana/):

[[images/preometheus_node_graphana_example.jpg]]

You can configure the node here

`/etc/config/prometheus-node-exporter-lua`

#### Meta package

https://github.com/ZigFisher/Glutinium/tree/master/prometheus-node-exporter-lua
