## MODIFYING CONTENTS OF A LIST

#### Using append method to insert in a list

fruits = ["pineapple", "banana", "apple", "melon"]
fruits.append("Kiwi")

#### The above will add "Kiwi" to the list.

#### And then, 
#### Using the fruits list, we can add a new item based on the index

fruits.insert(0, "Mango")

#### To remove from a list, we can do this; 

fruits.remove("Melon")

#### It removes the string directly. You can also use pop(index)

fruits.pop(3)

#### or to change item based on index

fruits[2] = "Dragonfruit"
