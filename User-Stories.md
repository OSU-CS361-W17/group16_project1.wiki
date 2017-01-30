# **Place ship function Card:**

         As a user I want to be able to place all of my ships onto the board, so that the program will be able to know where ships are.
         ## Conversation:
                -All of the ships must be placed (submarine, destroyer, cruiser, battleship, and aircraft carrier)
                -Ships should be their correct length
                -They cannot overlap each other
                -Ships must be placed either vertically or horizontally
                -Ships must be placed within the board
                -Disable out of bond shots
         ## Confirmation:
                -Returns error message when the user attempts to place a ship out of bounds or overlapping another ship.
                -Returns confirmation message when ship is placed in a valid spot.
                -Message tells the user what ships they have left to place.
                -Game doesn’t start until all ships are placed



# “Fire” function Card:

         As a user I want to be able to fire at enemy`s ships and know if I have hit or missed so that I would be able to win the game.
         ## Conversation:
                -Check coordinate for ship
                -Mark as ‘hit’ or ‘miss’
                -Bot return fire (dumbfire / smartfire)
                -Submit results of salvo
         ## Confirmation:
                -Report coordinates of fire location
                -Report current round hit or miss
                -Bot hits after player`s round

# “New model” Card:

        As a user I want to have a scoreboard so that I can remember how many hits I still need to get, and which ship have been sunk. 
        ## Conversation:
                -Record and show hits and misses
                -Show the ship name once it`s taken down
                -Record and show hits you have been taken
        ## Confirmation:
                -Show hits and misses
                -Have the correct number of hits and misses
                -Show the ship name


# “Battleship Model” Card:

        As a creator I want to have a battleship class so that I can quickly access the characteristics of each ship type.
        ## Conversation:
                -Record ship placements
                -Record hits each ship has been taken
                -Have ship information(name, length)
        ## Confirmation:
                -Have the right ship placements
                -Have the right hits on each ship
                -Have the right ship information(name, length)