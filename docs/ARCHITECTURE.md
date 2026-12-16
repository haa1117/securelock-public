# Architecture

Flutter screens sit on a small set of security services, with native Android components for locking.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["App lock"]
        N0_1["Vault"]
        N0_2["Recovery"]
        N0_3["Settings"]
    end
    subgraph L1["App services"]
        N1_0["Lock guard"]
        N1_1["Credential store"]
        N1_2["Media import"]
    end
    subgraph L2["Android"]
        N2_0["Lock service"]
        N2_1["Boot receiver"]
        N2_2["Biometrics"]
    end
    subgraph L3["Cloud"]
        N3_0["Firebase"]
        N3_1["Crash reporting"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

## Layers

| Layer | Parts |
|---|---|
| Screens | App lock, Vault, Recovery, Settings |
| App services | Lock guard, Credential store, Media import |
| Android | Lock service, Boot receiver, Biometrics |
| Cloud | Firebase, Crash reporting |

## Main flow

1. The user chooses apps to lock and sets a PIN or pattern.
2. The native service watches for a locked app coming to the front.
3. The unlock screen checks the entry against the stored hash, or uses the fingerprint sensor.
4. The lock guard locks the app again according to the chosen timing.

The labels here are conceptual. They do not reproduce production identifiers.
