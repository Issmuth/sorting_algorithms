# Sorting algorithms

Sorting algorithms in C, with their time complexity, written for the ALX Software Engineering programme.

## Algorithms

| File | Algorithm | Sorts |
| --- | --- | --- |
| `0-bubble_sort.c` | Bubble sort | Array |
| `1-insertion_sort_list.c` | Insertion sort | Doubly linked list |
| `2-selection_sort.c` | Selection sort | Array |
| `3-quick_sort.c` | Quick sort (Lomuto partition) | Array |
| `100-shell_sort.c` | Shell sort (Knuth sequence) | Array |
| `101-cocktail_sort_list.c` | Cocktail shaker sort | Doubly linked list |
| `1000-sort_deck.c` | Sorts a deck of cards | Doubly linked list |

Each `*-O` file gives the algorithm's best, average and worst-case time complexity.

## Build and run an example

```bash
gcc -Wall -Wextra -Werror -pedantic 0-bubble_sort.c 0-main.c print_array.c -o bubble
./bubble
```
