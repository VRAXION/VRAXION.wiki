# VRAXION Inventions and Candidate Primitives

This page tracks project-native mechanisms that are more than one-off run
artifacts, but are not automatically release-ready until their gates pass.

## Angle-Knob / Voltage-Divider Neuron

```text
Status:
  candidate primitive

Born:
  2026-05-03, D32-D32C

Idea:
  incoming signals turn a discrete wheel;
  outgoing edges receive voltage by angular closeness.
```

### Mechanism

```text
input_edges:
  exists 0/1
  polarity -1/+1
  vote_angle uint8
  strength small discrete value

neuron:
  bias_angle uint8
  bias_strength small discrete value
  aperture / curve

output_edges:
  preferred_angle uint8
  polarity -1/+1
  weight small discrete value
```

The primitive is not a scalar activation replacement in its current evidence
state. It is best understood as a sparse directional gate:

```text
not:
  universal C19/ReLU/Swish replacement

yes:
  route / lane / worker selection primitive
```

### Evidence

```text
D32:
  D32_VOLTAGE_KNOB_PRIMITIVE_PASS
  voltage divider solved mux/lane/op routing microtasks without leak

D32B:
  D32B_ANGLE_KNOB_ACTIVATION_PASS
  uint8 angle version beat scalar broadcast activations on route-style tasks

D32C:
  D32C_ANGLE_KNOB_ROUTING_ONLY
  angle-knob won routing, but not scalar/logic/state groups
```

### Planned Use

The next intended use is **D33 B64 C-router with angle-knob lanes**:

```text
bytes
  -> A-block
  -> B64
  -> C-router using angle-knob lane gates
  -> LANG / ALU / MEM / TRANSFORM / UNKNOWN
```

Acceptance target for D33:

```text
route accuracy >= existing C-router
inactive lane leak == 0
smaller or equal size than hard-router/content-router baseline
random/shuffled angle controls fail
```

### Do Not Use Yet For

```text
global activation replacement
state memory update
scalar regression
production recurrent core
```

Those uses require stronger evidence than D32C provided.
