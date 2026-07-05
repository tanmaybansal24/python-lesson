# **Loops and Iteration**
2. **Repeated Steps** - *Loops (repeated steps) have iteration variables that*
                        *change each time through a loop. Often these iteration*
                        *variables go through a sequence of numbers*
Program:                               Output:
n = 5                                   5
while n > 0 :                           4
 print(n)                               3
 n = n – 1                              2
print('Blastoff!')                      1
print(n)                                Blastoff!
                                        0
3. **An Infinite Loop** - 
n = 5
while n > 0 :
 print('Lather')
 print('Rinse')
print('Dry off!')
4. **Breaking Out of a Loop**
        • The break statement ends the current loop and jumps to the
          statement immediately following the loop
        • It is like a loop test that can happen anywhere in the body of the
          loop
          while True:
            line = input('> ')
            if line == 'done' :
            break
            print(line)
            print('Done!')
5. **Finishing an Iteration with continue** - The continue statement ends the                                           current iteration and jumps to the
top of the loop and starts the next iteration
while True:                            > hello there
 line = input('> ')                    hello there
 if line[0] == '#' :                   > # don't print this
 continue                              > print this!
 if line == 'done' :                   print this!
 break                                 > done
 print(line)                           Done!
print('Done!')
6. **Indefinite Loops**
      • While loops are called “indefinite loops” because they keep
      going until a logical condition becomes False
      • The loops we have seen so far are pretty easy to examine to
      see if they will terminate or if they will be “infinite loops”
      • Sometimes it is a little harder to be sure if a loop will terminate
7. **Definite loop** - Quite often we have a list of items of the lines in a file 
effectively a finite set of things
      • We can write a loop to run the loop once for each of the items in
      a set using the Python for construct
      • These loops are called “definite loops” because they execute an
      exact number of times
      • We say that “definite loops iterate through the members of a set
8. **A Simple Definite Loop** - Definite loops (for loops) have explicit iteration variables that change each time through a loop. These iteration variables move through the sequence or set.
for i in [5, 4, 3, 2, 1] :
 print(i)
print('Blastoff!')
                   **output**
                   5
                   4
                   3 
                   2
                   1
                   Blastoff!
                   
                   Looking at in........
                   • The iteration variable
                     “iterates” through the
                     sequence (ordered set)
                    • The block (body) of code is
                     executed once for each
                     value in the sequence
                    • The iteration variable moves
                     through all of the values in
                     the sequence
9. **A Definite Loop with Strings**
friends = ['Joseph', 'Glenn', 'Sally']                   Happy New Year: Joseph
for friend in friends :                                  Happy New Year: Glenn
 print('Happy New Year:', friend)                        Happy New Year: Sally
print('Done!')                                           Done!
10. **Loop Idioms**: What We Do in Loops
                Even though these examples are simple,
                the patterns apply to all kinds of loops
11. **Making “smart” loops** - The trick is “knowing” something about the whole loop when you are stuck writing code that only sees one entry at a time
*Set some variables to*
*initial values*
**for thing in data:**
*Look for something or*
*do something to each*
*entry separately,*
*updating a variable*
Look at the variables
12. **Looping Through a Set**
print('Before')
for thing in [9, 41, 12, 3, 74, 15] :
 print(thing)
print('After')
13. **Finding the Largest Value** - We make a variable that contains the largest value we have seen so far. If the current number we are looking at is larger, it is the new largest value we have seen so far
largest_so_far = -1
print('Before', largest_so_far)
for the_num in [9, 41, 12, 3, 74, 15] :
 if the_num > largest_so_far :
 largest_so_far = the_num
 print(largest_so_far, the_num)
print('After', largest_so_far)
# More Loop Patterns
14. **Counting in a Loop**- To count how many times we execute a loop, we introduce a counter variable that starts at 0 and we add one to it each time through the loop.
zork = 0                                        Before 0
print('Before', zork)                           1 9
for thing in [9, 41, 12, 3, 74, 15] :           2 41
 zork = zork + 1                                3 12
 print(zork, thing)                             4 3
print('After', zork)                            5 74
                                                6 15
                                                After 6
15. **Summing in a Loop** - To add up a value we encounter in a loop, we introduce a sum variable that
starts at 0 and we add the value to the sum each time through the loop
zork = 0                                        Before 0
print('Before', zork)                           9 9
for thing in [9, 41, 12, 3, 74, 15] :           50 41
 zork = zork + thing                            62 12
 print(zork, thing)                             65 3
print('After', zork)                            139 74
                                                154 15
                                                After 154
16. **Finding the Average in a Loop** - An average just combines the counting and sum patterns and
divides when the loop is done
count = 0                                       Before 0 0
sum = 0                                         1 9 9
print('Before', count, sum)                     2 50 41
for value in [9, 41, 12, 3, 74, 15] :           3 62 12
 count = count + 1                              4 65 3
 sum = sum + value                              5 139 74
 print(count, sum, value)                       6 154 15                       
print('After', count, sum, sum / count)         After 6 154 25.666
17. **Filtering in a Loop** - We use an if statement in the loop to catch / filter the values we are looking for
print('Before')                                  Before
for value in [9, 41, 12, 3, 74, 15] :            Large number 41      
 if value > 20:                                  Large number 74
 print('Large number',value)                     After
print('After')
18. **Search Using a Boolean Variable** - If we just want to search and know if a value was found, we use a variable that starts at False and is set to True as soon as we find what we are looking for
found = False                                    Before False 
print('Before', found)                           False 9
for value in [9, 41, 12, 3, 74, 15] :            False 41
 if value == 3 :                                 False 12
 found = True                                    True 3
 print(found, value)                             True 74
print('After', found)                            True 15
                                                 After True
19. **How to Find the Smallest Value** - How would we change this to make it find the smallest value in the list?
We still have a variable that is the smallest so far. The first time through the loop smallest is None, so we take the first value to be the smallest
smallest = None
print('Before')
for value in [9, 41, 12, 3, 74, 15] :
 if smallest is None :
 smallest = value
 elif value < smallest :
 smallest = value
 print(smallest, value)
print('After', smallest)
20. **The is and is not Operators** - 
      • Python has an is operator
      that can be used in logical
      expressions
      • Implies “is the same as”
      • Similar to, but stronger than
      ==
      • is not also is a logical
      operator
smallest = None
print('Before')
for value in [3, 41, 12, 9, 74, 15] :
 if smallest is None :
 smallest = value
 elif value < smallest :
 smallest = value
 print(smallest, value)
print('After', smallest)
