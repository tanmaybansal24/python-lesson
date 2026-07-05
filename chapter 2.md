1. # Chapter 2 [conditional steps] 
2. **Conditional Steps** - 
                   Program:                                 Output          
                   x = 5                                    Smaller
                   if x < 10:                               Finish
                   print('Smaller')
                   if x > 20:
                   print('Bigger')
                   print('Finish')
3. **Comparison Operators** -
                   • Boolean expressions ask a question and produce a Yes or No result which we use to control program flow
                   • Boolean expressions using comparison operators evaluate to True / False or Yes / No
                   • Comparison operators look at variables but do not change the variables

                   Python Meaning
                   <      Less than
                   <=     Less than or Equal to
                   ==     Equal to
                   >=     Greater than or Equal to
                   >      Greater than
                   !=     Not equal                           Remember: “=” is used for assignment.
4. **One-Way Decisions** - 
                   x = 5
                   print('Before 5')
                   if x == 5 :
                   print('Is 5')
                   print('Is Still 5')
                   print('Third 5')
                   print('Afterwards 5')
                   print('Before 6')
                   if x == 6 :
                   print('Is 6')
                   print('Is Still 6')
                   print('Third 6')
                   print('Afterwards 6')
5. **Indentation**
• Increase indent indent after an if statement or for statement (after : )
• Maintain indent to indicate the scope of the block (which lines are affected
by the if/for)
• Reduce indent back to the level of the if statement or for statement to
indicate the end of the block
• Blank lines are ignored - they do not affect indentation
• Comments on a line by themselves are ignored with regard to indentation
                    increase / maintain after if or for
                    decrease to indicate end of block
                    x = 5
                    if x > 2 :
                    print('Bigger than 2')
                    print('Still bigger')
                    print('Done with 2')
                    for i in range(5) :
                    print(i)
                    if i > 2 :
                    print('Bigger than 2')
                    print('Done with i', i)
                    print('All Done')
6. **Nested Decisions** -
x = 42
if x > 1 :
 print('More than one')
 if x < 100 :
 print('Less than 100')
print('All done')
7. **Two-way Decisions** -
      • Sometimes we want to do one thing if a logical expression is true and something else if the expression is false
      • It is like a fork in the road - we must choose one or the other path but not both
      x = 4
      if x > 2 :
         print('Bigger')
      else :
         print('Smaller')
      print('All done')
8. **Multi-way**
      if x < 2 :
       print('small')
      elif x < 10 :
       print('Medium')
      else :
       print('LARGE')
      print('All done')
9. **Multi-way Puzzles**
       Which will never print regardless of the value for x?
    if x < 2 :
     print('Below 2')
    elif x >= 2 :
      print('Two or more')
    else :
     print('Something else')
10. **The try / except Structure**
    • You surround a dangerous section of code with try and except
    • If the code in the try works - the except is skipped
    • If the code in the try fails - it jumps to the except section 