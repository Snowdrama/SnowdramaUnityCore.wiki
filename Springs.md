Springs are directly driven small scripts that are designed to make adding a bit of juice to interactions easier. 

Springs have one advantage over Tweens and that's springs respond "naturally" to quick changes to their target, where a tween will have their animations restart if they change targets very quickly. 

A basic spring is just 2 parts a config and the spring itself.
```cs
        public SpringConfiguration springConfig;
        public Spring2D spring2D;
        public Vector2 hoverScale = new Vector2(1.25f, 1.25f);

        protected override void Start()
        {
            spring2D = new Spring2D(springConfig, Vector2.one);
        }
```
You then set the target to change what the property of the spring should be, in this case a Vector2 called `hoverScale`
```
//scale it to that scale
spring2D.Target = hoverScale;

//return it to normal size
spring2D.Target = Vector2.one;
```
Springs need to be updated in the update function with the delta time, and this is also where you would read the value to apply the current value, see here how we apply `spring2D.Value` to the `localScale`
```cs
        public void Update()
        {
            if (spring2D == null) { return; }
            spring2D.Update(Time.deltaTime);
            this.transform.localScale = spring2D.Value;
        }
```
This all comes together as a script that can do something like this "SpringyButton" helper class that goes on a UI Button
```cs
using Snowdrama.Spring;

public class SpringyButton : MonoBehaviour, IPointerEnterHandler, IPointerExitHandler
{
    public SpringConfiguration springConfig;
    public Spring2D spring2D;
    public Vector2 hoverScale = new Vector2(1.25f, 1.25f);

    protected void Start()
    {
        spring2D = new Spring2D(springConfig, Vector2.one);
    }

    public void Update()
    {
        if (spring2D == null) { return; }
        spring2D.Update(Time.deltaTime);
        this.transform.localScale = spring2D.Value;
    }

    public void OnPointerEnter(PointerEventData eventData)
    {
        spring2D.Target = hoverScale;
    }

    public void OnPointerExit(PointerEventData eventData)
    {
        spring2D.Target = Vector2.one;
    }
}
```