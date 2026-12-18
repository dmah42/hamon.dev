---
title: "lumpyspace part 9: what the physics costs"
date: 2026-12-11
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

At the end of my [last post](/blog/lumpyspace8/), the rerun's best checkpoint
was a solution with a score that couldn't see the field equations improving or
the supernova fit getting worse. This post covers three changes: a new way of
picking the best checkpoint, more pressure on the field equations from the
start, and checking the physics along the past light cone, where too many
supernovae sent their light through a metric that had not been checked against
physics.

## Picking a checkpoint

A checkpoint is now eligible only if every ray reaches its supernova and the
fit satisfies

$$\chi^2/N \le 1 + 3\sqrt{2/N} \approx 1.103.$$

If the model is right and each supernova's quoted uncertainty is the typical
size of its measurement error, $\chi^2$ for $N$ points has mean $N$ and
standard deviation $\sqrt{2N}$. The bar is three standard deviations above
that mean for the 1701 supernovae.

Eligible checkpoints are ranked by the physics alone:

$$S = \sum_k \ln(1 + r_k),$$

where $r_k$ is each physics condition's violation over its tolerance. A model
that satisfies everything scores exactly 0, one with every term at its
tolerance scores about 3.5, and each term a factor of ten outside adds about
2.3.

## A constant cost for the field equations

Every physics condition in the loss is a constraint under an augmented
Lagrangian: a violation $c$ costs $\lambda c + \tfrac12 w c^2$, where the
multiplier $\lambda$ grows by $wc$ at every check and a scheduler raises the
weight $w$ when the violation stalls. Checks come every 1000 steps.

In part 8's rerun the field equations started at a weight of 0.01 and gave
ground slowly. At its best step the residual still averaged a third of the
local matter term. Two things kept the pressure low. The scheduler raises a
weight only when the violation stalls, and this violation kept falling, slowly,
so the weight was raised only four times in 26,000 steps. And the quadratic
term $\tfrac12 w c^2$ shrinks with the square of the violation, so the closer
the field equations came to holding, the less the loss cared about them.

The first attempt here set the field-equation weight at every check to at
least $100/c^2$, with $c$ a running average of the violation. That holds the
quadratic term at about 50 however small the violation gets, so the pull
towards the field equations stays the same all the way down, and the weight
climbs as the violation falls.

Nothing bounded the multiplier term. Each check added $wc$ to a multiplier that
never shrinks, and as the weight climbed, each addition got bigger. By step
9000 the weight was about 1600, the multiplier about 1400, and the field
equations outweighed the supernovae in the loss.

The optimiser answered by giving up the fit. Between steps 4000 and 9000 the
field-equation violation fell about fivefold, while $\chi^2/N$ went from just
above the gate to about 7 and rays that had reached their supernovae fell
short again. No checkpoint passed the gate. Part 8's rerun made the same trade
after step 48,000.

One run can't say whether some metric fits the supernovae and satisfies the
field equations. Under that pressure, giving up the fit was the cheaper move
from where the optimiser stood.

## Starting the field equations higher

Pressure that grows as the violation falls cost the fit. The other place to
press is the start. At a weight of 0.01, the field-equation violation of about
10 at step 500 cost about 0.5, against a supernova term of about 50, so while
the network was shaping the metric to the supernovae, the field equations
counted for about a hundredth as much. The second attempt changes that one
number: the field equations start at 0.1, which is also the lowest the
scheduler can take them. The same violation then costs about 5, a tenth of the
supernova term. That's small enough that the supernova fit still forms first,
and large enough that the field equations count while it forms. Everything
else matches part 8's rerun: the same code, seed and initialisation.

