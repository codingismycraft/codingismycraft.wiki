# Partitioning

By `partitioning` we refer in a procedure that receives an array that is been re-arragnged in such a way as having one of it item placed in such a way that all of the items on the left are less than it while all of the items in the right are larger than it.

**Example of partitioning**

Let's assume the array: 

```
[2, 1, 3, 9, 8, 7]
```

A partition of it is the following:

```
[2, 1, 3, 7, 8, 9]
```

note that at index `3` we have the value `7` which 'breaks' the array to lower and larger than it sub-arrays.

The following picture helps to understand better what is meant here:

<img src="https://user-images.githubusercontent.com/67707281/123842628-fc2bcb80-d8de-11eb-9596-8accf33d5909.gif" width="480">

### Implementing a partioning algorithm in python

The signature of the partition function can be the following:

```python
def partition(v, low, hi):
    """Partition a portion of the passed in array.

    :param list v: The list to partition.
    :param int low: The first index of the portion to partition.
    :param int hi: The last index of the portion to partition.

    :return: The index of the partitioned element.
    :rtype: int
    
    :raise: ValueError.
    """
    if low > hi or hi >= len(v):
        raise ValueError("Invalid range was passed to partition function.")

    if low == hi:
        return low

    index = low

    while low < hi:
        if v[low] < v [hi]:
            swap(v, index, low)
            index += 1
        low += 1

    if v[index] >= v[hi]:
        swap(v, index, hi)

    return index
```

It is important to know that this function on top of its return value it also has a `side effect` since it changes the sequence of the elements in the passed in list; doing so allows the alogrithm to rearange the array `in-place` without the need of additional memory allocations.


