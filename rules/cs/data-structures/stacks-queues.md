# Stacks and Queues

LIFO and FIFO data structures.

---

## Stack (LIFO)

Last In, First Out — like a stack of plates.

```
    ┌───┐
    │ 3 │ ← top (push/pop here)
    ├───┤
    │ 2 │
    ├───┤
    │ 1 │
    └───┘
```

### Operations: O(1)

```javascript
class Stack<T> {
  private items: T[] = [];

  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  isEmpty(): boolean { return this.items.length === 0; }
  get size(): number { return this.items.length; }
}

// Or just use array directly
const stack = [];
stack.push(1);  // [1]
stack.push(2);  // [1, 2]
stack.pop();    // 2, stack = [1]
```

### Use Cases

- Undo/redo functionality
- Expression evaluation
- Backtracking algorithms
- Call stack / recursion
- Balanced parentheses checking

---

## Queue (FIFO)

First In, First Out — like a line of people.

```
    dequeue ← [1][2][3] ← enqueue
    (front)          (back)
```

### Operations: O(1)

```javascript
class Queue<T> {
  private items: T[] = [];
  private front = 0;

  enqueue(item: T): void { this.items.push(item); }
  
  dequeue(): T | undefined {
    if (this.isEmpty()) return undefined;
    const item = this.items[this.front];
    this.front++;
    // Clean up periodically
    if (this.front > 100) {
      this.items = this.items.slice(this.front);
      this.front = 0;
    }
    return item;
  }

  peek(): T | undefined { return this.items[this.front]; }
  isEmpty(): boolean { return this.front >= this.items.length; }
  get size(): number { return this.items.length - this.front; }
}

// ⚠️ Array.shift() is O(n) — avoid for queues!
const badQueue = [];
badQueue.push(1);
badQueue.shift();  // O(n) — don't do this
```

### Use Cases

- BFS traversal
- Task scheduling
- Message queues
- Print spooling

---

## Deque (Double-Ended Queue)

Insert/remove from both ends.

```javascript
class Deque<T> {
  private items: T[] = [];

  pushFront(item: T): void { this.items.unshift(item); } // O(n)
  pushBack(item: T): void { this.items.push(item); }     // O(1)
  popFront(): T | undefined { return this.items.shift(); } // O(n)
  popBack(): T | undefined { return this.items.pop(); }    // O(1)
}

// For O(1) both ends, use linked list implementation
```

---

## Priority Queue

Elements have priority; highest priority dequeued first.

```javascript
class MinHeap<T> {
  private heap: T[] = [];
  
  push(item: T): void {
    this.heap.push(item);
    this.bubbleUp(this.heap.length - 1);
  }
  
  pop(): T | undefined {
    if (this.heap.length === 0) return undefined;
    const min = this.heap[0];
    const last = this.heap.pop()!;
    if (this.heap.length > 0) {
      this.heap[0] = last;
      this.bubbleDown(0);
    }
    return min;
  }
  
  // ... bubbleUp, bubbleDown implementations
}
```

---

## Common Patterns

### Valid Parentheses

```javascript
function isValid(s: string): boolean {
  const stack: string[] = [];
  const pairs: Record<string, string> = { ')': '(', ']': '[', '}': '{' };
  
  for (const char of s) {
    if ('([{'.includes(char)) {
      stack.push(char);
    } else {
      if (stack.pop() !== pairs[char]) return false;
    }
  }
  return stack.length === 0;
}
```

### Monotonic Stack

```javascript
function nextGreaterElement(nums: number[]): number[] {
  const result = new Array(nums.length).fill(-1);
  const stack: number[] = [];  // Indices
  
  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[i] > nums[stack[stack.length - 1]]) {
      result[stack.pop()!] = nums[i];
    }
    stack.push(i);
  }
  return result;
}
```

---

## See Also

- `linked-lists.md` — Efficient queue implementation
- `../algorithms/` — BFS uses queues, DFS uses stacks
