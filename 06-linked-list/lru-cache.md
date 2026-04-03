# LRU Cache

| Field | Value |
|-------|-------|
| **LeetCode** | [#146. LRU Cache](https://leetcode.com/problems/lru-cache/) |
| **Difficulty** | Medium |
| **Topic** | Linked List |

## Intuition

An LRU (Least Recently Used) cache needs O(1) get and put. A hash map gives O(1) lookup, but we also need to track usage order to evict the least recently used item. A doubly linked list maintains this order: the most recently used item is at the head, and the least recently used is at the tail. Together, the hash map and doubly linked list give us O(1) for all operations.

## Approach

1. Use a hash map mapping keys to doubly linked list nodes.
2. Maintain a doubly linked list with dummy head and tail sentinels.
3. **get(key)**: If key exists in map, move its node to the head (most recent) and return the value. Otherwise return -1.
4. **put(key, value)**: If key exists, update value and move to head. If key is new, create a node, add to head, and insert into map. If capacity is exceeded, remove the node at the tail (LRU) and delete its entry from the map.

## Pseudocode

```
class LRUCache:
    init(capacity):
        this.capacity = capacity
        this.map = {}
        this.head = new DummyNode()  // Most recently used end
        this.tail = new DummyNode()  // Least recently used end
        head.next = tail
        tail.prev = head

    get(key):
        if key not in map:
            return -1
        node = map[key]
        removeNode(node)
        addToHead(node)
        return node.value

    put(key, value):
        if key in map:
            node = map[key]
            node.value = value
            removeNode(node)
            addToHead(node)
        else:
            node = new Node(key, value)
            map[key] = node
            addToHead(node)
            if map.size > capacity:
                lru = tail.prev
                removeNode(lru)
                delete map[lru.key]

    addToHead(node):
        node.next = head.next
        node.prev = head
        head.next.prev = node
        head.next = node

    removeNode(node):
        node.prev.next = node.next
        node.next.prev = node.prev
```

## Complexity

| | Value | Why |
|---|---|---|
| **Time** | O(1) | Both get and put are O(1) due to hash map + doubly linked list |
| **Space** | O(capacity) | At most capacity nodes stored in the map and list |

## Key Pattern Takeaway

> Combine a hash map (for O(1) lookup) with a doubly linked list (for O(1) insertion/removal and order tracking) to implement an LRU cache.

## Edge Cases

- Capacity of 1 (every new put evicts the previous entry)
- Getting a key that does not exist
- Putting a key that already exists (update, not insert)
- Operations when cache is empty
- Rapid sequence of puts exceeding capacity
