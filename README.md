# Evidence about LMLExplore

Reviews, problem reports, questions and tests of the declarations of
[LMLExplore](https://github.com/LeanMachineLearning/LMLExplore), kept in `evidence/` as
[S3 records](https://github.com/LeanTrustBuilders/specs/blob/main/S3-evidence.md): one per line, in
git, never edited. They are written from the issues of this repository.

## Adding to it

Open an issue with one of the [forms](https://github.com/LeanMachineLearning/LMLExplore-evidence/issues/new/choose):
review a declaration, report a problem, ask a question, propose a test, list a test, or name a result.
A bot turns it into a record, keyed by the declaration's hashes at the commit of LMLExplore you name
(the latest if none), and replies on the issue. A record says which version of the declaration it
was about: when the declaration, or something it rests on, changes, pages show the record as made on
an earlier version.

Comments on the issue are replies. Commands in a comment change a record's state: `/withdraw`,
`/fixed <commit>`, `/intended`, `/invalid`, `/answered`, `/met <declaration>`, `/reopen`. Records are
never anonymous: each names the GitHub account it came from, and an AI agent's are labelled as such.
An agent can also submit from a terminal with
[`evidence-store submit`](https://github.com/LeanTrustBuilders/evidence-store#who-wrote-it).

## Where the records show

- The [library site](https://leanmachinelearning.org/library/) of Lean Machine Learning, built by
  [LeanMachineLearning/library](https://github.com/LeanMachineLearning/library) with
  [referee-site](https://github.com/LeanTrustBuilders/referee-site), shows them on each declaration,
  within a quarter of an hour or so.
- This store imports the [LeanMachineLearning store](https://github.com/LeanMachineLearning/LML-evidence)
  and the [Mathlib store](https://github.com/LeanTrustBuilders/mathlib-evidence), so the site also
  shows reviews of the LMLCore and Mathlib declarations LMLExplore rests on, marked with their store. A
  review of an LMLCore declaration belongs in the LeanMachineLearning store, and one of a Mathlib
  declaration in the Mathlib store.

## How it is set up

- `evidence/store.json`: the store's name (LMLExplore), the library, where its datasets are (the
  releases `dataset-<commit12>` of LMLExplore, which its CI publishes), and the stores it imports.
- `.github/workflows/evidence-intake.yml` and `evidence-check.yml`: intake, and the check of every
  change to the store, by [evidence-store](https://github.com/LeanTrustBuilders/evidence-store)
  v0.7.2. They and the issue forms are those of the LeanMachineLearning store.
