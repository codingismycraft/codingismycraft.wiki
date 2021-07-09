[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/P0qHEk_xafo/0.jpg)](https://www.youtube.com/watch?v=P0qHEk_xafo)

<iframe width="420" height="315"
src="https://www.youtube.com/embed/P0qHEk_xafo">
</iframe>


## The problem

We have a set of items; each item have a **weight** and a **value**

We also have a container that can carry up to a specific **total weight** (let's call this **capacity**).

The objective is to find the collection of items that can fit in the container (meaning their total **weight** will be less or equal to the **capacity** of the container) while maximizing the **total value**.

Each item can either be contained or not (meaning we cannot use fractional quantities).

## An example of a brutal solution

Assume we have the following items:

|index|weight    |      value    |
|-----|----------|:-------------:|
|1    | 8 Kg     |     $17       |
|2    | 4 Kg     |     $12       |
|3    | 3 Kg     |     $6        |
    
and a **bag** that can hold up to **10 Kg**

All the possible combinations that we can have from the given items are the following:

|Items|total weight         |total value    |
|----------|----------------|:-------------:|
|1         |   8kg          |  $17          |
|2         |   4Kg          |  $12          |
|3         |   3Kg          |  $6           |
|1 - 2     |  12Kg          |  $29          |
|1 - 3     |  11Kg          |  $23          |
|2 - 3     |   7Kg          |  $18          |
|1 - 2 - 3 |  19Kg          |  $35          |

While if we remove the combinations that exceed the **capacity** and sort
them by total_value of the bag we are getting the following:

|Items|total weight         |total value    |
|----------|----------------|:-------------:|
|2 - 3     |   7Kg          |  $18          |
|1         |   8kg          |  $17          |
|2         |   4Kg          |  $12          |
|3         |   3Kg          |  $6           |


So, the combination that maximizes **total value** while not
exceding the **capacity** of the bag consists of the items: **2** and **3**.

## Analysis of the example

In our example we have three items which result in eight possible
combinations of them (including the empty set which is not part of
the above solution).

Assuming we have **n** items it is easy to realize that all the possible combinations are given by
the following formula: ![CodeCogsEqn](https://user-images.githubusercontent.com/67707281/124660861-c6ee2300-de74-11eb-99e6-eb12cfead8c6.gif)
as can be seen in the following table:

|Item1 |Item2 |Item3 |
|----|-----|-----|
|0   |   0 |  0  |
|0   |   0 |  1  |
|0   |   1 |  0  |
|1   |   0 |  0  |
|0   |   1 |  1  |
|1   |   0 |  1  |
|1   |   1 |  0  |
|1   |   1 |  1  |

It is obvious that this solution does not scale well since its
complexity is very high and it will result in very slow running
times. 

The solution to a faster algorithm is based in what is called 
**dynamic programming** which is based on the **memoization** 
of previous results using the technique that is described next.

## Description of effective Knapsak solution

Similarly to the previous example let's assume a maximum
capacity of 10kg and the following items (sorted by weight):

|index|weight    |      value   |
|-----|----------|:------------:|
|1    | 1 Kg     |     $2       |
|2    | 3 Kg     |     $6       |
|3    | 4 Kg     |     $12      |

and assume that we have 11 bags, one for each 
**discreet** weight as can be seen here:

![bags](https://user-images.githubusercontent.com/67707281/124663097-a4113e00-de77-11eb-80ed-22a3a47cd150.png)


**_Note that the weight of each bag is the same as its 0-based index if we see them as a list._**

**Processing the first item**

Now let's pretend that we only have the first item of our 
list which weighs 1kg having a value of $2 and try to insert it 
to all the bags that it fits into.

This can be seen schematically in this picture (green bags can hold the item):

![bags-12](https://user-images.githubusercontent.com/67707281/124693142-e7d26a80-deac-11eb-817d-5504944a2938.png)

As we can see the first bag which has a capacity of 1
can hold the item; adding it to the bag increases the
value by $2 and decreases the remaining capacity to 0.
(The same process is repeated for all the bags).

**Processing the second item**

Now let's use the second item which has a weight of 3kg
and value of $6.

![bags-13](https://user-images.githubusercontent.com/67707281/124693174-f751b380-deac-11eb-89e7-5963d68872de.png)

For the bags with capacity from 0kg to 2kg nothing changes since the item
weights 3Kg and cannot fit.

When we reach the bag with capacity 3kg the item can fit.

Since its value is $6 which is larger than the existing $2 then we
remove the previous item and add the new one.

Moving forward we reach the bag with capacity 4Kg which has
the first item inside meaning that its value is $2 and its
capacity is 3Kg (4 - 1). Since the new item weights 3Kg it means
that we can add it to the bag which now will have a value of $8; the
rest of the bags follow the same logic.

**Processing the third item**

Finally, lets process the last available item:

![bags-14](https://user-images.githubusercontent.com/67707281/124791686-484bc100-df1a-11eb-8193-715540402fa4.png)

The next step is to add the item with weight 4Kg and value $12.

Iterating though the bags things do not change until we reach the
bag with capacity 4kg. There since the bag has value $8 we remove
from it the contained items and insert the current one giving a 
value of $12.

Going to the next item which has capacity of 5Kg its existing value
is $8; note that the current item has a value of $12 and if we add it
as we did before we still have a remaining capacity of 1Kg (5Kg - 4Kg).
Since we already have a bag with capacity $1 which holds an item with
weight 1Kg and value $2 we utilize the remaining capacity and add this
item to the current bag which brings it to a value of $14 and remaining
capacity of 0Kg. After this we continue the iteration following the
same logic.

The next interesting thing happens when we reach the bag with capacity
7Kg.  As before the current item fits in the bag and has a larger
value than what is already contained in it (12Kg > 8Kg) so we go ahead
and remove the existing items and replace them with the new one.

At this point the bag has a value of $12 and a remaining capacity
of 3Kg (7Kg-4kg); as we did before we can use this capacity by adding
to it the item we currently have in the bag with capacity 3Kg which 
has a value $6 and weight 3Kg.  Doing so we result in a bag with value
$18 and remaining capacity 0Kg.

Following the same iteration, the next bag to fill has a capacity of 8Kg
and an value of $8 so we can substitute its contents with the current
item which has a value $12 and a weight of $4. After we do so the value
becomes $12 and the remaining capacity 4Kg; as we did before we add the
items from the bag with capacity 4Kg and value of $8 which brings the 
value to $20 and the remaining capacity to $2Kg.  

Repeating to the end of the available bags there are no more changes
so the maximum value we can get is $20.


## Input and output for a knapsack solver

Now that we have an understanding of an empirical solution let's express
it as an algorithm that conforms to the following input and output:

**Input**

    * A list of items having two properties: weight and value.
    
    * A bag having one property: maximum_capacity

**Output**

    A subset of the list items conforming to the following constraints:

        * Total weight is less that the maximum capacity of the bag
        
        * The total value of the items is the maximum possible

## Algorithm using dynamic programming

Add a sudo item having weight and value set to 0.

Sort items by weight.

Create a two dimentional table with a row for each item and a column for each weight from 0 to the capacity (inluding it) as can be seen here:

![bags-15](https://user-images.githubusercontent.com/67707281/124991751-10bf4080-e010-11eb-9d38-9897cc84f570.png)

Start updating the table (lets call it **bags**) from the first
item (index 1) to the last and for each row iterate though all
the **bags**.

Update a **bags** value following the following logic:

It the item's weight is more than the **bags** index, this
means that it does not fit so use the exiting value (which
was assigned from the previous item).

If the item's weight is less or equal tothe **bags** index, this
means that it fits so take the maximum value from the following 
two:

The existing value (was assigned from the previous item).

The value of adding the current item and filling the leftover
capacity using the value that corresponds to the previously
assigned value for the left over weight.


To update item i, j where i is them item and j the bag:

```
If item[i].weight > j:
    Bag[i,j] = Bag[i-1, j]
else:
    remaining_capacity = j - item[i].weight
    v1 = item[i].v + Bag[i-1, remaining_capacity]
    Bag[i,j] = max(v1, Bag[i-1, j])
```

## Python Implementation 

```python
def solve_knapsack(weight, value, capacity):
    """Solves the knapsack problem.

    :param list weight: A list of integers representing item weights.
    :param list value: A list of integers representing item values.
    :param int capacity: The maximum capacity of the knapsack bag.
    
    :returns: The maximum value that can fit in the bag.
    :rtype: int
    """
    assert len(weight) == len(value), "Weights and values do not match."

    # Add a dummy item with weight and value set to 0.

    weight = weight + [0]
    value = value + [0]

    number_of_items = len(weight)

    # Sort the items by weight
    items = [(w, v) for w, v in zip(weight, value)]
    items.sort(key=lambda item: item[0])

    weight, value = [], []

    for w, v in items:
        weight.append(w)
        value.append(v)

    # Create a two dimensional array; cols represent smaller bags which
    # capacity starting from 0 to capacity while rows represent each item:
    bags = [[0] * (capacity + 1) for _ in range(0, number_of_items)]

    for item_index in range(1, number_of_items):
        w = weight[item_index]
        v = value[item_index]
        for bag_index in range(1, capacity + 1):
            current_capacity = bag_index
            if w > current_capacity:
                # Does not fit, use previous
                bags[item_index][bag_index] = bags[item_index-1][bag_index]
            else:
                # Lets see if adding the item and filling the bag
                # results to a larger value from the previous
                # (We should use the larger of the two!
                v1 = v + bags[item_index-1][current_capacity - w]
                v2 = bags[item_index-1][bag_index]
                bags[item_index][bag_index] = max(v1, v2)
    return bags[-1][-1]
```
## An example of the dynamic solution

Given the following items:

|weight    |      value    |
|----------|:-------------:|
| 8 Kg     |     $17       |
| 4 Kg     |     $12       |
| 3 Kg     |     $6        |
| 5 Kg     |     $12       |
| 1 Kg     |     $2        |

And following the algortithm that is describe above we end up with the following 
**bags** table:

![knapsack-table-1](https://user-images.githubusercontent.com/67707281/125003761-ec6e5e80-e025-11eb-9c15-bb5eea4d6842.png)

The last item which (with the red background) is the solution of the problem in terms of the maximum value that consists of items that can fit in the bag.



## Finding the items subset that maximizes the value

Now, although we have the maximum value that can be carried we still
have not solved our problem entirely.  What we are missing it the 
items that are contained in the bag.  To find them we can follow
this steps:

Check the previous value in the **same** bag; in our case this value is
26 which is the same as the last item.  Note that this means that the 
last item is NOT contained in the bag, so let's make the previous 
value the current one (in this case we are talking about the item
in the (5, 10) position of table.

Follow the same approach for the new current item (5, 10) we notice that
its previous value is 20 which is less than 26 thus the item was included
in the best solution. So, by now we know that the contents of the bag are

running_solution = [Item[4]] while its weight is 5.

Since the total capacity of the bag is 10 we can see that the rest of
the items in the solution must be coming from the bag with weight 10 - 5 = 5.

or

solution = running_solution + solution(5)

so we move the current item to (3, 5) which has the value 14 and continue
the same procedure until the total value of the running solution 
reaches the maximum value which we already know that it is 26.

At this point the contents of the running_solution will be the items 
subset that we are looking for.

This procedure can be seen schematically here:

![items-selection](https://user-images.githubusercontent.com/67707281/125007378-0f9d0c00-e02e-11eb-9339-317ecdbb01ac.png)

From the above picture we see that the selected items are:

|index|Value    |      Weight    |
|-----|---------|:--------------:|
|1    | 2       |     1          |
|3    | 12      |     4          |
|4    | 12      |     5          |

Adding up their values we get 26 which is what we are expecting
while adding up the weights we get 10 which equal the maximum
capacity of the knapsack.

## Complexity

**Time Complexity**

Since we are iterating though all of the elements of the N x M table the **time** complexity of the dynamic solution will be:

 ![CodeCogsEqn (2)](https://user-images.githubusercontent.com/67707281/125008813-4d4f6400-e031-11eb-87c5-2fa8675d869f.gif)
 

**Space Complexity**

Since we are allocating an N X M table the **space** complexity will be:

 ![CodeCogsEqn (2)](https://user-images.githubusercontent.com/67707281/125008813-4d4f6400-e031-11eb-87c5-2fa8675d869f.gif)



