# Circuit Topology Reference

## Common Source Stage
- Topology: NMOS/PMOS with drain load
- Small-signal gain: Av = -gm * Rout
- Dominant pole: ωp1 = 1/(Rout * Cout)
- Zero (if source degeneration Rs): ωz = gm/Cgs
- SPICE template:
  M1 Vout Vin GND GND NMOS W=10u L=180n
  RD VDD Vout 10k
  ...

## Cascode Stage
...

## Composite: CS + Source Follower (buffer output)
- Use case: drive low-impedance loads
- Pole interaction: ...