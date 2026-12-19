<div align="center">

# 🧠 LRU Cache — Virtual Memory Page Replacement Simulator

**An O(1) Least Recently Used (LRU) Cache built entirely from scratch in C++, a custom Hash Map plus a custom Doubly Linked List, used to simulate how an operating system manages pages in RAM.**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio%202022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Course](https://img.shields.io/badge/Course-Data%20Structures%20%26%20Algorithms-orange?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [How LRU Works](#-how-lru-works)
- [Architecture](#-architecture)
- [Time & Space Complexity](#-time--space-complexity)
- [Getting Started](#-getting-started)
- [Usage & Sample Run](#-usage--sample-run)
- [API Reference](#-api-reference)
- [Project Structure](#-project-structure)
- [Known Limitations](#-known-limitations)
- [Future Improvements](#-future-improvements)
- [Learning Objectives](#-learning-objectives)
- [Project Report](#-project-report)
- [Authors](#-authors)

---

## 📖 Overview

A **Least Recently Used (LRU) Cache** is a fixed-size store. When it is full and a new item must be added, it removes the item that **has not been used for the longest time**.

This project:

1. Implements an LRU Cache with **O(1)** average `Get` and `Put`.
2. Builds **every data structure by hand** (no `std::unordered_map`, no `std::list`):
   - a generic **Singly Linked List**
   - a generic **Hash Map** with separate chaining
   - a **Doubly Linked List** that keeps track of usage order
3. Uses the cache inside a **Virtual Memory Manager** simulation:
   - **RAM** is the LRU Cache (3 page frames).
   - **Disk** is a Hash Map holding 200 pages.
   - Every request is reported as a **page hit** or a **page fault**, with live statistics.

LRU is used in real systems such as:

| Domain | Example |
| --- | --- |
| Operating Systems | Page replacement in virtual memory |
| Databases | Buffer pool management |
| Web Browsers | Caching pages and images |
| CPUs | Cache line replacement |
| Backend / APIs | Response caching (e.g. Redis `allkeys-lru`) |

---

## ✨ Features

- ⚡ **O(1)** average time for `Get()` and `Put()`
- 🔁 **Automatic eviction** of the least recently used page when RAM is full
- 🧱 **Custom data structures** built from scratch: linked lists, hash map and doubly linked list
- 🧩 **Generic templates** for `SingleLinkedList<T>`, `KeyValuePair<K,V>` and `HashMap<K,V>`
- 💾 **Virtual memory simulation** with a simulated disk read delay on every page fault
- 📊 **Live statistics**: total requests, page faults, hits and hit rate (%)
- 🖥️ **RAM view** after every request, ordered from newest to oldest page
- 🧹 **Memory cleanup** in the destructors

---

## 🔍 How LRU Works

The cache keeps its items in **order of use**:

- **Head** is the *least* recently used item (next to be evicted).
- **Back (tail)** is the *most* recently used item.

| Operation | What happens |
| --- | --- |
| `Get(key)` (hit) | Return the value and move the node to the **back** |
| `Get(key)` (miss) | Return `-1` |
| `Put(key, value)` (key exists) | Update the value and move the node to the **back** |
| `Put(key, value)` (new key, space free) | Add a new node at the **back** |
| `Put(key, value)` (new key, cache full) | **Evict the head**, then add the new node at the **back** |

### Step-by-step example (capacity = 3)

```
Access 1  → FAULT   RAM (old → new): [1]
Access 2  → FAULT   RAM (old → new): [1, 2]
Access 3  → FAULT   RAM (old → new): [1, 2, 3]
Access 1  → HIT     RAM (old → new): [2, 3, 1]     ← 1 moved to the back
Access 4  → FAULT   RAM (old → new): [3, 1, 4]     ← 2 (oldest) evicted
Access 2  → FAULT   RAM (old → new): [1, 4, 2]     ← 3 evicted
```

---

## 🏗 Architecture

```mermaid
flowchart LR
    CPU["CPU Request<br/>AccessPage(id)"] --> VMM["VirtualMemoryManager"]
    VMM -->|"Get(id)"| RAM["LRUCache<br/>(Physical RAM, 3 frames)"]
    RAM -->|hit| VMM
    RAM -->|"miss (-1)"| DISK["HashMap&lt;int,int&gt;<br/>(Disk, 200 pages)"]
    DISK -->|"page data"| RAM
    subgraph LRUCache
        HM["HashMap&lt;int, DoubleNode*&gt;<br/>key → node"]
        DLL["Doubly Linked List<br/>head (LRU) ⇄ ... ⇄ back (MRU)"]
        HM -.points to.-> DLL
    end
```

### Components

| Component | Type | Role |
| --- | --- | --- |
| `SingleLinkedList<T>` | Generic class | Chain for each hash bucket (insert, delete, search, reverse, display) |
| `KeyValuePair<K, V>` | Generic class | A key/value entry stored in a bucket |
| `HashMap<K, V>` | Generic class | Separate-chaining hash table, hash = `key % capacity` |
| `DoubleNode` | Struct | Doubly linked node holding `key`, `val`, `prev` and `next` |
| `LRUCache` | Class | Combines `HashMap<int, DoubleNode*>` with a doubly linked list |
| `VirtualMemoryManager` | Class | Simulates RAM (LRU Cache) and Disk (HashMap) and tracks statistics |

### Why a Hash Map + Doubly Linked List?

| Need | Hash Map alone | Linked List alone | **Both together** |
| --- | --- | --- | --- |
| Find a key | O(1) ✅ | O(n) ❌ | **O(1)** ✅ |
| Move a node to the back | ❌ no order | O(1) with a pointer ✅ | **O(1)** ✅ |
| Evict the oldest | ❌ no order | O(1) at head ✅ | **O(1)** ✅ |

The hash map stores a **pointer to each node**. That lets the cache jump straight to a node and unlink it in O(1) using its `prev` and `next` pointers.

---

## ⏱ Time & Space Complexity

| Operation | Time | Notes |
| --- | --- | --- |
| `LRUCache::Get` | **O(1)** average | Hash lookup + pointer relinking |
| `LRUCache::Put` | **O(1)** average | Includes eviction when full |
| Eviction | **O(1)** | Always removes the `head` node |
| `HashMap::Put / Get / Remove` | O(1 + α) | α = load factor. The cache uses `capacity` buckets for at most `capacity` keys, so α ≤ 1 |
| `LRUCache::Display` | O(n) | Walks from back to head |

**Space:** O(capacity) for the cache. The simulated disk adds O(200).

---

## 🚀 Getting Started

### Prerequisites

- **Windows 10/11**
- **Visual Studio 2022** with the **"Desktop development with C++"** workload (platform toolset `v143`)

### Option 1: Visual Studio (recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/omargomah/LRU_Cache.git
   ```
2. Open **`LRU_Cache/LRU_Cache.sln`** in Visual Studio 2022.
3. Choose a configuration: `Debug` or `Release`, and `x64` or `x86`.
4. Press **`Ctrl + F5`** to build and run without debugging.

### Option 2: Command line (g++ / clang)

The code uses only standard C++ headers (`<iostream>`, `<thread>`), so it can also be built outside Visual Studio:

```bash
cd LRU_Cache/LRU_Cache
g++ -std=c++17 -pthread LRU_Cache.cpp -o lru_cache
./lru_cache
```

---

## 💻 Usage & Sample Run

When the program starts, it creates a `VirtualMemoryManager` with **3 RAM frames** and a **disk of 200 pages**. Page `i` stores the value `i * 10`.

- Enter a page ID from **0 to 199** to access it.
- Enter **`-1`** to quit.

```
                                          Virtual Memory Simulation

Enter Page ID (0-199) or -1 to quit: 1

[CPU Request]: Accessing Page 1...
>> Result: PAGE FAULT! Page 1 not in RAM.
   (Simulating custom HashMap Disk Read - 200ms) ..........
Page 1 loaded into RAM.
------------------------------------------
STATS | Total Requests: 1 | Faults: 1| Hits: 0 | Hit Rate: 0%
------------------------------------------
[ RAM Content (Top:Back/Newest -> Bottom:Head/Oldest) ]:
[Page 1: 10]

...  (pages 2 and 3 are loaded the same way)

Enter Page ID (0-199) or -1 to quit: 1

[CPU Request]: Accessing Page 1...
>> Result: PAGE HIT. Data: 10 (Fetched from RAM)
------------------------------------------
STATS | Total Requests: 4 | Faults: 3| Hits: 1 | Hit Rate: 25%
------------------------------------------
[ RAM Content (Top:Back/Newest -> Bottom:Head/Oldest) ]:
[Page 1: 10]
[Page 3: 30]
[Page 2: 20]

Enter Page ID (0-199) or -1 to quit: 4

[CPU Request]: Accessing Page 4...
>> Result: PAGE FAULT! Page 4 not in RAM.
   (Simulating custom HashMap Disk Read - 200ms) ..........
Page 4 loaded into RAM.
------------------------------------------
STATS | Total Requests: 5 | Faults: 4| Hits: 1 | Hit Rate: 20%
------------------------------------------
[ RAM Content (Top:Back/Newest -> Bottom:Head/Oldest) ]:
[Page 4: 40]
[Page 1: 10]
[Page 3: 30]
```

Page **2** was the least recently used, so it was evicted to make room for page **4**.

---

## 📚 API Reference

### `LRUCache`

```cpp
LRUCache cache(2);        // capacity = 2

cache.Put(1, 10);
cache.Put(2, 20);

cache.Get(1);             // returns 10  → key 1 becomes most recently used
cache.Put(3, 30);         // cache full  → evicts key 2 (least recently used)

cache.Get(2);             // returns -1  (not found)
cache.Display();          // prints contents from newest to oldest
```

| Method | Description |
| --- | --- |
| `LRUCache(int capacity)` | Creates a cache that holds up to `capacity` items |
| `int Get(int key)` | Returns the value (and marks it as most recently used), or `-1` if missing |
| `void Put(int key, int value)` | Inserts or updates a key, evicting the LRU item if full |
| `void Display()` | Prints all cached pages from newest to oldest |

### `HashMap<K, V>`

| Method | Description |
| --- | --- |
| `HashMap(int cap)` | Creates `cap` buckets |
| `void Put(K key, V value)` | Inserts or updates a key |
| `V Get(K key)` | Returns the value, or `NULL`/`0` if missing |
| `void Remove(K key)` | Deletes a key if it exists |

### `VirtualMemoryManager`

| Method | Description |
| --- | --- |
| `VirtualMemoryManager(int capacity)` | RAM with `capacity` frames and a 200-page disk |
| `void AccessPage(int pageId)` | Simulates a CPU request (hit or fault) and prints statistics |
| `void DisplayStats()` | Prints requests, faults, hits, hit rate and RAM contents |

---

## 📁 Project Structure

```
LRU_Cache/
├── README.md                         # Project documentation
├── DS_REPORT.docx                    # Full project report
└── LRU_Cache/
    ├── LRU_Cache.sln                 # Visual Studio solution
    └── LRU_Cache/
        ├── LRU_Cache.cpp             # All source code (data structures + simulation + main)
        ├── LRU_Cache.vcxproj         # Visual Studio C++ project
        ├── LRU_Cache.vcxproj.filters # Solution Explorer filters
        └── LRU_Cache.vcxproj.user    # Local user settings
```

`LRU_Cache.cpp` is organized into `#pragma region` blocks:

| Region | Contents |
| --- | --- |
| Single Linked List Implementation | `SingleLinkedList<T>` |
| HashMap Implementation | `KeyValuePair<K,V>`, `HashMap<K,V>` |
| LRU Cache Implementation | `DoubleNode`, `LRUCache` |
| Simulation of Virtual Memory Management | `VirtualMemoryManager` |
| `main()` | Interactive console loop |

---

## ⚠️ Known Limitations

- **Keys must be non-negative integers.** The hash function is `key % capacity`, so a negative key would produce a negative bucket index.
- **`-1` means "not found"**, so `-1` cannot be stored as a value in the cache.
- **Fixed bucket count.** The hash map does not resize or rehash.
- **Not thread-safe.** There is no locking around cache operations.
- **Non-numeric input** at the prompt (for example letters) is not handled and can cause an endless loop.
- The disk delay message says *200ms*, but the animation actually waits about **500 ms** (10 × 50 ms).

---

## 🔮 Future Improvements

- [ ] Add unit tests (e.g. GoogleTest or Catch2)
- [ ] Make `LRUCache` generic: `LRUCache<K, V>`
- [ ] Use `std::optional<V>` instead of the `-1` sentinel
- [ ] Add dynamic resizing / rehashing to `HashMap`
- [ ] Add a thread-safe version (`std::mutex` / `std::shared_mutex`)
- [ ] Add TTL (time-to-live) expiration
- [ ] Compare LRU with **FIFO**, **LFU** and **Optimal** page replacement
- [ ] Benchmark against `std::unordered_map` + `std::list`
- [ ] Validate user input and support negative keys
- [ ] Add a `.gitignore` for the `.vs/` and `x64/` build folders
- [ ] Add CMake support for cross-platform builds

---

## 🎯 Learning Objectives

This project covers:

- Cache replacement policies (LRU) and **page replacement** in operating systems
- **Hash tables** with separate chaining and collision handling
- **Singly** and **doubly** linked lists, plus pointer manipulation
- **C++ templates** and generic programming
- Manual **memory management** (`new` / `delete`, destructors)
- **Time complexity** analysis and choosing data structures for O(1) operations
- System design fundamentals (RAM vs. disk, hit rate, page faults)

---

## 📄 Project Report

The full report is in [`DS_REPORT.docx`](DS_REPORT.docx). It covers the design, implementation and results of the project.

---

## 👥 Authors

| Name | GitHub |
| --- | --- |
| **Omar Gomah** | [@omargomah](https://github.com/omargomah) |
| **Abdullah Said** | [@AbdullahSaied52](https://github.com/AbdullahSaied52) |
| **Abdullah Adel** | [@abdoo-badran](https://github.com/abdoo-badran) |
| **Essam Mohammed** | [@essam1234567890](https://github.com/essam1234567890) |

🎓 *Computer & Communications Engineering students, Benha Faculty of Engineering.*
Developed for the **Data Structures and Algorithms** course.

---

<div align="center">

⭐ If you found this project helpful, consider giving it a star!

</div>
