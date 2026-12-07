---
title: "Homework 7: Hash Tables"
---

# Homework 7: Hash Tables

In this assignment you'll:

- write `get` and `put` for the linear-probing hash table from the slides
- make the table **resize** itself, so it never gets more than half full
- write `delete`, the version that re-inserts the rest of the cluster
- measure how many probes a search really takes, and compare with Knuth's formulas
- trace a small hash table by hand
- (extra credit) settle an old argument: do any two bird names use exactly the same letters?

| | Due | What's due |
|---|---|---|
| Homework 7 | **Friday, December 18, 11:59 pm** | Parts 1–5 (and the extra credit, if you do it) |

This is the last homework of the semester. As the announcement says, **every assignment, old or new, is due by Friday, December 18, at 11:59 pm, with no late penalties.**

## Starter code

Download [`hw7-starter.zip`](https://github.com/ben-allen/CIS-023/blob/main/assignments/hashing/hw7-starter.zip) from the course repo. Open the link and click the download button (the downward arrow) near the top right of the file view. **Don't unzip it.**

## Setup

Same steps as Homework 6:

1. In Eclipse's Package Explorer, right-click your project's `src` folder and choose **Import…**
2. Choose **General → Archive File**, and click **Next**.
3. Click **Browse…** and select `hw7-starter.zip`.
4. Check that **Into folder** says *your project's name*`/src`.
5. Click **Finish**.

You should now see a package called `hw7` inside `src`, with these files in it:

| File | What it is |
|---|---|
| `LinearProbingHashST.java` | The book's linear-probing hash table. The constructors, `hash`, `size`, `keys`, and a few helpers are done. **You write the methods marked `TODO`.** |
| `HW7Client.java` | Tests Parts 1–4. |
| `ProbeExperiment.java` | The experiment for Part 4. |
| `Anagrams.java` and `birds.txt` | The extra credit. |

Right-click `HW7Client.java` and choose **Run As → Java Application**. Every test should say `FAIL` for now, ending with `0 of 12 tests passed`. That's expected.

**If your computer unzipped the file automatically**, drag the `hw7` folder onto your project's `src` folder in Eclipse, and choose **Copy files and folders**.

### The table from the slides

Most of the tests use the keys from the slides, `S E A R C H E X A M P L E`, each letter with its position as its value, and with the same hash values as the slides:

| key | S | E | A | R | C | H | X | M | P | L |
|---|---|---|---|---|---|---|---|---|---|---|
| hash | 6 | 10 | 4 | 14 | 5 | 4 | 15 | 1 | 14 | 6 |

The tests get those hash values from a small class in `HW7Client` called `Letter`, whose `hashCode()` returns whatever number we choose. (Its `equals` and `hashCode` follow the rule from the slides: equal keys always have equal hash codes.)

**One difference from the slides:** the slides' table had 16 slots, and P wrapped around to slot 0. The tests put the keys in a table with **32** slots, so it never has to resize, and P lands in slot 16 instead:

```
slot:  0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 ...
key:   . M . . A C S H L . E  .  .  .  R  X  P  ...
```

### Reading the test results

When a test checks where the keys landed, it uses `layout()`, which writes the table one slot at a time: the key, or `.` for an empty slot. The table above is

```
. M . . A C S H L . E . . . R X P . . . . . . . . . . . . . . .
```

Add a line like `System.out.println(st.layout());` to a `main` of your own whenever you want to see what your code did.

### The rules

- **Every probe loop steps to the next slot, and wraps around:** `i = (i + 1) % m`. Without `% m`, a search that runs off the end of the array crashes instead of continuing at slot 0.
- **Compare keys with `equals`, never `==`.** Two different `Letter` objects for "E" are the same key. (This is the bug from the `equals()` slides.)
- Two lines are marked **"Given: leave this line alone"**: the resize check at the top of `put`, and the shrink check at the end of `delete`. Write your code around them.
- If a test takes more than 10 seconds, `HW7Client` stops it and says so. That almost always means a loop that never reaches an empty slot: check that every loop steps forward, and that `resize` is done.
- `HW7Client` is known to be correct. If a test fails, the bug is in your code, not the client.

### Where this differs from the book

- **A second constructor**, `LinearProbingHashST(capacity, resizing)`, makes a table with a fixed number of slots that never grows or shrinks. The tests and `ProbeExperiment` use it, because they need tables that fill up.
- **`put` with a `null` value throws an exception.** In the book, it deletes the key.
- **`countProbes` isn't in the book.** Part 4 adds it.
- `layout()` and `isFindable()` were added for this assignment.

---

## Part 1 (warm-up): `get` and `put`

**Both of these are on the slides.** Before you look back at them, try writing them from the idea alone:

- **`get(key)`**: start at slot `hash(key)`. If the slot holds `key`, return its value. If it holds a **different** key, try the next slot. If it's **empty** (`null`), the key isn't in the table: return `null`.
- **`put(key, val)`**: the same walk. If you find `key`, replace its value and stop. If you reach an empty slot, put the key and value there, and add 1 to `n`.

Both are one loop. A `for` loop fits nicely: start at `hash(key)`, keep going while the slot isn't `null`, and step with `i = (i + 1) % m`. In `put`, declare `i` **before** the loop, so you can still use it after the loop ends: that's the empty slot.

Run `HW7Client`. Tests 1–4 should pass.

**If you're stuck:**

| If you see... | Check... |
|---|---|
| Test 4 gives `ArrayIndexOutOfBoundsException: Index 8 out of bounds for length 8` | the wrap-around. Step with `i = (i + 1) % m`, not `i + 1` |
| Test 2 has the same letter in more than one slot, like `A H A` or `E E E` | that you compare keys with `equals`, not `==` |
| Test 3's size is too big, or test 4 ends `... 4` | that `put` only adds 1 to `n` for a **new** key, not when it replaces a value |
| A test says it didn't finish in 10 seconds | that `get`'s loop steps to the next slot. A loop with no `i = (i + 1) % m` checks the same slot forever |
| Tests 1–4 pass, but tests 5 and 7 don't finish | that's expected until Part 2: without `resize`, the table fills up |

## Part 2: `resize`

`put` starts with a given line: when the table is half full, it calls `resize(2 * m)` to double it. Your job is `resize(capacity)`: move every key into a table with `capacity` slots.

**Why can't you just copy the arrays into bigger ones?** Because a key's slot depends on `m`. `hash(key)` is `... % m`, so when `m` changes, almost every key belongs somewhere new. (A key whose hash code is 21 is in slot 21 % 16 = 5 of a 16-slot table, but in a 32-slot table it belongs in slot 21 % 32 = 21.) A copied key would sit in its old slot, where `get` would never look for it.

So every key has to be **re-inserted**. The easy way:

1. Make a new, empty `LinearProbingHashST` with `capacity` slots. Pass `false` for `resizing`, so it can't try to resize itself in the middle of this.
2. Go through your `keys` array. `put` every key (and its value) into the new table.
3. Take over the new table's arrays and size: `keys = temp.keys;`, and the same for `vals` and `m`. (Java lets one `LinearProbingHashST` read another's private fields, because they're the same class.)

`n` doesn't change: same keys, more room.

Run `HW7Client`. Tests 5–7 should pass. Test 6 is the slides' table again, but starting with 16 slots, so it has to resize once along the way.

**If you're stuck:**

| If you see... | Check... |
|---|---|
| Test 7 gives `found` less than 100, or a `size` bigger than 100 | that you re-insert every key with `put`, rather than copying the arrays. Copied keys sit in slots where `get` won't look for them |
| A test says it didn't finish in 10 seconds | that `resize` replaces `keys`, `vals`, **and** `m`. If `m` doesn't change, the table is still full |
| Test 5 gives `capacity 16` | that the new arrays actually replace the old ones: `keys = temp.keys;` |
| `StackOverflowError` | that the temporary table is made with `false` for `resizing` |

## Part 3: `delete`

You saw on the slides why the obvious delete is wrong. If you delete H by setting its slot to `null`, a search for L starts at slot 6, finds S, then finds the empty slot where H was, and stops: "L isn't in the table." But L is right there in slot 8. It only got there because H was in its way when L was inserted.

The book's fix: after you remove the key, **re-insert every key after it in the cluster**, up to the next empty slot. Each of those keys might belong in an earlier slot now, and `put` will put it there.

The given lines at the top of `delete` return right away if `key` isn't in the table. After them:

1. Find `key`'s slot. Start at `hash(key)` and step forward until `keys[i]` equals `key`.
2. Set `keys[i]` and `vals[i]` to `null`, and subtract 1 from `n`.
3. Step to the next slot. **While it isn't empty:** save its key and value in two variables, set the slot to `null`, subtract 1 from `n`, `put` the key and value back, and step to the next slot.

Step 3 subtracts 1 from `n` because `put` will add 1 back: the key isn't really new.

The last line of `delete` (given) shrinks the table when it's only 1/8 full.

Run `HW7Client`. Tests 8–11 should pass. Test 11 makes 20,000 random changes to a table, twice, and checks it against Java's own `HashMap` after each one. The second time it uses keys that pile up into long clusters, which is the hardest case for `delete`. If only test 11 fails, its message tells you which operation went wrong.

**If you're stuck:**

| If you see... | Check... |
|---|---|
| Test 8 gives `... S . L ...` and `get(L) = null` | that's the obvious delete from the slides. Re-insert the rest of the cluster (step 3) |
| Test 8 has the right layout, but `size 10` | that step 3 subtracts 1 from `n` before each `put` |
| Test 10 gives a huge size, like `size 499500` | the same thing: `put` adds 1 to `n` for each re-inserted key |
| Test 11 says a key "can't be found from its own hash" | that the loop in step 3 keeps going until it reaches an empty slot, and steps with `% m` |
| A test says it didn't finish in 10 seconds | that step 1's loop compares with `equals`, and that step 3's loop steps forward each time |

## Part 4: Counting probes

### `countProbes(key)`

`countProbes(key)` returns the number of slots a search for `key` looks at. Count every slot you check, **including the empty slot that ends a search miss.** Don't change the table.

In the slides' table, `countProbes(L)` is 3 (slots 6, 7, 8). A key that hashes to 5 but isn't in the table looks at C, S, H, L, and then the empty slot 9: that's 5 probes. A key that hashes to an empty slot takes 1 probe.

It's `get`, with a counter. Run `HW7Client`: all 12 tests should pass, and the last line should say `12 of 12 tests passed`.

| If you see... | Check... |
|---|---|
| Test 12 gives `0 2 3 4 0` | that you count the slot you're looking at before you move on, and the empty slot at the end of a miss. Every number should be at least 1 |
| Test 12 ends `CHANGED` | that `countProbes` only reads the table. It shouldn't call `put` or `delete` |

### The experiment

Run `ProbeExperiment`. It fills a table of 100,003 slots (a prime) with random keys, to load factors α from 0.10 to 0.95, without resizing. At each one, it uses your `countProbes` to measure the average number of probes for a search **hit** (a key in the table) and a search **miss** (a key that isn't), and prints them next to Knuth's formulas from the slides:

- hit: ½ (1 + 1 / (1 − α))
- miss: ½ (1 + 1 / (1 − α)²)

It takes a few seconds. In a plain text file called `probing.txt`, answer the following.

1. Paste the output into the file.
2. How close are your measurements to Knuth's predictions? Where are they furthest apart?
3. At α = 0.5, a miss takes about 2.5 probes. At α = 0.9, it takes about 50, but a hit takes only about 5.5. Why do misses get so much worse than hits as the table fills? (Hint: think about clusters. Where does a miss stop? And when was a key that's already in the table inserted?)
4. The experiment stops at α = 0.95. Look at the loop in your `get`. What would happen if you searched for a missing key in a table that's **completely** full? Which line of `put` makes sure that can never happen?

## Part 5: Trace a hash table by hand

In a plain text file called `trace.txt`, answer the following. Start with an empty table with **11** slots, numbered 0 to 10, that **never resizes**. Put these keys, in this order. Each key's hash is given:

| key | B | I | R | D | S | O | N | G |
|---|---|---|---|---|---|---|---|---|
| hash | 3 | 8 | 3 | 4 | 10 | 9 | 3 | 10 |

1. Draw the table after all eight puts, like `layout()` does. For each put, how many probes did it take to find a slot?
2. How many probes does `countProbes` give for N? For a key Y that hashes to 8 but isn't in the table? List the slots each search looks at.
3. Delete R, the way your `delete` does. Which keys get re-inserted, and where does each one land? Draw the table afterward.
4. Suppose `delete` had just set R's slot to `null`, and stopped there. Name a key that `get` would no longer be able to find, and explain why.

Work these out by hand first. Then you're welcome to check your answers with your own code: `HW7Client.Letter` lets you make keys with any hash you like, like `new HW7Client.Letter("B", 3)`.

## Extra credit: bird anagrams (up to 2 points)

Two names are **anagrams** when they use exactly the same letters: "parrot" and "raptor", for example, are both birds. (Well, both kinds of bird.) Are there two actual species whose names are anagrams of each other?

`birds.txt` lists the English names of all 11,131 bird species in AviList, the global checklist of the world's birds. `Anagrams.java` reads it and looks for anagrams, using **your** hash table. Write two methods:

- **`anagramKey(s)`**: the letters of `s`, in lowercase and sorted, with everything that isn't a letter removed (use `Character.isLetter`). Two anagrams have the same key: `anagramKey("Raptor")` and `anagramKey("parrot")` are both `"aoprrt"`. To sort the letters, put them in a `char[]` and use `Arrays.sort`.
- **`group(items)`**: a `LinearProbingHashST<String, ArrayList<String>>` in which each anagram key's value is the list of the **different** items that have that key. For each item: compute its key; `get` that key's list; if there isn't one yet, make a new, empty `ArrayList` and `put` it; then add the item to the list if it isn't already there.

Run `Anagrams`. It checks the whole names first, then the individual words in the names. Paste its output into a file called `anagrams.txt`, and answer: what did you find? Which pair of words is your favorite?

## Points

This assignment is worth 20 points, plus up to 2 points of extra credit.

| Part | Points |
|---|---|
| Part 1 (warm-up): `get` and `put` (tests 1–4) | 4 |
| Part 2: `resize` (tests 5–7) | 3 |
| Part 3: `delete` (tests 8–11) | 5 |
| Part 4: `countProbes` (test 12) and `probing.txt` | 4 |
| Part 5: `trace.txt` | 4 |
| Extra credit: `Anagrams.java` and `anagrams.txt` | up to 2 |

## Submission checklist

- [ ] `LinearProbingHashST.java` starts with `package hw7;` and is in the `hw7` package. `hw7` should be lowercase
- [ ] Running `HW7Client` shows `12 of 12 tests passed`
- [ ] `probing.txt` includes your `ProbeExperiment` output and answers questions 2–4
- [ ] `trace.txt` answers questions 1–4
- [ ] Upload these files individually: `LinearProbingHashST.java`, `probing.txt`, and `trace.txt`
- [ ] Extra credit: also upload `Anagrams.java` and `anagrams.txt`

---

*`birds.txt`: AviList Core Team. 2025. AviList: The Global Avian Checklist, v2025. https://doi.org/10.2173/avilist.v2025. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
