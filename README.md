# Google Hashcode 2020 Qualification Round

> Given a description of libraries and books available, plan which books to scan from which library to maximize the total score of all scanned books, taking into account that each library needs to be signed up before it can ship books.

## Solution 1

### Strategy

The decision tree solver builds the library signup order one library at a time, using **limited discrepancy search**. First it ranks every library once by a static urgency score: the rarity-adjusted value of its books per signup day, boosted for libraries that lose value when they start late. At each node of the search, it takes the first 600 libraries in that order that can still add something, computes each one's actual marginal gain given the books already scanned and the days left, and keeps the 25 best by gain per signup day. These gains are computed in parallel with OpenMP. A library that can no longer add anything is marked dead for the rest of that subtree, and the mark is undone automatically when the search backs out.

The search starts with the greedy path, always taking the best candidate, so a good solution is available immediately. It then repeats with a growing discrepancy budget: taking the candidate ranked r costs r discrepancies, so later passes try paths that move further from the greedy choice. Branches whose score falls more than 25% below the best seen at the same depth are pruned, and every move is undone after it's explored, so a single state is reused. When time runs out, the best state found is returned and passed to the hill climber.

### Scoring

| Dataset | Score | Unique Books |
|---|---:|---:|
| a_example | 21 | 6 |
| b_read_on | 5,822,900 | 58,229 |
| c_incunabula | 5,690,250 | 18,444 |
| d_tough_choices | 4,872,985 | 74,969 |
| e_so_many_books | 5,188,676 | 29,892 |
| f_libraries_of_the_world | 5,348,248 | 13,139 |
| **TOTAL** | **26,923,080** | **194,679** |

## Validation

*validate.py* makes sure the output is correct, displays the score, and uses the json file to compute the rank and percentile of the overall solution.