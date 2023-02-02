> languages = ["Python", "Perl", "Ruby", "Go", "java", "C"]

> lengths = [len(language) for language in languages]

> print(lengths)

#### The above will print the length of each language

> z = [x for x in range(0,101) if x % 3 == 0]

print(z)


# Simple list comprehension

#### The following compacts several lines of code into one line.
#### it tells python to start on 1*2, for every 1 count in a range 
#### (for loop is 1*2, 2*2, 3*2...), going up to 10

> print([x*2 for x in range(1,11)])


### List Comprehension with conditional

#### This code tells python to spit back a list in a range of numbers divisible by 10

print([x for x in range(1,101) if x % 10 == 0])

#### if you're going based on a user generated number...

> def numberlist(n):

   >> return [x for x in range(1, n+1) if x % 10 == 0]

   >>print(numberlist(20)) 

#### ^^ this generates [10,20]

#### To generate a list of squares from a user generated number to another:

> def squares(start, end):
    
    >> return [n**2 for n in range (start, end+1)]
    
> print(squares (5,7))