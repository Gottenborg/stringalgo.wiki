## Suffix tree construction

**The Datastructure:**
The data structure that the suffix tree is saved in is a left child right sibling tree.

Each node is represented as the following:
class Node:
    def __init__(self, label, left=None, right=None):
        self.label = label
        self.left = left
        self.right = right

So each node has 3 attributes, label (The actual data), left (first child), right (siblings to the current node).

The tree starts from the root.
The attributes of the root will be: None, first child and None.

The other children of the root will be siblings to the first child.

So finding all of the children of a node, is first left, then right until None.

All of the strings will be saved as tuple pairs of a range: (s, e) {(s) start, (e) end}
Having the same number in this range, means that there is only one character.

**Construction:**
There are multiple steps to the construction. Since this is a naive approach, every single suffix will be added one at a time.

**Initial step:**
If the tree is empty, e.g. that the root has no child, then this suffix will be declared the first child, which just contains the range (0, n)

**Matching step:**
Traverse the tree all the way to the point where there is a mismatch. The mismatch is only considered, if the first letters actually match.

So a set of ranges (s1, e1) and (s2, e2) are compared to see how much matches. There are a couple of different cases:

* If s[s1]!=s[s2], then we check the sibling of that node, if we reach none then we simply add this range as a new child.

* If s[k1]!=s[k2], If there is a mismatch we feed all of this information to the Correction step. However this does not count if they end with the same match.

* If e1<k2, if the match ends due to the range of the node ending, then we check the children of that node with the remainder of the range and repeat. or if it just completely stops, so there is no child, make two new children, the first being the remainder of the range, and the second being the ending character for that first node.

* if k1>e2, if the second range runs out before, take and feed e2 to the Correction step.

**Correction step:**
Now we know there is a mismatch we need to correct the tree. Essentially we would have some k, where they pattern doesn’t work anymore, so we need to add two children. The parent must first become (s1, k), and the children will be (k, e1) and (k, e2). 

## Suffix tree search

When we have a search term that see want to match in the tree, we need to tranverse it.
First to establish that the term definitely is not in the tree, comparing the first letters of the children of the root is suffient.

Once the node containing the first letter has been found, then the remainder of the term has to be searched through that node.

For each new level we need to check the siblings to determine whether the term continues. If the siblings runout and its not matched, then the search term is not present in the tree.

If the term is matched completely, then we have established that it is present in the tree.

Here is a visual representation of how a suffix tree of Mississippi looks like.
![](http://puu.sh/otUys/7ed996961a.png)
