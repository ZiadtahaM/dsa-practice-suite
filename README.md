# DSA practice suite

Algorithm exercises in plain JavaScript, one file per problem, written while practising data structures and algorithms.

## What is in here

- Sorting: `bubble_unoptimized.js`, `optimized_bubble.js`, `insertion_sort.js`, `selection_sort.js`, `mergeSort.js`, `pivot.js`.
- Searching: `binary_search.js`, `string_search.js`.
- Array and string problems: `anagram.js`, `mergeArrays.js`, `max_sum_naive.js`, `max_sum_refactored.js`, `add_up_to_slower.js`, `same_refactored_solution.js`.

## What it does

Each file is a standalone function with its own example calls. Several problems appear twice, once naive and once refactored (`max_sum_naive.js` beside `max_sum_refactored.js`, for example), so the two approaches can be compared side by side.

## What it is not

- No package, no test runner and no build: the files run with `node <file>`.
- This is practice work, not a library anyone should depend on.

## Running it

`node mergeSort.js`, or any other file.
