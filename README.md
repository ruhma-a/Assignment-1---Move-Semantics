# C++ Move Semantics

Two C++ classes, `Inventory` and `Player`, written to practice move semantics and the Big Five (destructor, copy/move constructors, and copy/move assignment).

## What's here

- `Inventory.hpp` / `Inventory.cpp`: a 2D grid of items that tracks total weight and item count, plus an equipped item held through a raw pointer.
- `Player.hpp` / `Player.cpp`: a named player that owns an `Inventory`.

## How to run

These files are the classes only. `Inventory.hpp` includes an `Item.hpp` header that is not in this repo, and there is no `main()`, so the code will not compile on its own. With an `Item` class and a driver file of your own (called `main.cpp` here), build with:

```bash
g++ -std=c++17 main.cpp Inventory.cpp Player.cpp -o inventory
./inventory
```

If your `Item` class has its own `.cpp` file, add it to the command.

## Concepts practiced

- Deep copies versus transferring ownership
- Leaving a moved-from object in a valid, empty state
- Managing a dynamically allocated member safely
- Bounds checking with `std::out_of_range`
