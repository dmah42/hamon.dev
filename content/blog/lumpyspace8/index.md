---
title: "lumpyspace part 8: a void nobody asked for"
date: 2026-12-04
draft: false
tags:
  [
    "machine learning",
    "neural networks",
    "physics",
    "cosmology",
    "general relativity",
    "jax",
    "siren"
  ]
---

## The field equations get a price

At the end of my [last post](/blog/lumpyspace7/), every condition in the loss
had a Lagrange multiplier and a scheduler behind it except one: the field
equations themselves. They sat on a fixed weight inside the spatial weighting,
where doubling the residual at a point cost about 0.35. Every other price went
up, so that's where the network spent. By the end of that run, the residual
was 24 times the local matter density.

So the field equations become a constraint like the others. At each point where
we check them, the violation is

$$c = \max\left(0,\ \frac{\left\| G^\mu{}_\nu - \kappa T^\mu{}_\nu \right\|_{rms}}{\kappa\rho} - 0.01\right)$$

the root-mean-square residual over its 16 components, measured against the
local matter term, with the selection score's 1% as the tolerance. Its penalty
sits outside the spatial weighting, next to the energy condition's, so its
price reaches the metric. It starts cheap, at a weight of 0.01, to leave the
early exploration free, and the multiplier and the scheduler firm it up from
there. The $\det g_{ij}$ factor from [part 3](/blog/lumpyspace3/) came off the
trained residual as well: with the scale of space fixed at the observer, all it
did was discount early times.

The CMB boundary slice also gets denser: 1000 points per step, the same spatial
density as the rest of the box.

Part 7 ended with a prediction. Dust that satisfies the field equations falls
freely, so with the field equations enforced, the lapse peak at the observer
has to go, and the redshift has to come from expansion or from real lumps of
matter. If the lapse peak survived, I'd got something wrong.

Everything in the next few sections comes from the first run's best
checkpoint, at step 7161.

## It expands

![Loss, residuals and matter density over the run](lumpyspace8_loss.png)

The field equations gave ground slowly. The mean violation was 11.7 at step
1000 and 13.8 at step 3000, then fell to 5.3 by step 5700 and 3.6 by the best
step. As a root-mean-square over the points, the residual is now 5.2 times the
local density, against 24 at the end of part 7. The scheduler raised the
constraint's weight once, to 0.05 at step 2000, and the multiplier did the
rest.

The energy condition came along with it. Its violation fell from 0.64 at step
1000 to 0.013 at the best step, against 0.14 at the end of part 7. The matter
density reached its ceiling, the observed total matter, within the first 150
steps and stayed there. The supernova fit settled at $\chi^2/N = 0.51$.

And then there's the expansion rate.

