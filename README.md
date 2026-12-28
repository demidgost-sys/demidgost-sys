# Demid Valiullin

I study mathematics at TU Graz and tutor maths in Graz, Austria. I’m looking for a **full-time software internship in Austria for summer 2027**. During the semester I can work 8 to 12 hours a week.

[6 TypeScript tests](#matching-scores-by-id) · [CV in English](https://demid.page/cv/demid-valiullin-en.pdf) · [Lebenslauf auf Deutsch](https://demid.page/cv/demid-valiullin-de.pdf) · [Portfolio](https://demid.page/) · [LinkedIn](https://www.linkedin.com/in/demid-valiullin-ai-python-typescript/)

## Two checks you can try

- **Python and algebra.** [Open the checker](https://demidgost-sys.github.io/shortest-algebraic-rewrite-chains/) and switch from “Shortest chain” to “Illegal shortcut”. Both solutions start and end at the same expressions. Only one follows the rules. [Python source and reproduction steps](https://github.com/demidgost-sys/shortest-algebraic-rewrite-chains#try-the-checker).
- **TypeScript and testing.** Two lists can have the same length and still give the wrong student a grade. The example below checks IDs before matching scores.

I defined the research questions and comparison criteria for the algebra work. In my software projects I set acceptance criteria and check results. Codex helped with implementation, tests and analysis.

## Matching scores by ID

A small exercise with fictional data. The roster lists A before B. The export lists B with 20 points and A with 10. Matching by position swaps their marks, even though both lists have two rows.

Copy the block into `scores.mts` and run `node scores.mts` with Node.js 24. It uses only the standard library. The expected output is `6 checks passed`.

```ts
import assert from "node:assert/strict"

type Row = readonly [id: string, score: number]

function scoresFor(roster: readonly string[], rows: readonly Row[]) {
  const expected = new Set(roster)
  if (expected.size !== roster.length) throw Error("duplicate roster ID")
  const scores = new Map<string, number>()
  for (const [id, score] of rows) {
    if (!expected.has(id)) throw Error("unknown ID")
    if (scores.has(id)) throw Error("duplicate score ID")
    scores.set(id, score)
  }
  if (scores.size !== expected.size) throw Error("missing ID")
  return roster.map(id => scores.get(id)!)
}

const roster = ["A", "B"]
assert.deepEqual(scoresFor(roster, [["B", 20], ["A", 10]]), [10, 20])
assert.deepEqual(scoresFor(roster, [["B", 0], ["A", 10]]), [10, 0])
assert.throws(() => scoresFor(roster, [["A", 10]]), /missing ID/)
assert.throws(() => scoresFor(roster, [["A", 10], ["C", 20]]), /unknown ID/)
assert.throws(() => scoresFor(roster, [["A", 10], ["A", 20]]), /duplicate score ID/)
assert.throws(() => scoresFor(["A", "A"], [["A", 10]]), /duplicate roster ID/)
console.log("6 checks passed")
```

This checks which IDs occur and restores roster order. A score of zero is valid. If the source already assigned the wrong score to a valid ID, this check cannot detect it.

## Other prototypes

| Project | What it explores | Evidence |
| --- | --- | --- |
| [TenderVerdict Next Gen](https://github.com/demidgost-sys/tenderverdict/tree/hackathon/revenuecat-next-gen-2026) | A deterministic Python decision engine with a native SwiftUI interface for reviewing public-tender metadata | Published prototype checks: 128 Python tests and 20 native contract checks; [Devpost](https://devpost.com/software/tenderverdict-next-gen) |
| [Neja Ready](https://github.com/demidgost-sys/neja-ready) | Source-linked AI planning that keeps conflicting instructions and missing facts visible for human review | Submitted prototype: 79/79 verification checks |
