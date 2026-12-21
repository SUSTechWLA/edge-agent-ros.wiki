# Language-Driven Embodied Autonomy for Long-Horizon Complex Tasks in Open-World Environments

[Searchable PDF, 18 pages](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [LaTeX](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/thesis/trek-09/manuscript/Manuscript.tex) · [Public study archive](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.zip) · [中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)

**Trek · Wiki 09 · Research manuscript · 20 December 2026**

[Subsequent mission study](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/docs/README.en.md#how-trek-chooses-what-to-deliver) · [Offline replay](https://github.com/SUSTechWLA/edge-agent-ros/blob/main/research/trek-194/README.md). These synthetic trials are separate from the Wiki 09 manuscript.

## Abstract

A robot sent to inspect every asset may learn about a new category en route, discover an excluded asset much later, and miss a change behind it. We study how a language-driven system can deliver a complex order when the set of required effects evolves during execution. Our controller combines predicates over future discoveries, dependencies among actions, and location-specific invalidation of evidence. Under explicit observation assumptions, we characterize when the current inventory supports a report at a specified time. On 32 generated graphs with three changes to visited locations, targeted and exhaustive reinspection each delivered all 32 orders, using 4,216 and 8,478 moves, respectively. Ignoring notifications delivered six. When notifications silently failed, targeted reinspection also delivered six. A separate experiment fixed the change schedule before departure on 64 new graphs and reproduced the direction of both effects. We also evaluate composition on four public floor plans, retrieval from independently worded human route instructions, two native robot-use agent loops, and contact simulation. Completing every action in the wrong order, or reaching the right endpoint by the wrong route, can conceal failure. The experiments establish conditional capabilities in simulation and expose the need for independent evidence of environmental change.

## Reading the paper

The pages below reproduce the PDF in order, including all seven tables, four figures and 76 references. Use the PDF for text search and selection. The [research implementation](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/research/trek-09/README.md) runs separately from the public robot runtime. The [field study](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Field-Study) is a proposed protocol. The reported outcomes are from simulation or offline evaluation.

## Page 1

[[/images/trek09/en-01.png|alt=Trek research manuscript, page 1 of 18]]

## Page 2

[[/images/trek09/en-02.png|alt=Trek research manuscript, page 2 of 18]]

## Page 3

[[/images/trek09/en-03.png|alt=Trek research manuscript, page 3 of 18]]

## Page 4

[[/images/trek09/en-04.png|alt=Trek research manuscript, page 4 of 18]]

## Page 5

[[/images/trek09/en-05.png|alt=Trek research manuscript, page 5 of 18]]

## Page 6

[[/images/trek09/en-06.png|alt=Trek research manuscript, page 6 of 18]]

## Page 7

[[/images/trek09/en-07.png|alt=Trek research manuscript, page 7 of 18]]

## Page 8

[[/images/trek09/en-08.png|alt=Trek research manuscript, page 8 of 18]]

## Page 9

[[/images/trek09/en-09.png|alt=Trek research manuscript, page 9 of 18]]

## Page 10

[[/images/trek09/en-10.png|alt=Trek research manuscript, page 10 of 18]]

## Page 11

[[/images/trek09/en-11.png|alt=Trek research manuscript, page 11 of 18]]

## Page 12

[[/images/trek09/en-12.png|alt=Trek research manuscript, page 12 of 18]]

## Page 13

[[/images/trek09/en-13.png|alt=Trek research manuscript, page 13 of 18]]

## Page 14

[[/images/trek09/en-14.png|alt=Trek research manuscript, page 14 of 18]]

## Page 15

[[/images/trek09/en-15.png|alt=Trek research manuscript, page 15 of 18]]

## Page 16

[[/images/trek09/en-16.png|alt=Trek research manuscript, page 16 of 18]]

## Page 17

[[/images/trek09/en-17.png|alt=Trek research manuscript, page 17 of 18]]

## Page 18

[[/images/trek09/en-18.png|alt=Trek research manuscript, page 18 of 18]]

[Download PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki09.pdf) · [Experimental evidence](https://github.com/SUSTechWLA/edge-agent-ros/blob/b00a24ede2a202b078b783ba79d62c3e5eb35b21/docs/testing/tro-overview.md) · [Versions](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-Versions)
