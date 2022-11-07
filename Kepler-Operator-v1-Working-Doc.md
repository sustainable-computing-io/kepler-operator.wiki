# This doc covers the design and spec discussion for the ongoing Kepler Operator v1

Following the existing discussion [here](https://github.com/sustainable-computing-io/kepler-operator/wiki/Kepler-Operator-Design-Discussion) 

## CR and Controllers:

The proposed CRs

```mermaid
      flowchart TD;
     machine-config
     kepler-system
     kepler-collected-metric
     kepler-exported-power
``` 

- Instead of using `integrated-operator-install` to install `prometheus` and `grafana` via the operator, it should be left upon the user to set up the monitoring stack.

- Each components should be represented as a separate CR and managed by a separate controller

###  `kepler-system`
```yaml
apiVersion: sustainability-computing-io/v1aplha1
kind: Kepler
metadata:
 name: kepler-system
 namespace: kepler-system
spec:
 scape-interval:
 daemon:
   exporter:
     image:
     port: (default: 9102)
   estimator-sidecar:
     enabled: (default: false)
     image:
     mnt-path: (default: /tmp)
 model-server:
     enabled: (default: :warning:false)
     storage:
       type: (default: local? , values: local, hostpath, nfs, external (such as via s3))
       path: (default: models)
     sampling-period:
```

