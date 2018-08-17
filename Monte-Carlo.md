Welcome to the Monte-Carlo wiki!
# echo "# Monte-Carlo" >> README.md
# git init
# git add README.md
# git commit -m "first commit"
# git remote add origin https://github.com/daithi74/Monte-Carlo.git
# git push -u origin master

import random
import matplotlib
import matplotlib.pyplot as plt
import time

def rollDice():
    roll = random.randint(1,100)
    
    if roll == 100:
        return False
    elif roll <= 50:
        return False
    elif 100 > roll >= 50:
        return True


def doubler_bettor(funds,initial_wager,wager_count):
    global broke_count
    value = funds
    wager = initial_wager
    wX = []
    vY = [] 
    currentwager = 1
    previouswager = 'win'
    previouswageramount = initial_wager
    
    while currentwager <= wager_count:
        if previouswager == 'win':
            if rollDice():
                value += wager
                wX.append(currentwager)
                vY.append(value)
            else:
                value -= wager
                previouswager = 'loss'
                previouswageramount = wager
                wX.append(currentwager)
                vY.append(value)
                if value < 0:
                    broke_count += 1
                    break
                    
        elif previouswager == 'loss':
            if rollDice():
                wager = previouswageramount * 2
                value += wager
                wager = initial_wager
                previouswager = 'win'
                wX.append(currentwager)
                vY.append(value)
            else:
                wager = previouswageramount * 2
                value -= wager
                previouswager = 'loss'
                previouswageramount = wager
                wX.append(currentwager)
                vY.append(value)
                if value < 0:
                    broke_count += 1
                    break
                    
         
        currentwager += 1
        
    plt.plot(wX,vY)



def simple_bettor(funds,initial_wager,wager_count):
    global broke_count
    value = funds
    wager = initial_wager
    
    wX = []
    vY = []

    currentwager = 1

    while currentwager <= wager_count:
        if rollDice():
            value += wager
            wX.append(currentwager)
            vY.append(value)
        else:
            value -= wager
            wX.append(currentwager)
            vY.append(value)
            if value < 0: 
                value = 'broke'
                broke_count +=1
                
            currentwager += 1    
  
        plt.plot(wX,vY)
    
    
    # Now, just to test our dice, let's roll the dice 100 times. 
xx = 0
broke_count = 0
while xx < 100:
    simple_bettor(10000,100,50)
    xx += 1
 

print ('Death Rate:', ((broke_count/float(xx)) * 100 ))
print ('Survival Rate', (100 - ((broke_count/float(xx)) * 100 )))

plt.xlabel('Wager Count')
plt.ylabel('Account value')
plt.axhline(0, color = 'r')
plt.show()
    
