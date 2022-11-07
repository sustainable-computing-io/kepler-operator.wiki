## Design and spec discussion Kepler Operator v1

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

## Open Questions
- [ ] `kepler-collectd-metric` and `kepler-exported-power` What these components are meant to do ? It seems like they set some configurations. Where does Kepler use these [configs](https://github.com/sustainable-computing-io/kepler-operator/wiki/Kepler-Operator-Design-Discussion#kepler-collected-metric)?

- [ ] Should the Operator for now just expose model weights and and have an option to also enable online training as long as energy metrics are supported (or should the operator just use the model server for exposing the models). If we want to enable online training, how do we intend to store the new models. Should it just be stored as PVs?


