Timer is a small class for handling things with a timer. The timer triggers callbacks for various states like OnComplete, OnStart, OnStop etc. 

There's also options for things like AutoRestart that allows the timer to keep going and repeating every N seconds based on the time:

Here's a small example of a particle system that fires ever 0.5f seconds. Note that on setup we set AutoStart and AutoRestart to true so it will continue without needing manually call start or restart.
```cs
using Snowdrama.Timer;

/// <summary>
/// Triggers a particle system every 0.5 seconds
/// </summary>
public class TimedExplosion : MonoBehaviour
{
    [SerializeField] private ParticleSystem ParticleSystem;
    private Timer myTimer;
    private void Start()
    {
        myTimer = new Timer(0.5f, true, true);
        myTimer.OnComplete += Fire;
    }
    private void Update()
    {
        myTimer.UpdateTime(Time.deltaTime);
    }

    public void Fire()
    {
        ParticleSystem.Play();
    }
}
```

Here's a second more complex example that makes a gun shoot every 0.5 seconds while the mouse button is held. 
```cs
using Snowdrama.Timer;

public class Gun : MonoBehaviour
{
    private Timer myTimer;
    private void Start()
    {
        //in our case we want it to auto restart so we can
        //fire every 0.5f seconds
        myTimer = new Timer(0.5f, false, true);
        myTimer.OnComplete += Shoot;
    }
    private void Update()
    {
        myTimer.UpdateTime(Time.deltaTime);

        //if we press left mouse and the timer isn't going restart
        if (Input.GetMouseButtonDown((int)MouseButton.Left) && !myTimer.Active)
        {
            myTimer.Start();
        }
        //if we release the button, stop the timer
        if (Input.GetMouseButtonUp((int)MouseButton.Left) && !myTimer.Active)
        {
            myTimer.Stop();
        }
    }

    public void Shoot()
    {
        Debug.Log($"Bang!");
    }
}
```