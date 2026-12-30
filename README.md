# Seven colors suffice for star edge coloring of subcubic multigraphs

## Original statement

Every finite loopless multigraph of maximum degree at most three admits a proper edge coloring with at most seven colors in which every four-edge path and every four-cycle uses at least three colors.

## Source or original work

Dvořák, Mohar and Šámal prove the seven-color bound in Theorem 5.1 despite the question mark in the Garden. The coloring convention follows the independent definition by @datdzrgb with a larger palette.

## Definitions and assumptions

A star edge coloring is proper and forbids bichromatic four-edge paths and four-cycles. Parallel edges count separately. Paths have distinct vertices and cycles have no repeated vertex apart from closure.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Star chromatic index of cubic graphs

https://www.openproblemgarden.org/op/star_chromatic_index_of_cubic_graphs

Paper 6b288bed6794c3ebf5319285 / 6 / root

SHA-256: 23e23b630283800c0b08087437f3789d04e09166bc3708aa6e36e3940b0cbc15

Open Problem Garden 37271, discussion paragraph 2, first sentence, seven colors

Dvořák, Mohar, and Šámal [DMS] show that every (sub)cubic graph $ G $, satisfies $ \chi_s'(G) \le 7 $?
