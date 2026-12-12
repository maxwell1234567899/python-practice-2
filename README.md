import random

print("A goblin jumps out of the dark!")
goblin_hp = 10

input("Press Enter to attack! ")
hit = random.randint(1, 6)
goblin_hp = goblin_hp - hit

print("You hit the goblin for " + str(hit) + " damage!")
print("The goblin has " + str(goblin_hp) + " HP left.")
