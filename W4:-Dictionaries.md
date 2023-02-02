# WEEK4

****# DICTIONARIES****

## What is a dictionary 

#### initialize dictionary
> x = {}

#### Example dictionary below

> file_counts = {"jpg":10, "txt":14, "csv":2, "py":23}

#### The number cooresponds with the number of "STRING" files 

> file_counts["txt"]

#### means we get number back that cooresponds

>file_counts["cfg"] = 8 

#### Adds element in dictionary, with cooresponding number

>file_counts["csv"] = 17

#### Because this already exists in our original dictionary, the above will replace old values

>del file_counts["csv"]

#### will remove csv from file_counts dictionary

## ITERATING OVER DICTIONARY CONTENTS

>file_counts = {"jpg":10, "txt":14, "csv":2, "py":23}

>for extension in file_counts:
    >>print(extension)
    
    
#### The above will only print the keys (first part) in new lines.

> for ext,amount in file_counts.items():
    >>print("There are {} files with the .{} extension".format(amount, ext))

#### items() returns a tuple for each item in the DICTIONARY
#### The above code will return both the key and value. you assigned key to ext
#### and value to amount in the first line of this code

file_counts.keys()

file_counts.values()

#### returns keys or values

> for value in file_counts.values():
    >> print(values)
    
#### Analyzing amount of letters in a text

> def count_letters (text):
   >> results = {}
   >> for letter in text:
      >>>  if letter not in result:
       >>>>     result[letter] = 0 
            
       >>> result[letter] +=1
  >>  return result
    
#### for data project

> def count_verbs(lyric):
  >>  verbs = {verblist}
  >>  for word in lyric:
        
  >>>      if word not in result:
   >>>>         verb[word] = 0
            
   >>>     verb[word] +=1
        
   >> return result


## DICTIONARIES VS LISTS


#### Use dictionaries when looking for a specific element

#### lists and dictionary keys can store any value type
#### dictionary values can only be immutable shit





