# Nonlinear PGD-DEIM Field-Circuit Coupled MQS Solver

This folder contains a DEIM variant of the nonlinear PGD solver for
`D:\MQS_nonlinear_circuitfieldcoupled`.

## Strategy

The PGD structure is unchanged:

```text
X(t) = [A(t); I(t)]
X(t) ~= sum_m Y_m G_m(t),  Y_m = [F_m; q_m]
```

The nonlinear update is still performed only in the fixed-time space subproblem:

```text
fixed G -> solve Y and update nonlinear mu(B)
fixed Y -> solve G with the frozen material state
outer loop -> PGD truncation check
```

The difference is that the space subproblem updates the nonlinear core
permeability with DEIM:

1. Build a POD basis for core reluctivity `nu(B)=1/(mu0*mu_r(B))` snapshots from
   `D:\MQS_nonlinear_circuitfieldcoupled\Av.npy`.
2. Select DEIM core elements by greedy interpolation.
3. During the space nonlinear iteration, compute `B` and `nu(B)` only on
   the selected DEIM elements.
4. Reconstruct the full core reluctivity field from the DEIM basis.

The DEIM target is reluctivity, not relative permeability, because reluctivity
is the quantity that enters the magnetic stiffness matrix linearly.

The default DEIM rank is `80`; change it with `--deim-rank`.

## Run

```powershell
cd D:\MQS_nonlinear_PGDDEIM_circuitfieldcoupled
python -u .\nonlinear_pgd_deim_circuit_field_coupled.py
```

Quick smoke test:

```powershell
python -u .\nonlinear_pgd_deim_circuit_field_coupled.py --max-modes 1 --pgd-max-inner 2 --nonlinear-max-iter 2 --deim-rank 20
```

## Outputs

- `Av_pgd.npy`: magnetic vector potential.
- `Fx_pgd.npy`: nodal magnetic flux density magnitude.
- `Ic_pgd.npy`: winding current-density display array.
- `Ic_loop_pgd.npy`: two coupled loop currents.
- `Mu_core_pgd.npy`: min/mean/max nonlinear core relative permeability per time step.
- `PGD_mode_info.npy`: mode diagnostics.
- `DEIM_sampled_core_elements.npy`: selected DEIM core element indices.
- `nonlinear_pgd_modes.npz`: separated modes `Y`, `G`, and `time`.
- `nonlinear_pgd_flux_step_50_0p005s.png`: `|B|` at `t=0.005 s`.
- `nonlinear_pgd_flux_step_100_0p010s.png`: `|B|` at `t=0.01 s`.
- `nonlinear_pgd_flux_node_5209.png`: `|B|` history at node `5209`.
