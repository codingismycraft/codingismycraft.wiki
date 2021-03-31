### What is a Heap

**Complete tree**

A binary tree is filled from left to right without leaving any "empty" slots.

Example of a complete tree:

<img src="https://user-images.githubusercontent.com/67707281/113202388-afc9e480-9238-11eb-8108-6768daa86e41.png" width="480">

Example of a non complete tree:

<img src="https://user-images.githubusercontent.com/67707281/113202777-31ba0d80-9239-11eb-82be-c593702095a4.png" width="480">



**Heap**

A Complete Tree containing nodes that all of their descendants are either larger (MinHeap) or smaller (MaxHeap) than their descendands.

Example of a MaxHeap:

<img src="https://user-images.githubusercontent.com/67707281/113203244-c886ca00-9239-11eb-961d-a3b1a457b40c.png" width="480">



**Representing a complete tree as an array**

A complete tree can be stored as an array assuming that each layer is added sequentialy.

Example 

The following heap:

<img src="https://user-images.githubusercontent.com/67707281/113203701-5b276900-923a-11eb-9396-be95d1fea575.jpeg" width="580">

Can be represented with the following array:

<img src="https://user-images.githubusercontent.com/67707281/113205645-857a2600-923c-11eb-9e24-bd99381cf2ab.png" width="580">

Note that for any item in the array we can get the index of its parent using the following code:

```python
def get_parent(index):    
    if index <= 0:
        return -1
    elif index % 2 == 0:
        return index // 2 - 1
    else:
        return index // 2
```

And we can also get the children indexes for a parent using the following code:

```python
def children(index):
    left = index * 2 + 1
    right = 2 * (index + 1)
    return left, right
```

### Adding a value to a heap

