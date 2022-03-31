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
* Up : Accelerate
* Down : Decelerate
* Left : Turn Left
* Right : Turn Right

Wheels will rotate when left or right keys are pressed.

    void UpdateWheels()
    {
        //Update wheels by m_FrontWheelAngle
        Vector3 localEulerAngles = new Vector3(0f, 0f, m_FrontWheelAngle);
        wheelFrontLeft.transform.localEulerAngles = localEulerAngles;
        wheelFrontRight.transform.localEulerAngles = localEulerAngles;
       
    }


<img width="235" alt="cam" src="https://user-images.githubusercontent.com/102281396/160906699-4ef98cec-b517-4bbd-bf25-2d228308a3c9.PNG">

The tracing camera can now rotate and fixes its orientation according to the front of the car. This makes it easier to see where it is going especially during parking. This can be toggled on and off as it depends on personal preference.

    public class TracingCameraEntity : MonoBehaviour
    {
    public bool CameraRotate;
    public CarEntity targetObject;
    public float moving_threshold = 10f;
    Camera m_Camera;
    float m_OrthographicSize;

    // Start is called before the first frame update
    void Start()
    {
        m_Camera = this.GetComponent<Camera>();
        m_OrthographicSize = m_Camera.orthographicSize;
    }
 
    void Update()
    {
        this.transform.position = targetObject.transform.position;

        if (CameraRotate==true) 
        {this.transform.eulerAngles = new Vector3(targetObject.transform.eulerAngles.x, targetObject.transform.eulerAngles.y, 
         targetObject.transform.eulerAngles.z-90); }
        

         Vector2 deltaPos = this.transform.position - targetObject.transform.position;
        m_Camera.orthographicSize = m_OrthographicSize + targetObject.Velocity * 0.1f;
         if (deltaPos.magnitude > moving_threshold)
         {
         deltaPos.Normalize();
         Vector2 newPosition = new Vector2(targetObject.transform.position.x, targetObject.transform.position.y) + deltaPos * moving_threshold;

         this.transform.position = new Vector3(newPosition.x, newPosition.y, this.transform.position.z);

        }
    }
    }

Function for changing colors

    void ResetColor()
    {
        ChangeColor(Color.white);
    }

    void ChangeColor(Color color)
    {
        foreach (SpriteRenderer r in m_Renderders)
        { r.color = color; }
    }

    void Stop()
    {
        m_Velocity = 0;
    }

An added feature is that the car will decelerate on its own when up or down arrows are not being pressed.
 
    void FixedUpdate()
    {

        if (Input.GetKey(KeyCode.UpArrow))
        {
            //Speed up
            m_Velocity = Mathf.Min(maxVelocity, m_Velocity + Time.deltaTime * acceleration);
        }

        if (Input.GetKey(KeyCode.DownArrow))
        {
            //spd dwn
            m_Velocity = Mathf.Max(-5, m_Velocity - Time.deltaTime * deceleration);
        }
        m_DeltaMovement = m_Velocity * Time.deltaTime;

       if (Input.GetKey(KeyCode.UpArrow) == false && Input.GetKey(KeyCode.DownArrow) == false && m_DeltaMovement >= 0)
       { m_Velocity = Mathf.Max(0, m_Velocity - Time.deltaTime * natdecel); }
       else if (Input.GetKey(KeyCode.UpArrow) == false && Input.GetKey(KeyCode.DownArrow) == false && m_DeltaMovement <= 0)
       { m_Velocity = Mathf.Min(0, m_Velocity + Time.deltaTime * natdecel); }

        this.transform.Rotate(0f, 0f, 1 / carLength * Mathf.Tan(Mathf.Deg2Rad * m_FrontWheelAngle) * m_DeltaMovement * Mathf.Rad2Deg);
        this.transform.Translate(Vector3.right * m_DeltaMovement);

        if (Input.GetKey(KeyCode.LeftArrow))
        { //trn lft
            m_FrontWheelAngle = Mathf.Clamp(
            m_FrontWheelAngle + Time.deltaTime * turnAngularVelocity,
            -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);

            UpdateWheels();
        }

        if (Input.GetKey(KeyCode.RightArrow))
        { //trn right
            m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle - Time.deltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);

            UpdateWheels();
        }
    }

