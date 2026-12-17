# WOWII 177 — Leaves, independence and the second-smallest degree

Let $G$ be a finite connected simple graph on at least two vertices. Write $L_s(G)$ for the
maximum number of leaves of a spanning tree and $b(G)$ for the largest order of an induced
bipartite subgraph. We prove

$$
L_s(G)+b(G)\ \ge\ 2\alpha(G)+\sigma(G).
$$

Here $\alpha(G)$ is the independence number. Sort all vertex degrees in nondecreasing order
and take the second entry for $\sigma(G)$. Equal entries count separately.

## Proof

Choose a maximum independent set $A$ and single out one vertex so that every other vertex in
$A$ has degree at least $\sigma(G)$. A second independent set $D$ outside $A$ contributes
$|A|+|D|$ vertices to an induced bipartite subgraph. The proof grows a connected dominating
set while tracking which vertices can remain outside it. Attaching each outside vertex to
just one member of the set makes every such vertex a leaf. The two counts combine to give
the bound.

## Statement and source audit

[`Challenge.lean`](Challenge.lean) states `WrittenOnTheWallII.GraphConjecture177.conjecture177`
as in [formal-conjectures PR #10717](https://github.com/google-deepmind/formal-conjectures/pull/10717) at
[`b3e094ac60945036fda0c4efb41208220dea9fb4`](https://github.com/google-deepmind/formal-conjectures/blob/b3e094ac60945036fda0c4efb41208220dea9fb4/FormalConjectures/WrittenOnTheWallII/GraphConjecture177.lean).
[`Solution.lean`](Solution.lean) proves the same statement via
[`proof177`](WOWII177/Proof.lean). The two modules are built separately.

The source proof is [`WowiiLean/WOWII177.lean`](https://github.com/seryn33/wowii-lean/blob/3f1dd0633dbf216d7aeb21e6657e935a42fbf129/WowiiLean/WOWII177.lean#L479) in
`seryn33/wowii-lean`, revision `3f1dd0633dbf216d7aeb21e6657e935a42fbf129` (Lean 4.34.1).
Its [`audit177` declaration](https://github.com/seryn33/wowii-lean/blob/3f1dd0633dbf216d7aeb21e6657e935a42fbf129/Audit.lean#L13) uses the
[formal-conjectures statement](https://github.com/google-deepmind/formal-conjectures/blob/e7cc25ef7907e85531f9d50f775cf9f341359c46/FormalConjectures/WrittenOnTheWallII/GraphConjecture177.lean) at `e7cc25ef7907e85531f9d50f775cf9f341359c46`.

```lean
theorem audit177.{u} : type_of% @WrittenOnTheWallII.GraphConjecture177.conjecture177.{u} := @proof177.{u}
```

The audit checks the type of the original proof directly against the formal-conjectures
declaration. The PR leaves that statement unchanged.

The port uses Mathlib alone and omits the formal-conjectures category attribute.
The [graph invariants](https://github.com/google-deepmind/formal-conjectures/tree/e7cc25ef7907e85531f9d50f775cf9f341359c46/FormalConjecturesForMathlib/Combinatorics/SimpleGraph) appear in the Challenge and
[`WOWII177/Defs.lean`](WOWII177/Defs.lean).

The declaration bodies from Degrees.lean, SpanningTree.lean and Induced.lean are copied from
the supplied formal-conjectures extracts. The complete upstream library was unavailable
during the offline port, so the extracts could not be independently compared with that
revision.

## Provenance

[Samuel De Queiroz](https://orcid.org/0009-0003-7113-7784) ([`seryn33`](https://github.com/seryn33))
is the author and responsible maintainer.
Samuel De Queiroz supervised the AI models that assisted with the proof. The source
describes this assistance as substantial and does not identify the original models. OpenAI
Codex assisted with the Lean 4.35.0 port, documentation and local checks.
No independent human review of this port is claimed.

The [source account](https://github.com/seryn33/wowii-lean/blob/3f1dd0633dbf216d7aeb21e6657e935a42fbf129/README.md#status-and-prior-work)
reports that the [WOWII register](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/index.html) listed the problem as open,
pending review, on 16–17 December 2026.
The register records an AI-assisted candidate proof from Riku Sakaguchi dated 20 November
2026, still unreviewed. It also credits Waller with the bound in which 1 replaces the
second-smallest degree.
Priority has not been established. Further credits and scope are in
[formalization.yaml](formalization.yaml) and [NOTICE](NOTICE).

## Build and verification

Lean and Mathlib are pinned to **v4.35.0**. Start in the repository root with the pinned
dependencies available locally. On a fresh networked installation, `lake exe cache get`
can populate the Mathlib cache before the build.

```sh
lake build
lake env leanchecker -v WOWII177.Defs
lake env leanchecker -v WOWII177.Proof
lake env leanchecker -v WOWII177
lake env leanchecker -v Challenge
lake env leanchecker -v Solution
printf '%s\n' 'import Solution' '#print axioms WrittenOnTheWallII.GraphConjecture177.conjecture177' | lake env lean --stdin
python3 scripts/check-lean-sources.py
python3 scripts/check-alignment.py
ruby scripts/validate-formalization.rb
```

Expect one unfinished-proof warning in the Challenge. The permitted axioms are
`propext`, `Quot.sound` and `Classical.choice`. The counts in the metadata refer to the
proof development. Comparator checks listed definitions by type and safety, so this
package also checks that the definition texts agree. The alignment script compares the
namespace, variables, local scope and statement to a digest of the pinned PR header.
Pass the original PR head file as its optional argument to compare directly.

On Linux with `bwrap` and cache access, run `bash scripts/verify-comparator.sh`.
The manual [Palomar workflow](.github/workflows/palomar-preflight.yml) calls the full
mechanical preflight for the selected commit. Its authorization statement is for a
responsible author or maintainer. Only run it if that describes you. Local checks do
not establish a Palomar preflight result or registration.

Licensed under the [Apache License 2.0](LICENSE).
