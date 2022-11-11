In standard way, we have an ingress like this:

```mermaid
graph TD;
    subgraph Ingress
    I[Ingress];
    end
    subgraph Application
    S[Service];
    P[Pod];
    end
    I --> S
    S --> P
```

To do a blue-green switch, we will have something like
```mermaid
graph TD;
    U1[blue.app.camptocamp.com]
    U2[green.app.camptocamp.com]
    U[app.com]
    subgraph Ingress blue
    I1[Ingress];
    end
    subgraph Ingress green
    I2[Ingress];
    end
    subgraph Ingress main
    I[Ingress];
    S[Service];
    end
    subgraph Application blue
    S1[Service];
    P1[Pod];
    end
    subgraph Application green
    S2[Service];
    P2[Pod];
    end

    U1 --> I1
    I1 --> S1
    S1 --> P1
    U2 --> I2
    I2 --> S2
    S2 --> P2
    U --> I
    I --> S
    S -.-> P1
    S -.-> P2
```