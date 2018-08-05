# Add code to the script package

To add code in the game files is very simple.
Just remember that adding code only works with files in the user's map folder
and the following files:
- user_aliases.csv

(If the file in your package is not present in the list above, the file will be copied and overwritten)

So, let's imagine that I want to add some code in the user_aliases.csv.

I create these folders: share\raw\sound\aliases\
and I create a file user_aliases.csv

inside this file I will add these lines:
'# Hello :)'                                                      
'# ToWolf'                                                      

These lines will be added to the file (at the end of the file) when importing the script.

But imagine that I want to add code in the .zone file of the user?

I create these folders: usermaps\{usermap}\zone_source\
then I create a file {usermap}.zone

/!\ {usermap} is replaced by the name of the map when importing the package /!\

So the contents of the .zone file will be added to the .zone of the user's map!