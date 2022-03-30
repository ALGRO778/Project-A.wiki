# Welcome to the Project-A report!
This is the documentation for ICG 2022's Project A, the Parking simulator.

Developers:
B08501062 and B08202055

This Parking simulator features 2 games, The parking minigame and the Rush hour minigame. Both must be completed to finish the simulation.

## **1. Introduction**
You are an average office worker who is late for work and must park your car immediately at a nearby parking lot near your office building.
In this game or simulation, the player must navigate the car using the control keys and smoothly park at the designated parking spaces which are colored differently.

After the car has been parked, You go down to the office and do your tasks like any other day. A few hours passed and now it is time to clock out. You exit the building to start your car and return home. However, the parking lot is filled with people trying to do the same thing as you are, and the situation becomes hectic as it is now rush hour. The player must make their way through the packed parking lot and which resembles a sliding block puzzle and get out as fast as possible. 

## 2. Code Functions  


### Parking game
### Controls:
Arrow Keys
Up : Accelerate
Down : Decelerate
Left : Turn Left
Right : Turn Right

### Rush Hour game

After successfully parking the car, the Rush Hour game will be triggered. In the script for parking space, we have the function `CreatingNewGame` called when all the wheels are in the parking space. After waiting for 3 seconds (using `invoke`), the MainGame gameobject will be set inactive, while the RushHour gameobject is activated.

    void Update()
    {
        if (SW && NW && SE && SE == true)
        {
            allin = true;
            //    m_TargetRenderer[1].color = Color.green;
            m_TargetRenderer.color = Color.green;
            this.Invoke("CreatingNewGame", 3f);
        }

        else
        {
            allin = false;
            m_TargetRenderer.color = Color.white;
        }

    }

    void CreatingNewGame()
    {
        MainGame.SetActive(false);
        RushHour.SetActive(true);
    }








