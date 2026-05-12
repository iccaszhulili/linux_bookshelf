# Virtualization Monitoring

Tools and solutions for monitoring virtual environments.

---

## Prometheus for Virtualization

**Description:** Open-source monitoring and alerting

**Documentation Links:**
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Node Exporter](https://github.com/prometheus/node_exporter)
- [Libvirt Exporter](https://github.com/kumina/libvirt_exporter)
- [VMware Exporter](https://github.com/pryorda/vmware_exporter)

**Topics:** Metrics collection, time-series database, alerting

**Exporters for Virtualization:**
- **libvirt_exporter**: KVM/QEMU metrics
- **vmware_exporter**: VMware vSphere metrics
- **node_exporter**: Host system metrics
- **cAdvisor**: Container metrics

---

## Grafana Dashboards

**Description:** Visualization platform for metrics

**Documentation Links:**
- [Grafana Documentation](https://grafana.com/docs/)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards/)

**Topics:** Dashboards, visualizations, alerting

**Popular Dashboards:**
- KVM/libvirt VM metrics
- Container metrics
- Node/host metrics
- Storage performance
- Network metrics

---

## virt-top

**Description:** Virtual machine monitoring tool (top for VMs)

**Documentation Links:**
- [virt-top Man Page](https://linux.die.net/man/1/virt-top)
- [virt-top Guide](https://people.redhat.com/rjones/virt-top/)

**Topics:** Real-time VM monitoring, CPU usage, memory usage

**Usage:**
```bash
# Basic usage
virt-top

# Sort by CPU
virt-top --sort-cpu

# Show specific domains
virt-top --connect qemu:///system
```

---

## libvirt Monitoring

**Description:** Built-in libvirt monitoring capabilities

**Documentation Links:**
- [libvirt Domain Monitoring](https://libvirt.org/html/libvirt-libvirt-domain.html#virDomainGetInfo)
- [virsh Monitoring Commands](https://libvirt.org/manpages/virsh.html#monitoring-commands)

**virsh Monitoring Commands:**
```bash
# Domain info
virsh dominfo vm1

# CPU stats
virsh cpu-stats vm1

# Memory stats
virsh dommemstat vm1

# Block device stats
virsh domblkstat vm1 vda

# Network interface stats
virsh domifstat vm1 vnet0

# Domain state
virsh domstate vm1

# List all domains with info
virsh list --all --title

# Show schedinfo
virsh schedinfo vm1
```

---

## Collectd

**Description:** System statistics collection daemon

**Documentation Links:**
- [Collectd Documentation](https://collectd.org/documentation.shtml)
- [Collectd Plugins](https://collectd.org/wiki/index.php/Table_of_Plugins)

**Topics:** Metrics collection, plugins, storage backends

**Virtualization Plugins:**
- **libvirt plugin**: VM metrics
- **virt plugin**: Virtual machine statistics
- **cpu plugin**: CPU metrics
- **memory plugin**: Memory metrics
- **disk plugin**: Disk I/O
- **network plugin**: Network statistics

---

## Nagios / Icinga

**Description:** Infrastructure monitoring platforms

**Documentation Links:**
- [Nagios Documentation](https://www.nagios.org/documentation/)
- [Icinga Documentation](https://icinga.com/docs/)
- [check_libvirt Plugin](https://github.com/tobias-urdin/check_libvirt)

**Topics:** Alerting, notifications, availability monitoring

**VM Monitoring Plugins:**
- check_libvirt: Monitor KVM VMs
- check_vmware_api: VMware monitoring
- check_disk: Disk space
- check_cpu: CPU usage

---

## Zabbix

**Description:** Enterprise monitoring solution

**Documentation Links:**
- [Zabbix Documentation](https://www.zabbix.com/documentation/current/)
- [Zabbix Virtualization Monitoring](https://www.zabbix.com/integrations/vmware)

**Topics:** Auto-discovery, VMware monitoring, alerting

**Templates:**
- VMware hypervisor monitoring
- KVM/libvirt monitoring
- Container monitoring

---

## Performance Co-Pilot (PCP)

**Description:** System performance analysis toolkit

**Documentation Links:**
- [PCP Documentation](https://pcp.io/documentation.html)
- [PCP Virtualization Metrics](https://pcp.io/man/man3/pmdakvm.3.html)

**Topics:** Performance metrics, historical analysis

**Virtualization Metrics:**
- KVM performance metrics
- VM CPU, memory, I/O statistics
- Host-level metrics

---

## Netdata

**Description:** Real-time performance monitoring

**Documentation Links:**
- [Netdata Documentation](https://learn.netdata.cloud/)
- [Netdata Collectors](https://learn.netdata.cloud/docs/data-collection)

**Topics:** Real-time dashboards, anomaly detection

**Features:**
- Per-VM metrics
- Container monitoring
- Real-time charts
- Low overhead

---

## OpenStack Telemetry (Ceilometer)

**Description:** OpenStack telemetry and metering

**Documentation Links:**
- [Ceilometer Documentation](https://docs.openstack.org/ceilometer/latest/)
- [Gnocchi Time Series](https://gnocchi.osci.io/)

**Topics:** Usage metering, billing, alerting

---

## Logging and Tracing

### Elastic Stack (ELK)

**Documentation Links:**
- [Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Logstash](https://www.elastic.co/guide/en/logstash/current/index.html)
- [Kibana](https://www.elastic.co/guide/en/kibana/current/index.html)

**Topics:** Log aggregation, searching, visualization

---

### Fluentd

**Documentation Links:**
- [Fluentd Documentation](https://docs.fluentd.org/)

**Topics:** Unified logging layer, log forwarding

---

## virt-manager Statistics

**Description:** GUI monitoring in virt-manager

**Documentation Links:**
- [virt-manager Documentation](https://virt-manager.org/)

**Features:**
- CPU usage graphs
- Memory usage
- Disk I/O
- Network I/O
- Real-time statistics

---

## Cloud-Native Monitoring

### Kubernetes Monitoring

**Documentation Links:**
- [Kubernetes Metrics Server](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics)

**Topics:** Pod metrics, node metrics, cluster monitoring

---

## Best Practices

**Monitoring Strategy:**
- Monitor at multiple levels (host, hypervisor, VM, application)
- Set appropriate alert thresholds
- Track historical trends
- Monitor resource saturation
- Use anomaly detection
- Correlate metrics across layers

**Key Metrics to Monitor:**
- CPU utilization and steal time
- Memory usage and swapping
- Disk I/O and latency
- Network bandwidth and errors
- VM state changes
- Storage capacity
