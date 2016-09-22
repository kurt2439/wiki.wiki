# Python
### Strings
```
s = 'A String'
```
* Strings are immutable, you cannot assign to a particular index of the string
* Raw strings do not interpret escaped characters. It just takes the text as is
```
# Don’t interpret the backslash escaped character
raw_string = r”C:\this_file.txt”
```
* You can create multi-line string assignments with 3 single or double quotes to begin and end. This also preserves whitespace
```
string = """this is a
muliple line string"""
```
* You could also break it up over multiple lines without inserting a new line character
```
string = "a string that \
is over multiple lines \
without including a new line \
until now"
```
* To check a string is empty, compare it to ""
  * All other data types can be checked by asking "if Objectname is None"
```
if str == "":
   do something
```
* Some other string methods
```
string[0:3] # Begin with index 0, end with index 2
string.lower() # All lower case
string.find("string") # Returns the starting position of "string" or -1 if not found
string.replace("target_text", "replacement_text") # Replace the target_text with replacement text in the string

string.split("<split chars>") # Returns a list
```

### Comments
Comments can be multi-line if you start and end them with either ''' or """

### Printing
* Comma's between arguments will include an automatic space, a '+' would concatenate them together
* Variable interpolation can be made easier with format
```
s1 = "dog"
s2 = "cat"
print( "The {} chases the {}".format( s1, s2 ) ) # The dog chases the cat
print( "The {1} chases the {0}".format( s1, s2 ) )  # The cat chases the dog
print( "What the {swear} are you {action} about?".format( swear="heck", action="blabbing" ) ) # What the heck are you blabbing about
```

### Functions
Syntax
```
def sum( num1, num2 ):
  """This is a docstring that allows a user to run
     help(sum) to get info on a function"""
  sum = num1 + num2
  return sum

sum = sum( 1, 2 )
```

### Lists
```
p = ['y','a','b','b','a']
p[0] -> 'y'
p[2:4] -> ['b,'b']

# Mutation can occur when a variable is 'mutable'.
# Then we have to think about other variables that point
# to the same location.
# When we set one variable to the same object as another
# that is called 'Aliasing'
q = p
p[0] = 'g'
p -> ['g','a','b','b','a']
s -> ['g','a','b','b','a']

# Lists within lists
p = [['Beatles',1940],['Offspring',1993],
     ['Green Day',1993]]
print p[1][1]

# List Operations
# List appending
<list>.append(<element>)
[0, 1, 3].append([4, 5]) -> [0, 1, 3, [4, 5]]

# Add multiple values to a list
<list>.extent([<element1>, <element2>, etc])
[0, 1, 3].extend([4, 5]) -> [0, 1, 3, 4, 5]

# Remove a specific value from a list
<list>.remove(<element_name>)

# Adding lists together however has a different effect
<list> + <list>
[0,1] + [2,3] -> [0,1,2,3]

# Instead iterate over the list like this to copy
<list2> = <list1>[:]
# OR
<list2>.extend(<list1>)

# len() outputs the number of elements in the list
# Only counts outer elements in a list (if it's a list within a list)
len(<list>)

# index returns the index in the list where the value first occurs
# If it doesn't find value, it gives an error 
<list>.index(<value>)

# 'in' returns True or False if 'value' is in the 'list'
# Or reversed output in 'not in' case...
<value> in <list>
<value> not in <list>

#'pop' mutates the list by removing and returning its last element
<list>.pop() -> element
```
### Tuples
Tuples are just list lists accept they are immutable so you cannot use methods like 'append' 'sort, or 'remove'. Otherwise you can use them more or less as you expect.
```
tuple_list = ("string1", "string2", "string3")
tuple_list2 = "string", "another_string" # By default python will create a tuple if you don't supply any enclosing bracket types. This is called 'tuple packing'
```
* You can 'unpack tuples' on the fly using multiple variables. Python knows what to do
```
var1, var2, var3 = my_three_argument_tuple
```
### Dictionaries (Hashes)
* Keys must be immutable. For instance you can have a string or an int as a key but NOT a list since you can modify a list. 
```
dictionary = { "Key":"Value", "Key1":"Value2 }
print( dictionary["Key1"] )
```
* No duplicates keys allowed. This would overwrite the previous value for the key.
```
# Methods
for key in dictionary:
  ...

del(dictionary["Key1"])

# Be careful trying to access keys that don't exist, that would be an ERROR
if "Key1" in dictionary:
  ...

# Sort the keys (temporarily, not the actual hash structure)
for key in sorted(dictionary):
  ...

# Dictionary of dictionaries
phonebook = { "Jill":{ "cell": "1111111", "home":"1112241424" }, "Tommy":{"work":"31535235"} }
print( phonebook["Jill"]["cell"] )
```

### Loops
```
for <name> in <string>:
    print name

# Range will start at 0 and end at 2
for n in range(0,3)
    print n

for n in ["a", "b", "c"]:
    ...

# continue / break
for i in range(0,3)
  if i == 3:
    break # Exit the most immediate loop
    # continue here would end this evaluation of i but continue to the next value
else # Always runs UNLESS loop was exited by a 'break'
  print("3 was not seen")
```
* You can also use "else" at the end of a while loop in the same way. 

### Working with Files
* Writing to a file
```
# Use "a" for append mode or "r" for read-only
output_file = open( "output.txt", "w" )
output_file.writelines( "a line of text." )
additional_lines = [ "Here are some other lines.", "\nThey need a new line ",
                   "if we want them on different lines" ]
# writelines can take an array of lines: 
output_file.writelines( additional_lines )
output_file.close()
```
* Reading from a file
```
input_file = open( "intput.txt", "r" )
for line in output_file.readlines():
  # Notice how we add a comma here. This prevents print() from adding a 
  # newline. 
  print( line ),
  # print( line, end="" )
  # OR add a tab
  # print( line, end="\t" )

# Magic Shortcut
with open( "input_file", "r") as my_input, open( "output_file", "a") as my_output:
  for line in my_input.readlines():
    # Easier done with the shutil package for OS specific stuff but hey...
    my_output.write( line ) 

# Read one line at a time
line = intput_file.readline()
while line != "":
  print( line )

intput_file.close()
```

### Exception Handling
* You need to catch the name of the Python Exception
```
try:
  # Some code to try
except ValueError:
  print("Was not an integer")
except ZeroDivisionError:
  print("You cannot enter 0.")
except: 
  # Catch everything else, BAD IDEA since you might cover up errors you actually want to know about
```
### OS Modules
* Investigate pathlib for object oriented paths

````
import os
import glob

path = /home/jchase/

list_of_files = os.listdir( path )

for file in list_of_files:
  if file.endswith( “.jpg” ):
    print( “found a jpg” )

# Use shell globbing 
# For more python globbing patterns see the help
glob_match = path + “*.jpg”
for match in glob.glob( glob_match ):
  print( “Another way to match a file” )

# Get all files in a path
for current_folder, subfolders, files in os.walk( path ):
  for file in files:
    # Safely put together paths
    full_path = os.path.join( current_folder, file )
    if os.path.isdir( full_path ):
      print( “Found a folder” )
    if os.path.exists( full_path ):
      # Rename files
      os.rename( full_path, full_path + “.bak” )
```
* Additional os functions
````
os.path.getsize( file )
os.remove( file )
````

### Working with CSV
```
import csv

# Open the file handle first, then open as csv
for open( “my_file.csv”, “r” ) as infile, open( “outfile.csv”, “a” ) as outfile:
  csv_in = csv.reader( in_file )
  # Skip the CSV Headers row
  next( csv_in )

  # Go through the rows
  for row in csv_in:
    # Print the 3rd column
    print( row[2] )

# Writing to a CSV file
csv_out = csv.writer( outfield )
data = [ [ “key1”, “value1” ],
             [ “key2”, “value2” ] ] 
csv.out.writerow( [ “key0”, “value0” ] )
csv.out.writerows( data )
```

### SQLite
* For other databases check out these libraries: psycopg (postgresql) or mysqldb (MySQL)
```
import sqlite3

# Create a new database and connect
connection = sqlite3.connect( "test_database.db" )
c = connection.cursor()

# Or create in the python handled way so you don't have to close and be forced to commit queries
from sqlite3.conenct( "test_databse.db" ) as connection:
   # No longer forced to use commit() except for immediate writes
   # No longer need to connection.close()

# Create a table
c.execute( "CREATE TABLE People( FirstName TEXT, LastName TEXT, Age INT )" )
# If we want the change executed immediately or at all if not using from...as 
connection.commit() 

# Be careful with quotes in SQL queries, they should be single quotes or some versions of SQL might fail
c.execute( "INSERT INTO People( 'Ron', 'Obvious', 42 )" )
# Should really be done with parameterized values like:
new_user = ( 'Ron', 'Obvious', 42 )
c.execute( "INSERT INTO People( ?, ?, ? )", new_user ) 

# Execute a block of SQL commands using executescript() and multi-line arguments
# Again, should be parameterized for INSERT, see above
c.executescript("""
                CREATE TABLE test_table1( Person TEXT, Alive BOOL )
                INSERT INTO test_table1( 'Jesus', False )
""")

# Always insert data using parameterized options to avoid hard to catch errors or injections
multi_users = (
            ('Ron', 'Stanly', 70 ),
            ('Mike', 'Foreman', 30 )
              )
c.executemany( "INSERT INTO People( ?, ?, ? )", multi_users )

# Return results with fetchall() or fetchone()
c.execute( "SELECT FirstName, LastName FROM People WHERE Age > 30" )
for row in c.fetchall():
    print( row )
    # Prints returned tuples, e.g., ( 'Ron', 'Stanly' )

while True:
    row = c.fetchone()
    if row is None:    # Remember None is how Python indicates existing but empty objects
        break
    print( row )

# Drop the table using 'IF EXISTS'
c.execute( "DROP TABLE IF EXISTS People" )

# Create a one time use database in memory
connection = sqlite3.connect(':memory:')