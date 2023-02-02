## ITERATING OVER LISTS AND TUPLES

### we generate a list
> animals = ["Lion", "Zebra", "Dolphin", "Monkey"]
> chars = 0
> for animal in animals:
    >> chars += len(animal)
    
> print("Total Characters: {}, Average Length: {}".format(chars,chars/len(animals)))

### The above code runs a loop of every item in the list, and increases a 
### character counter based on the length of a single item in the list
### then it prints total characters and average length, using .format method to
### replace values in brackets

>>>>> NOW

### the Enumerate function will return both the index number and cooresponding item
### Every time you use enumerate, you have to use two values.

> winners = ["Ashley", "Dylan", "Reese"]
> for index, person in enumerate(winners):
    >>print("{} - {}".format(index+1, person))
    
### to create a new list that joins things from two different tuples

> def full_emails(people):
    >>result = []
    >>for email, name in people:
        >>>result.append("{} <{}>".format(name, email))
    >>return result

> print(full_emails([("Alex@example.com", "alex Jones"), ("joe@example.com", "Joey Cloey")]))

### Above will spit out "alex Jones <Alex@example.com>"
    
    
    