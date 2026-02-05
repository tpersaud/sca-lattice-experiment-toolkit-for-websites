# Linked Lists

Node-based structure with O(1) insert/delete.

---

## Types

### Singly Linked

```
[data|next] → [data|next] → [data|null]
```

### Doubly Linked

```
null ← [prev|data|next] ↔ [prev|data|next] → null
```

---

## Operations

| Operation | Singly | Doubly |
|-----------|--------|--------|
| Access by index | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Insert at tail | O(n) or O(1)* | O(1) |
| Insert after node | O(1) | O(1) |
| Delete head | O(1) | O(1) |
| Delete tail | O(n) | O(1) |
| Delete given node | O(n) | O(1) |
| Search | O(n) | O(n) |

*O(1) if tail pointer maintained

---

## Implementation

```typescript
class ListNode<T> {
  constructor(
    public value: T,
    public next: ListNode<T> | null = null
  ) {}
}

class LinkedList<T> {
  private head: ListNode<T> | null = null;
  private tail: ListNode<T> | null = null;
  private _size = 0;

  get size() { return this._size; }

  // O(1)
  prepend(value: T): void {
    const node = new ListNode(value, this.head);
    this.head = node;
    if (!this.tail) this.tail = node;
    this._size++;
  }

  // O(1) with tail pointer
  append(value: T): void {
    const node = new ListNode(value);
    if (this.tail) {
      this.tail.next = node;
    } else {
      this.head = node;
    }
    this.tail = node;
    this._size++;
  }

  // O(n)
  find(value: T): ListNode<T> | null {
    let current = this.head;
    while (current) {
      if (current.value === value) return current;
      current = current.next;
    }
    return null;
  }

  // O(1)
  removeHead(): T | null {
    if (!this.head) return null;
    const value = this.head.value;
    this.head = this.head.next;
    if (!this.head) this.tail = null;
    this._size--;
    return value;
  }

  *[Symbol.iterator](): Generator<T> {
    let current = this.head;
    while (current) {
      yield current.value;
      current = current.next;
    }
  }
}
```

---

## Common Patterns

### Reverse List

```javascript
function reverse(head) {
  let prev = null;
  let current = head;
  while (current) {
    const next = current.next;
    current.next = prev;
    prev = current;
    current = next;
  }
  return prev;
}
```

### Detect Cycle (Floyd's)

```javascript
function hasCycle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

### Find Middle

```javascript
function findMiddle(head) {
  let slow = head, fast = head;
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
  }
  return slow;
}
```

---

## When to Use

✅ **Use linked lists when:**
- Frequent insert/delete at known position
- Don't need random access
- Implementing stacks/queues

❌ **Avoid linked lists when:**
- Need random access by index
- Memory is constrained (node overhead)
- Cache performance matters

---

## See Also

- `arrays.md` — Better for random access
- `stacks-queues.md` — Built on linked lists
