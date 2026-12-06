# Lecture 7 — Functional Dependencies, Normalization, and Decomposition

IS 503 · Syllabus Chapters 10 and 11

Normalization starts with the rules of the domain, uses those rules to diagnose redundancy, and decomposes relations while checking that joins reconstruct the original data and that the original rules can still be enforced.

```mermaid
flowchart LR
    A[Identify functional dependencies] --> B[Compute closures and find candidate keys]
    B --> C[Find an equivalent minimal cover]
    C --> D[Check normal forms and decompose]
    D --> E[Verify lossless join and dependency preservation]
```

## Part 1 — Design guidelines and functional dependencies

- Give each relation a clear meaning. Reduce repeated facts and avoid attributes that are frequently inapplicable. Check that joins after decomposition cannot generate spurious tuples.
- In a table mixing employee assignments with project details, creating a project can require an assignment, changing its name can require updating many rows, and deleting its last assignment can erase the project. These are insertion, update, and deletion anomalies.
- `X → Y` means that in every legal instance, two rows agreeing on `X` must agree on `Y`. A sample can disprove an FD, while the domain rules establish whether it must hold.
- Armstrong’s axioms are **reflexivity** (`X → Y` when `Y ⊆ X`), **augmentation** (add the same attributes to both sides), and **transitivity** (`X → Y` and `Y → Z` imply `X → Z`). `F⁺` denotes every FD implied by `F`. `X⁺` denotes the attributes determined by `X` under `F`.
- Compute `X⁺` by starting with `X` and repeatedly adding the right-hand side of any FD whose left-hand side is already present. A closure that covers the schema gives a superkey. It is a candidate key if removing any attribute makes the closure incomplete.
- To obtain a minimal cover, split right-hand sides into single attributes, remove extraneous left-hand attributes, and remove redundant FDs. The resulting set implies the same FDs as the original.

## Part 2 — Normal forms

A **prime attribute** belongs to at least one candidate key. Apply the general definitions across all candidate keys.

| Form | Check | Typical issue |
|---|---|---|
| 1NF | Every cell holds one value from its domain. | A department row stores a list of locations. |
| 2NF | Every nonprime attribute depends on the whole of every candidate key. | In an assignment relation keyed by `(EmployeeID, ProjectID)`, `EmployeeID` alone determines `EmployeeName`. |
| 3NF | For each nontrivial `X → A`, `X` is a superkey or `A` is prime. | `EmployeeID → DeptID` and `DeptID → DeptName` put the department name in an employee relation. |
| BCNF | For each nontrivial `X → A`, `X` is a superkey. | A determinant can violate BCNF even if it determines a prime attribute. |

In `TEACH(Student, Course, Instructor)`, `(Student, Course) → Instructor` and `Instructor → Course`. The candidate keys are `(Student, Course)` and `(Student, Instructor)`. `Instructor → Course` is allowed by 3NF because `Course` is prime. It violates BCNF because `Instructor` alone cannot determine `Student`.

## Part 3 — Decomposition and verification

- **Attribute coverage** means each original attribute appears in some component. **Lossless join** means joining the projections reconstructs every legal instance exactly. **Dependency preservation** means the union of the projected FDs implies every original FD, so the original constraints can be enforced through individual relations.
- For a binary split into `R₁` and `R₂`, compute the closure of `R₁ ∩ R₂`. The split is lossless if that closure contains all of `R₁` or all of `R₂`. For a larger decomposition, the lecture uses the matrix test. Give each component a row, mark its present attributes with distinguished column symbols, and apply the FDs to equate symbols until stable. A row containing only distinguished symbols establishes losslessness.
- **3NF synthesis** starts from a minimal cover, groups attributes by determinant, removes schemas contained in others, and adds a candidate-key relation if no component already contains one. It guarantees a lossless and dependency-preserving result.
- **BCNF decomposition** splits a relation on a violating FD `X → Y` into `X ∪ Y` and `R − (Y − X)`, then repeats on the resulting components as needed. Each split is lossless. Some original dependencies may require cross-table enforcement.
- Splitting `TEACH` into `(Instructor, Course)` and `(Student, Instructor)` is lossless because the shared `Instructor` determines the first component. The split permits two instructors for the same student and course across the two tables, so `(Student, Course) → Instructor` needs cross-table enforcement.
- The lecture also discusses dangling tuples. For example, an employee with no department match disappears from an inner join and can be retained with a left outer join.

## Self-check

1. **Why is `VD` a candidate key for `R(V,D,S,C,T,P)` given `V → SC`, `S → T`, and `SD → P`?** Starting with `VD`, add `SC`, then `T`, then `P`. `V⁺` lacks `D` and `P`, while `D⁺` contains only `D`. Both attributes are needed.
2. **Why is `TEACH` in 3NF even though `Instructor` is no superkey?** The right-hand side of `Instructor → Course` is prime. BCNF requires the determinant to be a superkey for this FD as well.
3. **Can a decomposition be lossless while losing a dependency?** Yes. The `TEACH` split reconstructs legal original rows exactly. Checking local FDs on newly stored rows still leaves `(Student, Course) → Instructor` unenforced.

Sources are the supplied transcripts for [Part 1](ch10_part1_lecture_transcript.md), [Part 2](ch10_part2_lecture_transcript.md), and [Part 3](ch11_part3_lecture_transcript.md).
