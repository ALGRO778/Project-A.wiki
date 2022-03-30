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

Collision functions

    void OnCollisionEnter2D(Collision2D collision)
    {
        Stop();
        ChangeColor(Color.red);
        coll = coll + 1;
        collText.text = coll.ToString();
    }

    void OnCollisionStay2D(Collision2D collision)
    {
        Stop();
    }

    void OnCollisionExit2D(Collision2D collision)
    {
        ResetColor();
    }


    void OnTriggerEnter2D(Collider2D other)
    {
        CheckPoint checkPoint = other.gameObject.GetComponent<CheckPoint>();

        if (checkPoint != null)
        {
            ChangeColor(Color.green);
            this.Invoke("ResetColor", 0.1f);
        }


        if (other.gameObject.tag == "Hole")
        {
            Debug.Log("Fell in the Hole!");
            UnityEditor.EditorApplication.isPlaying = false;
        }


    }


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

In the Rush Hour game, there is a barrel at the exit, with a script named "ending". 

![image](https://user-images.githubusercontent.com/101795156/160886380-b0c4acae-1825-4617-9561-3e77e8cfb09f.png)

After the puzzle is solved, the yellow car can escape and hit the barrel. The function `EndingRushGame` is then called, and we can go back to the parking game.

     public class ending : MonoBehaviour
     {
         public GameObject MainGame;
         public GameObject RushHour;

         private void OnTriggerEnter2D(Collider2D other)
         {
             EndingRushGame();
         }

         void EndingRushGame()
         {
             MainGame.SetActive(true);
             RushHour.SetActive(false);
         }
     }

You must complete both of these games within a set time. If the timer runs out before you can finish parking or leaving, then the game will end.


    public class Timer1 : MonoBehaviour
    {
    [SerializeField] public float time = 200;
    [SerializeField] private Text timetxt;

    void Update()
    {
        if (time > 0)
        {
            time -= Time.deltaTime;
            timetxt.text = time.ToString();
        }
        else
        {
            Debug.Log("Time's Up!");
            UnityEditor.EditorApplication.isPlaying = false;

        }
    }
    }