<img width="212" alt="Hole" src="https://user-images.githubusercontent.com/102281396/160903998-f35ec3c6-dfd2-4a1c-b5ee-77b34b290ac7.PNG">
<img width="168" alt="Capture" src="https://user-images.githubusercontent.com/102281396/160904299-a2a4ea79-db81-4c74-83ed-8917c0254336.PNG">

Collision functions: Aside from changing its color to red when hitting obstacles, when the car comes into contact with the hole, the game will end.
A collision count will also keep track of how many times the car has collided. It is part of the UI on the top-left screen.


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

<img width="384" alt="UI" src="https://user-images.githubusercontent.com/102281396/160903904-49111764-3f76-447f-9560-898a8ce551ca.PNG">


UI involves brakes, gas pedal, and the steering wheel. The Brakes and Gas pedal UI will light up when the buttons are pressed, and the steering wheel UI will rotate and change color when it's maximum angle has been reached.

    public class Brakes : MonoBehaviour
    {
    Image m_TargetRenderer;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        if(Input.GetKey(KeyCode.DownArrow))
        { GetComponent<Image>().color = Color.red; }
        else GetComponent<Image>().color = Color.black;
    }

    public class Pedals : MonoBehaviour
    {
    Image m_TargetRenderer;
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
     if (Input.GetKey(KeyCode.UpArrow))
        { GetComponent<Image>().color = Color.white; }
        else GetComponent<Image>().color = Color.black;
    }
    }

Steerwheel:

        void Update()
        {
        if (Input.GetKey(KeyCode.LeftArrow))
        { //trn lft
            m_FrontWheelAngle = Mathf.Clamp(
            m_FrontWheelAngle + Time.deltaTime * turnAngularVelocity,
            -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);

            UpdateWheels();
        }

        if (Input.GetKey(KeyCode.RightArrow))
        { //trn right
            m_FrontWheelAngle = Mathf.Clamp(
                m_FrontWheelAngle - Time.deltaTime * turnAngularVelocity,
                -WHEEL_ANGLE_LIMIT, WHEEL_ANGLE_LIMIT);

            UpdateWheels();
        }

        if(m_FrontWheelAngle == WHEEL_ANGLE_LIMIT|| m_FrontWheelAngle == -WHEEL_ANGLE_LIMIT)
         GetComponent<Image>().color = Color.red;
        else GetComponent<Image>().color = Color.white;
        }

### Rush Hour game
<img width="330" alt="Point" src="https://user-images.githubusercontent.com/102281396/160902727-c03f664e-2321-434c-9f83-3e646295edd6.PNG">


After successfully parking the car, the Rush Hour game will be triggered. In the script for parking space, we have the function `CreatingNewGame` called when all the wheels are in the parking space. After waiting for 3 seconds (using `invoke`), the MainGame gameobject will be set inactive, while the RushHour gameobject is activated.
    void Start()
    {
        //m_TargetRenderer = targetObject.GetComponent<SpriteRenderer[]>();
        m_TargetRenderer = this.GetComponent<SpriteRenderer>();
    }
    private void OnTriggerEnter2D(Collider2D collision)
    {
        

        if (collision.gameObject.tag == "PSW")
        { SW = true; }
       
        if (collision.gameObject.tag == "PSE")
        { SE = true; }
       
        if (collision.gameObject.tag == "PNE")
        { NE = true; }
     
        if (collision.gameObject.tag == "PNW")
        { NW = true; }

    }
 

    private void OnTriggerExit2D(Collider2D  other)
    {
       if (other.gameObject.tag =="PSW")
         SW = false; 
       
        if (other.gameObject.tag == "PSE")
         SE = false; 
        
        if (other.gameObject.tag == "PNE")
        NE = false; 
        
        if (other.gameObject.tag == "PNW")
        NW = false; 

    }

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

