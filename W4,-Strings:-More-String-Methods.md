## MORE STRING METHODS

> "Mountains".upper()
> "Mountains".lower()

#### The above generate all caps and all lower respectively

>answer = "YES"
> if answer.lower() == "yes":
    >>print("User Said Yes")

#### Above is when it's useful

> "  yea  ".strip() 

#### Above removes white space

> "HELP ME PLEASE".count("e")

#### Above counts the amount of "e" characters in left string

> "Forest".endswith("rest")

#### Above sees if left string ends with given string

> "Forest".isnumeric()
> "12345".isnumeric()

#### above sees if string is comprised of only numbers. If it is...

> int("12345") 

#### above can convert to integer.

> " ".join(["This", "is", "a", "Phrase"])

#### above will join all items in list, and use left string as seperator

> "Hello Hello Hello How Are You".split()

#### above will split all words into list. automatically splitting by whitespace