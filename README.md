> **Status & Disclosure:** These manuscripts were developed and drafted with substantial assistance from AI systems (including iterative proof drafting and adversarial checking). They have **not** been peer-reviewed or independently verified by human domain experts, and their mathematical correctness—particularly the surgery-theoretic arguments and external theorem citations—should be treated as unconfirmed until checked by specialists. Independent verification, critiques, and error reports via GitHub Issues are warmly welcomed.

# Antipodal centrality in centrally symmetric polytopes

These two drafts present arguments for the exact dimension threshold in the Perles–Kalai problem (ICM `1994-geom-52`). In every dimension $d\le 5$, the antipodal involution of a centrally symmetric convex $d$-polytope commutes with every face-lattice automorphism, without any simpliciality assumption. In every dimension $d\ge 6$, there is a centrally symmetric simplicial convex counterexample.

- **Part I — [Centrality through dimension five](papers/centrally_symmetric_involution.pdf).** A dihedral reduction followed by fixed-point and low-dimensional transformation-group arguments. The results also cover cell-free involutions on topological 3-spheres and PL 4-spheres in the face-poset setting.
- **Part II — [A six-dimensional counterexample](papers/geom52_dimension_six.pdf).** Relative surgery constructs a smooth action on the standard 5-sphere; equivariant triangulation and antipodal convex realization give the six-dimensional example. Bipyramids yield examples in all higher dimensions. This is an existence proof, not a list of vertex coordinates.

The two proofs are logically independent. Neither relies on computer enumeration. Each PDF is accompanied by its LaTeX source in `papers/`. To rebuild, run `pdflatex <filename>.tex` twice from that directory.

To cite either draft, give the paper title, repository URL, and exact commit hash.

## License

All source code and verification scripts are licensed under the [MIT License](LICENSE). All manuscripts (including their LaTeX sources), proofs, notes, and documentation are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE-CC-BY-4.0).

When reusing a manuscript, credit it using its title and the repository URL at the cited commit, and indicate whether changes were made.