![Expansion rates, scale factors and shear along the observer's line](lumpyspace8_hubble_shear.png)

The run logs $\Omega_m = \kappa\rho_0 / 3H^2$ at the observer, and with the
density at its ceiling, that gives $H$ directly. It was 2% of 70 km s⁻¹ Mpc⁻¹
at step 1000, 27% at step 3000, 97% at step 5700, and 110% at the best step.

**$H$ at the observer today is 77 km s⁻¹ Mpc⁻¹.**

The supernova distances we train on are calibrated against Cepheids by the
SH0ES team, and they put the local rate at 73. Back in part 6 I planned a
constraint holding $H$ at the observer between 60 and 80. We never added it,
and the model landed inside the band on its own. $\Omega_m$ there is 0.23.

I did not expect that.

## The lapse peak is gone

![Expansion rate and lapse against distance from the observer, today](lumpyspace8_radial.png)

The right-hand panel is the one I'd been dreading. It shows the lapse,
$\ln(N/N_{obs})$, along 64 directions from the observer, today. The dashed line
is the lapse profile that would produce $z = H_0 r$ from clock rates alone. In
every run of part 7, the model followed it.

Not anymore. The median is flat: out to 0.3 Gpc, distant clocks tick at the
observer's rate to within about 0.1%, and the median rises to only +1.2% by
0.6 Gpc.

On average, the redshift now comes from expansion. The prediction held.

## Faster here, slower there

The left-hand panel is the surprise.

In a smooth Friedmann universe, $H$ is the same everywhere at a given time, so
this would be a flat line. Here, the median expansion rate is 1.10 $H_0$ at the
observer, 1.07 at 0.12 Gpc (a supernova at $z = 0.03$), 0.81 at 0.42 Gpc
($z = 0.1$) and about 0.6 at 0.6 Gpc. Along the observer's line, $H$ also
rises with time, levelling off just before today: it was lower in the past
than it is now.

So how does that fit the supernovae without dark energy?

Near us, distance and redshift follow the local expansion rate: $z \approx H d$.
A supernova sitting in a region that expands more slowly has to be further away
to show the same redshift, so it looks fainter than it would in a universe
expanding everywhere at our rate. That extra faintness at large distances is
exactly what the supernovae show, and it's what dark energy was introduced to
explain.

Put plainly: the observer sits in a region expanding at the locally measured
rate, about a quarter faster than regions 0.4 Gpc away at the same moment,
and its clocks tick at the average rate of its surroundings. Distant
supernovae sit in slower-expanding space, and their extra faintness comes from
that.

This is a known idea. It's the "local void" or "Hubble bubble": we live in an
underdense region, which expands faster than the denser universe around it.
Void models built on the Lemaître–Tolman–Bondi solutions, exact
inhomogeneous dust solutions of the field equations, were a serious candidate
for explaining the supernova data without $\Lambda$ through the 2000s.

Nobody told the network about voids. It was given the field equations for dust,
the supernovae, and a relatively smooth early universe, with no assumption of
homogeneity or isotropy at all, and it found one.

## Haven't voids been ruled out?

That was my first reaction. Then I looked at what the constraints assume.

The local-void test I know best is
[Kenworthy, Scolnic & Riess (2019)](https://arxiv.org/abs/1901.08681). With
1295 supernovae from Pantheon, Foundation and the Carnegie Supernova Project,
they found no change in the Hubble constant across $0.023 < z < 0.15$, and
ruled out local underdensities deeper than 20% at 4–5σ. But their analysis is
set in a Friedmann background with linear perturbations:
distances come from the Friedmann expansion of $d_L(z)$ in $H_0$, $q_0$ and
$j_0$, peculiar velocities are corrected with a density field through linear
perturbation theory, and a void is a shift in $H_0$ against that background.

What they test is the shape of the supernova Hubble diagram. The network fits
that same Hubble diagram, supernova by supernova, so it agrees by construction
with whatever shape they found. Their conclusion that there's no void comes
from reading the diagram through a Friedmann universe. In this spacetime, the
faster expansion here is offset along the light cone by the expansion changing
with time, by clock rates and by anisotropy.

That matters because of where the left-hand panel is drawn. It shows the
universe _now_ at every radius. Light from a supernova at $z = 0.1$ left it
around $t \approx 0.6$, so the supernovae see the past light cone, never this
slice. Near the observer the two are close together. Further out, the slice is
increasingly where no data reaches, and only the physics shapes it.

The constraints on Gpc-scale voids have their own assumptions.
[Moss, Zibin & Scott (2011)](https://arxiv.org/abs/1007.3725) combined the CMB,
baryon acoustic oscillations and supernovae, and
[Zhang & Stebbins (2011)](https://arxiv.org/abs/1009.3967) used the kinetic
Sunyaev–Zel'dovich effect. Both assume a spherically symmetric void with us
at or near its centre, embedded in a homogeneous universe. This model's
universe has no centre of symmetry, and the observer isn't at a special point
of it.

The physics behind the kinetic Sunyaev–Zel'dovich argument is general, though.
Distant matter moving relative to the CMB scatters its photons, and in a void
universe it moves a lot. Whether that rules this geometry out is a
calculation in this spacetime. It doesn't follow from the published bounds.

## Why I'm pleased

The maps today show something else that real gravity does.

![Shear, curvature, contraction, spatial weight, expansion and lapse today](lumpyspace8_maps_t1.png)

Look at the shear in the top row and the lapse in the bottom row. In each of the
three planes, the shear peaks where the lapse is lowest. A low lapse is a slow
clock, which marks a potential well. Anisotropic deformation concentrated in
the potential wells is what overdense regions do as they collapse, flattening
into sheets and filaments.

At the CMB boundary, the shear is below $10^{-6}$ everywhere, as the boundary
constraints require.

![The same maps at the CMB boundary, t = −4](lumpyspace8_maps_t-4.png)

So: given general relativity for dust and the supernovae, and no symmetry, the
network converged on the standard way to fit supernova dimming without $\Lambda$,
and the structure inside it behaves like gravitating matter. An unconstrained
method finding known physics is evidence that it finds physics, and not
artefacts of the method.

## What it isn't, yet

That's the good news. Here's what stops me calling it a result about the
universe.

**The field equations don't hold yet.** The residual is 5.2 times the local
density, and the curvature shows it: for dust, the trace of the field equations
gives $R = \kappa\rho$, and $\kappa\rho_0$ is 0.047, but $R$ today reaches 10 to
14. The expansion history shows it too. For dust that obeys the field
equations, falls freely and doesn't rotate, Raychaudhuri's equation gives
$\dot{H} \le -H^2$: the expansion of matter can only slow. Along the observer's
line, $H$ rises almost the whole way, from about 2% of today's value at
$t = -4$. Some of the fit is still leaning on the gap.

**The CMB slice isn't at "last scattering".** The CMB constraints are
imposed at $t = -4$ as if it were the surface of last scattering, and the
coordinates were laid out assuming it sits at $z \approx 1000$. But $H$ there
is about 2% of today's value, and the mean scale factor at the observer only
grows from 0.69 to 1 over the whole history. Traced back from the observer,
light from $t = -4$ arrives with a median redshift of 0.9.

**The expansion isn't isotropic.** Today at the observer, $H_x = 0.23$,
$H_y = 0.29$ and $H_z = 0.25$ in code units, and along its principal axes the
rate runs from 0.215 to 0.305, about 17% either side of the mean. For any
spacetime, the Hubble diagram of nearby sources is
$cz \approx d\,(\theta/3 + \sigma_{ij} n^i n^j)$ at the observer (Kristian &
Sachs, 1966), so that shear would show up as a ±17% quadrupole on the sky. The
low-redshift supernovae, which the network fits direction by direction, would
have to allow it. I haven't checked whether they do.

**Some supernovae dropped out.** The mean shortfall in reached redshift rose
from 0.002 at step 5700 to 0.032 by step 6700: some rays stopped short of their
supernovae. The fit counts an unreached supernova as zero in the $\chi^2$ and
keeps it in the denominator, so 0.51 flatters the fit a little.

**There are still priors.** No symmetry is assumed, but the model does assume
dust as the only matter, the coordinate box and the observer's place in it, a
shear-free and homogeneous universe at $t = -4$, and the network's preference
for smooth functions. That's a lot less than Friedmann, and it needs saying
every time the result does.

**The distances were wrong.** The ray tracer that turns the metric into
supernova distances had two bugs, and they undo most of what's above.

## Two bugs in the ray tracer

Replaying a step whose gradient wasn't finite turned up two bugs in the ray
tracer, both there from the start of the run, and both mine.

Each ray starts at the observer and is integrated back along its path, in
affine parameter $\lambda$, until it reaches its supernova's redshift. The
solver started every ray with a trial step of 1 in $\lambda$. In this geometry
some rays reach their source within 0.17, so those first trial steps landed
beyond the point where the ray diverges. The solver rejected them, but their
non-finite values still reached the gradient. The solver now picks its first
step from the ray equations at the observer.

The second bug was worse. The tracer read each ray's distance and reached
redshift from 50 states saved at fixed spacing, 0.2 apart in $\lambda$, and
interpolated between them. A ray that reached its source inside the first
interval had only the observer's state saved, so it was reported as unreached,
at $z = 0$, after it had already passed its target. Every other ray's distance
was an interpolation between saved states, never the distance at the source
itself. Each ray now stops exactly at its source redshift, found by
root-finding along the ray, or at $t = -5$, past the start of the box's time
range, if it never gets there.

On the model at step 7401, the last the run produced, the old tracer gave
$\chi^2/N = 0.49$ with some rays falling short; the corrected tracer gives 2.74,
with every ray reaching its source. The network had fitted the supernovae
through distances the tracer got wrong, so everything above came from a model
shaped by those distances.

The void was an artefact of the method after all.

So we started again from scratch, with the corrected tracer and otherwise the
same settings.

## The rerun

The rerun ran for 56,660 steps. Everything below comes from its best
checkpoint by selection score, at step 32,812, unless I say otherwise.

![Loss, residuals and matter density over the rerun](lumpyspace8_rerun_loss.png)

Every ray reached its source for most of the run: from about step 5000 to
48,000 the coverage shortfall was zero, with brief lapses. The supernova fit at
the best step is $\chi^2/N = 0.47$, this time with honest distances. The matter
density reached its ceiling, the observed total matter, by step 200 and stayed
there.

The field equations gave ground steadily:

| Step | Mean violation |
| --- | --- |
| 2,000 | 27 |
| 3,000 | 8.5 |
| 10,000 | 2.1 |
| 20,000 | 0.8 |
| 32,812 (best) | 0.32 |

At the best step the residual is, on average, about a third of the local matter
term, against a mean violation of 3.6 at the first run's best step. The
scheduler raised the constraint's weight only four times in the first 26,000
steps, because the violation kept falling; the multiplier did most of the work.

## No void

![Expansion rates, scale factors and shear along the observer's line, in the rerun](lumpyspace8_rerun_hubble_shear.png)

![Expansion rate and lapse against distance from the observer, today, in the rerun](lumpyspace8_rerun_radial.png)

The median expansion rate today is 1.05 $H_0$ at 0.04 Gpc ($z = 0.01$), 1.06
at 0.12 Gpc and 1.08 at 0.42 Gpc ($z = 0.1$): flat, rising gently outward.
There's no faster-expanding region around the observer.

**The void is gone.** With honest distances, the network had no use for it.

The lapse is still flat. Its median stays within $10^{-4}$ of the observer's
out to $z = 0.03$, and is $-1.3 \times 10^{-3}$ at $z = 0.1$. The redshift
comes from expansion, as part 7's prediction requires, and that survived the
bug.

$H$ at the observer is about 1.05 $H_0$, roughly 74 km s⁻¹ Mpc⁻¹. That's what
the low-redshift supernovae require of any model that fits them, so it checks
the fit and tells us nothing new about the universe.

## A universe that stands still, then shears

Along the observer's line, the early universe barely moves. $H$ is about 0.004
in code units, under 2% of today's rate, before $t = -2$, and it climbs to
about $H_0$ only after $t \approx -1$. The mean scale factor goes from 0.70 at
$t = -4$ to 1 today.

The expansion is strongly anisotropic: today $a_y / a_z = 1.34$. The shear
along the observer's line is near zero before $t = -1.5$, peaks at
$\sigma^2 = 0.011$ at $t = 0$, and falls back to near zero today.

![Shear, curvature, contraction, spatial weight, expansion and lapse today, in the rerun](lumpyspace8_rerun_maps_t1.png)

![The same maps at t = 0, in the rerun](lumpyspace8_rerun_maps_t0.png)

![The same maps at the CMB boundary, t = −4, in the rerun](lumpyspace8_rerun_maps_t-4.png)

Across the box, the void's place is taken by a gradient. Today $H/H_0$ runs
from about 0.2–0.4 on the $+x$ side of the box to 1.5–1.95 towards
$(-x, +z)$, with the observer near 1. The lapse runs across the box the same
way, lowest where $H$ is highest. The supernovae see the gradient as direction
dependence: in the radial plot, the 10th–90th percentile band of $H$ opens to
about 0.5–2 $H_0$ by 0.6 Gpc.

The shear is large late in the history. At $t = 0$, $\sigma^2$ reaches 0.025 on
the $-x$ side of the box, where $H$ is 1.1–1.3 $H_0$, so $\sigma/H$ is about
0.5–0.6. Today it sits in blobs of 0.002–0.005, which I read off the maps as
$\sigma/H \approx 0.2$–0.5. At $t = -4$ it's below $10^{-7}$, as the CMB
constraints require. Between the CMB slice and today, nothing in the loss
limits shear except the field equations.

That late growth says where the shear comes from. For homogeneous anisotropic
dust, Bianchi type I, shear decays as $a^{-3}$: it can only fade as the
universe grows. If the field equations held, shear that grows late would have
to be sourced by the tidal field of the inhomogeneities, the electric part of
the Weyl tensor.

In the first run, the shear peaked where the lapse was lowest, in the potential
wells. The rerun's lapse has no wells to compare against: in every plane it's
a slope across the box, lowest at an edge. By eye, the strongest shear in the
$y$–$z$ and $x$–$z$ planes lies along the top edge, near the low-lapse corner,
but in the $x$–$y$ plane both shear peaks sit away from it, one where clocks
run slightly faster than the observer's. That sign of gravitating matter
doesn't carry over.

So the observer sits on a slope in the expansion rate that runs across the
box, expanding at about the locally measured rate, with nearby clocks ticking
at its rate, in a universe that had barely expanded until late in its history.
The supernovae's redshift comes from expansion. How the slope and the late
shear shape their faintness, I haven't measured. What decides the question is
where the field equations fail.

## Where the field equations fail

To see where the residual sits, we binned it by coordinate time at the best
step and split it into its components.

| Coordinate time | Mean violation |
| --- | --- |
| $t < -1$ | 0.10–0.22 |
| $t \approx 0.4$ | 0.64 |
| $t \approx 0.9$ | 1.35 |

**Late on, the expansion outruns the matter.** For dust, the Friedmann
equation needs $3H^2/\kappa\rho = 1$; near today the median is 2.8. The density
is already at its ceiling, so the matter can't drive the expansion the
supernovae need. About 40% of the squared residual there is in the energy
component and about 35% in the time–space components, the momentum equations.

Put plainly, that's the answer to the question this project asks, for now. At
the observer, $H \approx 1.05\,H_0$ with the density at its ceiling gives
$\Omega_m \approx 0.26$: matter supplies about a quarter of $3H^2$. The
standard model gets 0.3 from matter and the rest from $\Lambda$. The rerun fits
the supernovae with an expansion the matter can't drive, and the field-equation
residual carries the part that $\Lambda$ carries in the standard model. So far,
the network hasn't found an alternative to dark energy. It has put the dark
energy into the residual.

Early on, it's the reverse: $3H^2/\kappa\rho \approx 0$ before $t = -2$,
matter with no expansion. That residual is smaller, about 0.2, because the miss
is in one component of sixteen.

GR's energy constraint for the matter says what pays for its expansion:
$\tfrac{2}{3}\theta^2 = 2\kappa\rho + 2\sigma^2 - 2\omega^2 - {}^3R$, plus
whatever residual the field equations leave, with $\theta$, $\sigma$ and
$\omega$ the matter's expansion, shear and vorticity and ${}^3R$ the curvature
of its rest spaces. In the last stretch before today, $0.75 < t < 1$, the matter
supplies 32% of the expansion term and the residual 114%. Shear adds under 1%.
The matter's rotation, at $\omega/H \approx 0.6$, takes away 18%, and
positive spatial curvature 29%. The residual balances the books.

The spatial weight shows where the field equations hold best. $W$ settles at
$\tfrac{1}{2}\ln$ of the local residual, and today it's −4.9 around the
observer, against −0.5 to −1.5 at the edges of the box: the squared residual is
1000–7000 times smaller near the observer. The Ricci scalar agrees. For dust,
the trace of the field equations gives $R = \kappa\rho$, about 0.06 today; $R$
is near that at the centre of the box and reaches 1.4–1.9 in the corners.

## Outside the box

The field equations, the energy condition and the CMB constraints are all
checked at points drawn from the coordinate box: 1 Gpc either side of the
observer in each direction, from $t = -4$ to today. The ray tracer evaluates
the metric wherever a ray goes, and nothing stops a ray at the edge of the box.

So we traced every supernova through the rerun's best model and looked at
where each one ends, measured as the largest of $|x|$, $|y|$ and $|z|$, with
the edge of the box at 1:

| Supernovae | Rays | Typical position | Outside the box |
| --- | --- | --- | --- |
| $z < 0.1$ | 574 | 0.09 | 0 |
| $0.1 \le z < 0.3$ | 466 | 0.67 | 46 |
| $0.3 \le z < 0.5$ | 283 | 1.19 | 211 |
| $z \ge 0.5$ | 210 | about 4 | 209 |

**466 of the supernovae sit outside the box.** For each of them, the metric
its light crosses, and the place where it ends, has never been checked against
the field equations or the energy condition. Out there the metric is whatever
the network extrapolates.

That has been true since the start of the project. The box and its 1 Gpc unit
date from the first week, and the tracer has never stopped a ray at the edge;
the first run in this post had 603 sources outside. I set the box up and
never checked where the rays went. About 30% of every supernova fit so far has
rested on metric that no physics constrained.

What survives is what was measured inside the box, near the observer: the
flat lapse, the expansion rate there, the gradient across the box, and the
residual paying for the expansion. What goes is any claim that the model fits
the farther supernovae with a physical metric.

## What the rerun isn't, yet

**The field equations still don't hold.** At the best step the residual
averages a third of the local matter term, and along the observer's line $H$
still rises, from under 2% of today's value to $H_0$, where Raychaudhuri's
equation lets the expansion of dust only slow.

**The CMB slice is still not at last scattering.** Light from $t = -4$ reaches
the observer with a median redshift of 0.36, nothing like $z \approx 1000$.

**The expansion still isn't isotropic enough.** Along its principal axes, the
expansion rate at the observer runs from 0.232 to 0.257 in code units, about 5%
either side of the mean, against 17% in the first run. That's closer, and
still outside the 2% tolerance I'd planned for the isotropy check from part 6.

**The priors are unchanged** from the first run.

## What's next

The rerun's best step isn't where it ended. After about step 48,000, with the
field-equation weight rising towards its cap (9,766 by the end), the fit gave
way: $\chi^2/N$ rose from 0.58 to 1.64, rays started falling short of their
sources again, and the CMB shear and homogeneity violations rose 4–7×. The
field-equation violation kept falling, to 0.04.

Before that, from about step 32,000 to 48,000, the field-equation and energy
violations fell while $\chi^2/N$ drifted up by about 14%. Both the loss and the
selection score climbed through that stretch. The loss climbs because the
multipliers and weights rise during a run, so loss values at different steps
can't be compared. The score should have caught it. It didn't, because about
98% of it was the CMB shear term, which swung by $\pm 10^6$ from step to step
as the CMB points were redrawn. A threefold fall in the field-equation term
and any change in the supernova fit were invisible to it.

So the checkpoint I've described here was picked by a score that couldn't see
the field equations improving or the supernova fit worsening.

That's what the next run takes on. A checkpoint now has to fit the supernovae
within their statistics, with every ray reaching its source, before the physics
ranks it at all. And the field equations have to be pressed harder from the
start. I tried a radical way of doing that first, which is a story for next
time; the run going now starts them ten times harder than before, at a weight
of 0.1.

Then comes the light cone. The field equations and the energy condition have
to be checked everywhere the supernova light goes: along the past light cone,
at the points the rays actually pass through, out to the farthest source.
Until that lands, the farther supernovae say nothing about whether general
relativity for dust can fit them.

None of this counts until the field equations hold. If this geometry survives
that, the next question is whether it survives the observations that tested void
models, computed in this spacetime and not borrowed from a Friedmann one.

Stay tuned!
