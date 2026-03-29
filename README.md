# MadLibs Using Python
# Program ID: Period 9 Madliib Program
#Author:Tahamidul Hoque
#Purpose: To create a Madlib prorgams using join,concations, Upper- and lower-case functions, split,  replace and join
#intializing
mennnu=""
mennu=""
first=""
second=""
third=""
fourth=""
fifth=""
sixth=""
seventh=""
firstverb=""
secondverb=""
thirdverb=""
fourthverb=""
fifthverb=""
adjective=""
secondadjective=""


#mainline ruotine
menu="""
This was created by TAHAMIDUL HOQUE and (Your name)
"""

ask=input("Enter a noun: ")
ask=ask.upper()
menu=menu.replace("(Your name)",ask)
print(menu)

#The sentences
first="Once a upon a time there lived a man in (country) ."
second=" He liked  to do skiing, swimming, (1st verb) , (2nd verb) and eating."
third=' But he never liked to do fishing, building, (3rd verb) , and shooting. '
fourth=" This man was a (1st adjective) person."
fifth=" Later on he met a girl, who was (2nd adjective) ."
sixth=" But he found out she liked (4th verb) ."
seventh=" So he (5th verb) her. Then he lived happily ever after."
Eighth="""
the end
"""
Eighth=Eighth.upper()


#enter country
noun=input("Type a noun : ")
noun=noun.upper()
noun="_".join(noun)
first=(first.replace("(country)",noun))
print("You entered:",first.split()[10])

#enter first verb
firstverb=input("Enter the first verb: ")
firstverb=firstverb.lower()
firstverb="_".join(firstverb)
second=(second.replace("(1st verb)",firstverb))
print("You entered:", second.split()[6])

#enter second verb
secondverb=input("Enter the 2nd verb: ")
secondverb=secondverb.lower()
secondverb="_".join(secondverb)
second=(second.replace("(2nd verb)",secondverb))
print("You entered:",second.split()[8])
print("You enter3ed:",secondverb)

#enter third verb
thirdverb=input("Enter the 3rd verb: ")
thirdverb=thirdverb.lower()
thirdverb="_".join(thirdverb)
third=(third.replace("(3rd verb)",thirdverb))
print("You entered:", third.split()[8])

#enter first adjective
adjective=input('Enter the first adjective: ')
adjective=adjective.lower()
adjective="_".join(adjective)
fourth=(fourth.replace("(1st adjective)",adjective))
print("You entered:",fourth.split()[4])

#enter second adjective 
secondadjective=input("Enter the 2nd adjective: ")
secondadjective=secondadjective.lower()
secondadjective="_".join(secondadjective)
fifth=(fifth.replace("(2nd adjective)",secondadjective))
print('You entered: ',fifth.split()[8])

#enter foruth verb
fourthverb=input('Enter 4th verb: ')
fourthverb=fourthverb.lower()
fourthverb="_".join(fourthverb)
sixth=(sixth.replace('(4th verb)',fourthverb))
print("You entered:",sixth.split()[6])

#enter fifth verb
fifthverb=input("Enter 5th verb: ")
fifthverb=fifthverb.lower()
fifthverb="_".join(fifthverb)
seventh=seventh.replace("(5th verb)",fifthverb)
print("You entered:",seventh.split()[2])
#concatanantion
mennnu='''
 This is the modified story
 '''
print(mennnu)
cancat2nd=(first+second+third+fourth+fifth+sixth+seventh)
print(cancat2nd)