![Field-equation violation, supernova fit and energy-condition violation with the field equations starting at 0.1 and in part 8's rerun, to step 5560](lumpyspace9_efe_start.png)

By step 2000 the field-equation violation was a third of the rerun's, and the
supernova fit had already reached $\chi^2/N$ below 1, where the rerun was still
at 2. From step 3000 on, the field-equation and energy violations stayed at
about half the rerun's, and the supernova fit was as good or better. The gate
first passed at step 3730.

The run went to step 5560. The field-equation weight stayed at 0.1 throughout,
and its multiplier, which adds $wc$ at every check whether or not the weight
moves, grew to 3.5 by the best checkpoint. That checkpoint, at step 5470,
scores $S = 52.6$ at $\chi^2/N = 0.50$.

So a little more pressure on general relativity early on found a metric that
fits the supernovae at least as well and violates the field equations half as
much. That's one run of each, so I can't say how much of the difference is the
seed and how much the weight, or whether starting at 0.1 avoids the rerun's
late trade, since the run stopped well before it.

## Along the light cone

In part 8's rerun, 466 of the 1532 supernova sources lay outside the box where
the physics is checked. Every physics point was drawn from that box, so the
light from those supernovae spent part of its path in metric that no physics
condition had ever seen. This run also checks the physics along each ray's
path outside the box.

The supernova term already traces every ray, so the trace saves each ray's
path. Every ray that leaves the box contributes its stretch outside; the
stretches are laid end to end by coordinate length, and 500 points sit along
them at even spacing from a random offset each step. A ray gets points in
proportion to how far it travels outside, so one that pokes just past the edge
and one that goes 4 Gpc out aren't weighted alike. Each point is placed on its
ray by cubic Hermite interpolation between the solver's steps, with no gradient
through its position.

The 500 points join the box's 1200 in the field equations and the energy
condition, about 30% of the total, and a step costs about 8% more.

Before the run I expected two things: more steps before the supernovae fit,
and field equations that are harder to satisfy. The run adds the cone points
to the settings above, from scratch.

The fit was slower early, $\chi^2/N = 1.09$ at step 1900 against 0.83
without the cone points, and the gate first passed at step 5350 against 3730.
By step 5000 the two were level, at 0.54 and 0.51. The second expectation
can't be checked this way: the field-equation and energy terms, and the score,
now average over the light cone too, so they don't compare with the run
before.

Coverage stalled just short of complete. From about step 4000 the shortfall
sat at 2–6 $\times 10^{-5}$: at step 3940, 1531 of 1533 rays reached their
sources, and 566 sources lay outside the box.

For a while the run behaved like the one before. The field-equation weight
stayed at 0.1 and the term fell 6–11% per check, from 2.22 at step 6000 to
1.39 at 11,000, fast enough that the scheduler never called it stalled. The
score fell from about 68 to about 50 between steps 8000 and 9000, and the best
checkpoint by step 11,820 scored 48.1.

## Weights that only go up

At step 11,000 the scheduler raised a weight for the first time since the
start: the contraction condition had stalled, and its weight went from 100 to
500. From then on, something was raised at almost every check. Shear, the
energy condition and the gradient term all reached the $10^4$ cap by step
17,000. The field-equation weight went up fivefold at a time, from 0.1 at step
11,000 to the cap at step 41,000, and its multiplier, which grows faster the
higher the weight, went from about 4 to over 11,000 by the end of the run.

The run's best checkpoint is at step 32,610, with $S = 36.6$ and
$\chi^2/N = 0.76$. After that the fit never came back: $\chi^2/N$ reached the
gate by step 35,000 and sat between 2 and 2.5 from step 40,000 to the end of
the run at step 56,660. No step after the best passed the gate.

The field equations kept improving all the while. From the best checkpoint to
the end, the field-equation and energy terms in the score both fell about
tenfold. Shear and the spatial gradients on the CMB slice got worse.

That's the trade the constant-cost attempt made within 5000 steps and part 8's
rerun made after step 48,000: the rising weight on the field equations bought
an improvement in them with the supernova fit. What's left open is whether the
metric was already heading away from the fit at step 32,610, or whether the
rising multipliers and weights pushed it there.

## Holding the multipliers

To find out, we resumed from that best checkpoint, at step 32,610, with every
multiplier and weight held at the value it had there. Nothing else changes:
the same code, schedule and restarts. At that point the energy, shear and
gradient weights were at the $10^4$ cap, and the field equations' at 312.5.

![Field-equation violation, supernova fit and energy-condition violation after step 32,610, with the multipliers and weights rising and with them held](lumpyspace9_rising_vs_held.png)

Both runs spike from step 33,150, where nothing changes: no restart, and no
check that moves the held multipliers. With them held, $\chi^2/N$ reached 17
and was back below 0.7 by step 35,000. I don't know what causes the spike.

After that the two runs part. With the multipliers rising, the fit fell apart
as described above. With them held, it kept improving, to $\chi^2/N$ of about
0.53 by the end, and over a third of the logged steps passed the gate. The
score improved with it, falling from about 38 to 29, while with the
multipliers rising it stayed between about 36 and 41.

The held run's best checkpoint, at step 54,821, scores $S = 29.2$ at
$\chi^2/N = 0.53$, and every physics term is better than at step 32,610. The
field-equation term is about four times smaller, the energy term about fifty
times, and shear and the gradients four to seven times. The contraction term
stayed at zero.

So the collapse came from the multipliers and weights that kept rising after
step 32,610. With them held, the field-equation violation ends at twice the
value it reached with them rising; that difference is what the escalation
bought, and the supernova fit is what it cost.

The held values are wherever the escalation happened to be at the best
checkpoint, and this is one run of each, so holding them is no method on its
own. It does show that the fit and the physics can improve together once the
multipliers and weights stop moving.

## Around the observer

![Expansion rate and lapse against distance from the observer, today, at the best checkpoint with the multipliers and weights held](lumpyspace9_held_radial.png)

At the best checkpoint with the multipliers and weights held, the median
expansion rate today is 1.021 $H_0$ at 0.04 Gpc and at 0.12 Gpc, and 1.011 at
0.42 Gpc. Part 8's rerun had 1.05, 1.06 and 1.08 at the same distances. The
median lapse stays within 0.004 of the observer's out to 0.42 Gpc. The spread
across directions widens with distance.

In this universe the observer expands at about 71 km s⁻¹ Mpc⁻¹, the space
around it out to 0.4 Gpc expands at nearly the same rate, and clocks out there
tick at the observer's rate to within 0.4%. The supernovae's redshift comes
from expansion, and there's no void around the observer. I haven't measured
where its field equations still fail.

## The errors were wrong

Holding the multipliers and weights may be on to something. Underneath it,
though, there's a bigger problem: every run so far has fitted the supernovae
with the wrong errors.

The [Pantheon+ release](https://github.com/PantheonPlusSH0ES/DataRelease)
gives each distance modulus a diagonal error, `MU_SH0ES_ERR_DIAG`, and says not
to fit cosmology with it: fits use the full covariance. We fitted cosmology
with it, in every run. The diagonal error is about $\sqrt2$ larger than the
covariance's diagonal, and it drops the correlations: 127 supernovae appear
more than once, systematics are shared between them, and the absolute magnitude
that every distance modulus carries is known only to $\pm 0.027$ mag. We also
fitted the 113 rows below $z = 0.01$, where the galaxies' own motions dominate
their redshifts, and the 67 Cepheid-calibrated supernovae that anchor the
distance scale, as if they were ordinary points in the Hubble flow. The
release's cosmology fits use neither.

Errors about $\sqrt2$ too large halve every $\chi^2$, before the correlations
are even counted. The gate was built to admit fits within three standard
deviations of $\chi^2/N = 1$. With these errors it admits fits whose
$\chi^2/N$ would be about twice that. So every supernova fit reported in this
series looks about twice as good as it is, and the gate has been too loose to
say whether any checkpoint fits the supernovae well.

## The CMB slice isn't the CMB

Then there's the CMB, which we've been smoothing very carefully in a place
nobody can see.

The three CMB conditions, no shear, no contraction and no spatial gradients,
are checked on the coordinate slice $t = -4$, within 1 Gpc of the observer.
The past light cone crosses that slice at a median redshift of 0.36 in part 8's
rerun, 3 to 12 Gpc from the observer, far outside the points we check. In that
run the slice's shear fraction was below $10^{-7}$, while light reaching the
observer from the slice arrived with redshifts from $-0.4$ to 10.5 across the
sky.

So the slice conditions make one coordinate surface smooth and shear-free,
and say nothing about what an observer sees of the CMB. In the rerun, the
temperature arriving from that surface would vary by order one across the sky.

The conditions encode the conclusion of the almost-EGS theorem: if every
observer sees a nearly isotropic CMB, the universe is nearly Friedmann. That
theorem needs the Copernican principle, and it has known counterexamples
([Nilsson et al. 1999](https://arxiv.org/abs/astro-ph/9904252);
[Räsänen 2009](https://arxiv.org/abs/0903.3013)). So the slice is a prior, and
the CMB our observer sees is an observable. Moving the slice to last
scattering would still assume last scattering is a surface of constant $t$.
The way that assumes no metric is to trace rays from the observer, in every
direction, back to the density at which the CMB was released, and fit the
temperature that arrives.

## Where the loss stands

Of every scheme this series has tried, the earliest failed mostly on bugs
fixed since. What's left is the multipliers. Each grows by $wc$ with
$c = \max(0, f - \epsilon) \ge 0$, so no multiplier ever falls, and the
weights only go up while the tolerances stay out of reach. Part 7's log cost
loses to a penalty like that: a term far from its tolerance is cheap to make
worse, since doubling it costs $\ln 2$.

Holding the multipliers and weights is the one time the fit and the physics
both improved, and the values held were wherever the escalation stopped. The
gate is too loose to judge the fit, because the errors are wrong, and the CMB
conditions constrain a coordinate surface the light never reaches.

The field equations are still a long way from holding. At the best physics of
any run, the field-equation term in the score is 107, where 1 means it holds
to its tolerance.

So the next thing to fix is the multipliers and weights. Holding them worked
once, from wherever the escalation happened to leave them. What they need is a
way to rise while the physics needs pushing and to come back down when they
start costing the fit. The errors and the CMB come after that.
