# fugue

Collaborative text editing that doesn't shuffle people's words together, written in
[Blood](https://blood-lang.org). It implements the Fugue and FugueMax algorithms from [The Art of
the Fugue: Minimizing Interleaving in Collaborative Text Editing](https://arxiv.org/abs/2305.00583)
by Matthew Weidner and Martin Kleppmann.

## The problem

Two people edit the same shopping list while offline. Under "milk", one types "eggs" and the other
types "bread". When they reconnect, many merge algorithms are allowed to produce this:

```text
milk
ebgrgesad
```

Every letter survived and both people see the same thing, so by the usual definition the merge is
correct. Fugue rules it out:

```text
milk
eggs
bread
```

## How it works

The document is a tree. Each character hangs to the left or right of an existing one, and reading
the tree from left to right gives the text. What you type keeps growing from your own last
character, so it stays on one branch and nobody else's letters land inside it.

```mermaid
graph TD
    nl["⏎ after milk"] -->|right| e["e"]
    nl -->|right| b["b"]
    e -->|right| g1["g"] -->|right| g2["g"] -->|right| s["s"]
    b -->|right| r["r"] -->|right| e2["e"] -->|right| a["a"] -->|right| d["d"]
```

Branches at the same spot are ordered by replica ID, so every copy ends up the same whatever order
the edits arrive in.

Sometimes three or more edits overlap in a way that forces some mixing. **FugueMax** also orders
branches by what was on their right when they were typed, and the paper proves that this mixes as
little as possible. **Fugue** is simpler and differs only in those rare cases:

```text
Figure 7      Fugue: AYXBC      FugueMax: AXYBC
```

## Try it

You need Blood 0.0.30. The language is pre-alpha, so other versions may not build this.

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood run     # the paper's figures 1, 2 and 7
blood test
```

In code:

```rust
let a = fugue.text.Text.new(1) // every replica needs its own ID
let b = fugue.text.Text.new(2)

let op = a.insert(0, std.text.Char('h'))? // edit, and get the operation to send
b.apply(op)?

let bytes = a.save()
let again = fugue.text.Text.load(3, bytes)?
```

Operations must arrive in causal order: nothing before the edits its author had already seen.
`fugue.causal.Causal` takes messages in any order, repeats included, and hands them on correctly.

## Benchmarks

These use the paper's own test data: [every keystroke of writing a 17-page LaTeX
paper](https://github.com/josephg/editing-traces/tree/master/sequential_traces), 182,315 inserts and
77,463 deletes, ending at 104,852 characters. After each replay the text is checked against the one
recorded in the data.

The "paper" rows are the authors' published numbers, **not rerun here**. Sizes and memory compare
fairly closely. Speeds don't: this ran on an Apple silicon Mac, the paper's on a 1.9 GHz Intel i7
under Node.js, and the paper's replay also encodes a network message for every edit, which this one
doesn't.

### One document

| | Saved size | Save | Load | Memory | Edits per second |
|---|---:|---:|---:|---:|---:|
| **This, optimized Fugue** | **141 kB** | **0.35 ms** | **2.5 ms** | **1.9 MB** | **8,400,000** |
| This, direct Fugue | | | | | 84,000 |
| This, direct FugueMax | | | | | 84,000 |
| Paper, optimized Fugue | 168 kB | 20 ms | 13 ms | 2.4 MB | 94,000 |
| Paper, direct Fugue | 1,021 kB | 583 ms | 334 ms | 64.8 MB | 17,000 |
| Paper, direct FugueMax | 1,237 kB | 788 ms | 522 ms | 71.9 MB | 16,000 |
| Paper, Yjs | 160 kB | 17 ms | 63 ms | 3.3 MB | 39,000 |
| Paper, Automerge (Wasm) | 129 kB | 180 ms | 2,746 ms | | 52,000 |

The plain text alone is 105 kB, so remembering who typed what, and where, adds about a third.

### The same edits 100 times over

The result is a 10.5-million-character document, several times longer than *War and Peace*.

| | Saved size | Save | Load | Memory | Edits per second |
|---|---:|---:|---:|---:|---:|
| **This, optimized Fugue** | **14.7 MB** | **47 ms** | **304 ms** | **198 MB** | **6,600,000** |
| Paper, optimized Fugue | 17.8 MB | 1,405 ms | 640 ms | 223 MB | |
| Paper, Yjs | 16.0 MB | 479 ms | 2,316 ms | 294 MB | |

### Why it is small and fast

People mostly type forwards, so the optimized version stores a run of typing as one item:

| | Characters, deleted ones included | Tree items | List spans |
|---|---:|---:|---:|
| One document | 182,315 | 6,178 | 15,599 |
| 100 times over | 18,231,500 | 617,800 | 1,559,900 |

A balanced tree over the spans finds any position in the text in a few steps.

### Run them yourself

Get `automerge-paper.json.gz` from
[editing-traces](https://github.com/josephg/editing-traces/tree/master/sequential_traces) and unzip
it into `traces/`.

```sh
blood build fugue.main -o ./fugue
./fugue bench traces/automerge-paper.json       # about 20 seconds
./fugue bench traces/automerge-paper.json 100   # about a minute
```

Times are the median of 10 runs after 5 warm-up runs, or of 5 after 1 for the long document. The
direct versions run once. Without a file, `./fugue bench` makes up a trace with the same number of
inserts and deletes.

## How it is tested

- **The paper's examples.** Figures 1, 2, 4, 7 and 10, and the cases in appendix A.1, including one
  that Yjs gets wrong.
- **The paper's definitions, on random sessions.** Two to five people edit at once while messages
  are delayed and reordered. After every step the tests check that edits land where they were made,
  that forward typing is never split, and that ties go by ID. For FugueMax they also check maximal
  non-interleaving (Definition 4). They rebuild the order from the recipe in Section 5.5 as well, and
  it must match.
- **The two versions against each other.** The optimized version must send the same operations and
  hold the same text as the direct one in every session.
- **Saving.** Documents survive a round trip, and damaged files are refused or read without
  crashing.

Each run of `blood test` tries 16 random sessions. For more:

```sh
blood test -k "random sessions" --seeds 0:500
```

## What is where

| File | In the paper | What it is |
|---|---|---|
| `simple.blood` | Algorithm 1, Definition 6 | Fugue and FugueMax for any kind of list, one tree node per element |
| `text.blood` | Section 6 | The optimized Fugue, for text |
| `save.blood` | Section 6 | Saving and loading it |
| `causal.blood` | Section 2.1 | Causal broadcast |
| `op.blood` | Algorithm 1, lines 1-7 | The insert and delete operations |
| `bench.blood` | Section 6.1 | The benchmark |
| `main.blood` | | The command-line program |

## Not included

- A network format. Operations are plain values, and sending them is up to you.
- Saving for the direct versions, and an optimized FugueMax. The paper has no optimized FugueMax
  either.
- Benchmarks with several people editing at once.

## Credit

The algorithms, proofs and published measurements are the authors'. Their own implementation, in
TypeScript, is at [mweidner037/fugue](https://github.com/mweidner037/fugue).

## Licence

[MIT](LICENSE)
