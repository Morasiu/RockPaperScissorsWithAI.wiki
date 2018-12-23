# AI Algorithm

## Description

It's simple algorithm based on *World Rock Paper Scissors Championship* and some other tricks.

## How it works

![AI](Images/Alorithm.png)

## Step by step

1. If it is first round, pick randomly. Why?
   Studies shows that **rock** is most picked option. Second is **paper**, and **scissors** are the last. So to counter that, we need to pick paper more frequently. Chances are:
   * `Paper` 40%
   * `Rock` 30%
   * `Scissors` 30%
  
2. Okay, not the first round. Now we need to think and **outsmart** our opponent. But how? We need to check all player previous picks. Let's say that they look like this:
   * `Rock` - 2 times
   * `Paper` - 2 times
   * `Scissors` - 2 times
  
    We don't have player most frequent pick so we just get previus player pick and pick something that would lose with that pick. But why? That's also simple. Most of the players don't repeat their pick so we need to pick something which will win with two others pick. Example:
    <br><br>
    **CPU** vs **Human**<br>
    `Paper` - `Rock`
    <br><br>
    *Human last pick is `Rock`, so two other picks left are `Paper` and `Scissors`. `Scissors` cannot lose with `Paper` and `Scissors`, so we choose `Scissors` and win!*
    <br><br>
    **CPU** vs **Human**<br>
    `Scissors` - `Paper`
    <br><br>
3. What is numbers of picks aren't equal? Let's say player picks look like:
   * `Rock` - 2 times
   * `Paper` - 1 time
   * `Scissors` - 0 times   
    
    Let's look at pick with the smallest number of picked times. It will be the most likely pick, that opponent will choose. So... Let's counter that. In this example counter for `Scissors` is `Rock`, so we will probably win again.
    <br><br>
    **CPU** vs **Human**<br>
    `Rock` - `Scissors`
    <br><br>

4. But if we don't have one pick with the smallest number of picks, but instead we have two? Like this
   * `Rock` - 2 times
   * `Paper` - 1 time
   * `Scissors` - 1 times
  
    Don't worry. We have that covered too. Simple. Opponent will probably choose one of this picks, so we need to choose something that will win with one of this pick and draw with another. In this exmaple we need to choose `Scissors`. `Scissors` will win with `Paper` and draw with `Scissors`. 
    <br><br>
    **CPU** vs **Human**<br>
    `Scissors` - `Paper`
    <br><br>

And... That's it! We won (probably)

            '._==_==_=_.'
            .-\:      /-.
           | (|:.     |) |
            '-|:.     |-'
              \::.    /
               '::. .'
                 ) (
               _.' '._
              `"""""""`
                HURRAY!