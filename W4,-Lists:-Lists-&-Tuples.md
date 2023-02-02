## LISTS & TUPLES

#### Tuples are immutable/unchangeable

#### write tuples using parenthetical instead of square brackets like lists 

> fullname = ('Grace', "M", "Hopper")

#### Function to return a tuple of three values

> def convert_seconds(seconds):
   >> hours = seconds // 3600 
   >> minutes = (seconds - hours * 3600) // 3600
  >>  remaining_seconds = seconds - hours * 3600 - minutes * 3600
  >>  return hours, minutes, remaining_seconds
    
> result = convert_seconds(5000)
> print(result)
    
#### in this case, (hours, minutes, remaining_seconds) is the tuple
#### it will be spit out in the print function. It will be in order.

now,

#### To split into 3 separate values, do this
> hours, minutes, seconds = result
> print(hours, minutes, seconds)