Now we start to explain the working of Rush Hour game. The gameobject RushHourGame1 & 2 contain a script "RushHourGameScene". When the game starts, the function `MakeGame` is called, and the 8 cars will be added. 

    List<Entity> m_Entities = new List<Entity>();

    int m_SelectedIndex = -1;
    Entity m_SelectedEntity = null;
    void MakeGame()
    {
        m_Entities.Add(new Entity("Dark Green Car", DarkGreenCar));
        m_Entities.Add(new Entity("Yellow Car", YellowCar));
        m_Entities.Add(new Entity("Orange Car", OrangeCar));
        m_Entities.Add(new Entity("Gray Car", GrayCar));
        m_Entities.Add(new Entity("Blue Car", BlueCar));
        m_Entities.Add(new Entity("Pink Car", PinkCar));
        m_Entities.Add(new Entity("Light Green Car", LightGreenCar));
        m_Entities.Add(new Entity("Red Car", RedCar));
    }

After initializing, 3 keys is used to interact with the game. **N** is for selecting the next car; **UpArrow** is for moving forward; **DownArrow** is for moving backward. (It cannot turn.)

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.N))
        {
            SelectNext();
        }
        else if (Input.GetKeyDown(KeyCode.UpArrow))
        {
            MoveForward(Time.deltaTime);
        }
        else if (Input.GetKeyDown(KeyCode.DownArrow))
        {
            MoveBackward(Time.deltaTime);
        }
    } 

To move the car, we first get the script `RushHourCar` in the target car object.

    RushHourCar rushHourCar = m_GameObject.GetComponent<RushHourCar>();

In `RushHourCar`, we have two public functions `move_forward` and `move_backward` to be accessed. They are similar to the functions in the parking game, while we make some adjestments according to the features of the game. For example, we make moving forward and backward symmetric, i.e., having the same speed, while we let `deceleration` to be defined as the "real" deceleration, i.e., when the acceleration and velocity having opposite signs. `deceleration` is usually set larger than `acceleration`, so that the moving car will not crash too hard on other cars.   

    public void move_forward(float time)
    {
        if (m_Velocity >= 0)
        {
            m_Velocity = Mathf.Min(maxVelocity,
                m_Velocity + time * acceleration);
        }
        else
        {
            m_Velocity += time * deceleration;
        }
        m_DeltaMovement = m_Velocity * time;
        this.transform.Translate(forwardDirection * m_DeltaMovement);
    }

    public void move_backward(float time)
    {
        if (m_Velocity >= 0)
        {
            m_Velocity = Mathf.Max(-maxVelocity,
                m_Velocity - time * acceleration);
        }
        else
        {
            m_Velocity -= time * deceleration;
        }
        m_DeltaMovement = m_Velocity * time;
        this.transform.Translate(forwardDirection * m_DeltaMovement);
    }

As in the parking game, we let the car slow down automatically. The float `autoSlowdownRate` is public, so the player can adjust the slow dawn rate according to their preference.

    void FixedUpdate()
    {


        if (m_Velocity != 0)
        {
            m_Velocity -= (Mathf.Sign(m_Velocity) * autoSlowdownRate * deceleration);
            //TriggerVelocityBuffer();
        }

        m_DeltaMovement = m_Velocity * Time.fixedDeltaTime;

        this.transform.Translate(forwardDirection * m_DeltaMovement);

    }

In the Rush Hour game, there is a barrel at the exit, with a script named "ending". 

![image](https://user-images.githubusercontent.com/101795156/160886380-b0c4acae-1825-4617-9561-3e77e8cfb09f.png)

After the puzzle is solved, the yellow car can escape and hit the barrel. The function `EndingRushGame` is then called, and we can go back to the parking game. When both Rush Hour games are finished, the whole game is completed.

     public class ending : MonoBehaviour
     {
         public GameObject MainGame;
         public GameObject RushHour;
         public GameObject AnotherRushHour;

         private void OnTriggerEnter2D(Collider2D other)
         {
             EndingRushGame();
         }

         void EndingRushGame()
         {
         if (AnotherRushHour == null)
         {
             Debug.Log("You've completed the game. Congratulations!!");
             UnityEditor.EditorApplication.isPlaying = false;
         }
         else
         {
             GameObject.Destroy(RushHour.gameObject);
             MainGame.SetActive(true);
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

# Credits
* Parking Game : B08501062
* Rush Hour Game : B08202055

We hope you enjoy playing our game!


