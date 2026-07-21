# B-Tree Key-Value Store Class

A Python implementation of an in-memory key-value store built on a custom B-tree data structure. This project features efficient point lookups, insertions, updates, and fast range queries by leveraging node splitting and optimized tree traversal.

---

## 🔑 Key Features

* **Custom B-Tree Engine:** Implements node splitting and balanced tree mechanics to maintain $O(\log n)$ efficiency.
* **Full CRUD Operations:** Supports key-value addition, value updates on duplicate keys, and point lookups.
* **Range Query Support:** Rapidly retrieves all key-value pairs within a specified range `[range_start, range_end]`.
* **Verified Correctness:** Includes automated unit testing and randomized cross-validation against Python’s native `dict`.

---

## 🛠️ Performance & Complexity

| Operation | Time Complexity |
| --- | --- |
| **Lookup (`get`)** | $O(\log n)$ |
| **Insert / Update (`add`)** | $O(\log n)$ |
| **Range Query (`range_query`)** | $O(\log n + k)$ *(where k is the number of matching keys)* |

---

[![KVStore Class Image](kvstore-class-image.png)](https://colab.research.google.com/drive/113mOE_FVJ4fhYG-NHgOc4AA_q6EQNm28?usp=sharing)

View this project live on Google Colab [here](https://colab.research.google.com/drive/113mOE_FVJ4fhYG-NHgOc4AA_q6EQNm28?usp=sharing)
