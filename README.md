# freebird.semantic-integrations.f-05-01

Module release **1.3.0** (tag `v1.3.0`).

This repository is the home for all versions of this module.
Track issues across versions at https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01/issues.

## Content

From v1.1.0 this module carries the ECB content for its report: the module that the BIRD release
`REL_RD20260301_CT202610291646` (FINREP 4.3, SM Cubes 2.0) generated, which `freebird.workspace.finrep-all`
pins. It was published until now as [`freebird.semantic-integrations.f-05-01-ecb`](https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01-ecb) v1.0.0 (commit `9e51bbfb80cdc7e504cea83dbc7f794d6d9f08b4`), now archived.
Every artefact is byte-identical to that commit; only the module's own name and the names of renamed
dependencies changed.

Versions up to v1.0.0 carry this module's earlier content, from the eil67 line.
Only `freebird.report-release.corep_finrep`, now archived, pinned them. Its 13 EBA mapping_to_cube assignments for F 05.01, which the BirdBench demo also pinned, are published unchanged in freebird.semantic-integration-extensions.f-05-01 v1.0.0.

## Dependencies

| Module | Version | Commit |
| --- | --- | --- |
| [`freebird.non-reference-definitions.finrep`](https://github.com/FreeBIRDHub/freebird.non-reference-definitions.finrep) | `v1.3.0` | `54f17d873d78` |
| [`freebird.reference-definitions.shared`](https://github.com/FreeBIRDHub/freebird.reference-definitions.shared) | `v1.3.0` | `7dff279229ec` |
| [`freebird.semantic-integrations.shared`](https://github.com/FreeBIRDHub/freebird.semantic-integrations.shared) | `v1.3.0` | `68663eaaaae8` |

## Import

Import this repository at tag `v1.3.0` with SMCubes Studio's GitHub workspace import.
The root manifest selects this module and its immediate dependencies; Studio resolves the rest recursively.
Artefact paths in `module.json` are relative to this repository root.
