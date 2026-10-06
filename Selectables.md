Selectables are simple wrappers around numerical types that provide a special type of behavior which is the ability to change the value and then confirm that selection. 

An example of this would be something where you have a number and then a next and a previous value and then you press next and then accept that value. 

My initial use case for this tool was to use a selectable int in order to choose the resolution in an options menu without using some kind of dropdown Since a dropdown felt less ideal for controller input using a virtual cursor:
```[<] 1920 x 1080 [>] [Accept]```

In order to pull this off, there are a couple callbacks:
* OnChanged
* OnApplied

`OnChanged(T value, bool needsApplying)` is fairly straightforward, This is called Anytime The Value Changes and passes in the temporary value that was switched to, For example, if the current value is three, and then you press next, unchanged would be updated and the value four would be sent. The OnChange function also receives a boolean to tell you whether or not the item needs to be applied. 

`OnApplied` When the apply function is called, it changes the current value to whatever the temp value was, and then triggers the on applied callback, which then sends the final applied value to the callback. So as an example, if the current value is three, you hit next to go to temp value four, then call apply, the current value becomes four, and then the `OnApplied` callback is triggered sending the value four with it.

Here is an example for how to switch the graphics options using a int selectable to create a nice interface. 
```cs
public class GraphicsOptionButtonSwitcher : MonoBehaviour
{
    [SerializeField] private SelectableInt IntValue;
    [Header("References")]
    [SerializeField] private TMP_Text _modeText;
    [SerializeField] private Button _nextButton;
    [SerializeField] private Button _previousButton;
    [SerializeField] private Button _applyButton;
    [Header("Quality List")]
    [Header("BE SURE this is in the same order as 'Edit -> Player Settings -> Quality'")]
    [SerializeField]
    private List<string> _qualityNames = new List<string>()
    {
        "Very Low",
        "Low",
        "Medium",
        "High",
        "Very High",
        "Ultra",
    };
    private void OnEnable()
    {
        //bind our button callbacks
        _nextButton.onClick.AddListener(this.Next);
        _previousButton.onClick.AddListener(this.Prev);
        _applyButton.onClick.AddListener(this.Apply);

        //Create a new selectable, with the min being 0 and max being _qualityNames.Count
        IntValue = new SelectableInt(QualitySettings.GetQualityLevel(), _qualityNames.Count);

        //bind our callbacks
        IntValue.OnChanged += this.OnChanged;
        IntValue.OnApplied += this.OnApplied;

        //On enable set the value to whatever the int of the current quality is
        //and force the events to update so the buttons and text fields are coorect
        IntValue.SetValueForceEvents(QualitySettings.GetQualityLevel());
    }
    private void OnDisable()
    {
        _nextButton.onClick.RemoveListener(this.Next);
        _previousButton.onClick.RemoveListener(this.Prev);
        _applyButton.onClick.RemoveListener(this.Apply);

        //on disable just free the memory
        //we make a new one OnEnable
        IntValue = null;
    }
    private void Next()
    {
        IntValue.Next();
    }
    private void Prev()
    {
        IntValue.Previous();
    }
    private void Apply()
    {
        IntValue.Apply();
    }
    private void OnChanged(int newValue, bool needsApplying)
    {
        _modeText.text = _qualityNames[newValue];
        _applyButton.interactable = needsApplying;
    }
    private void OnApplied(int newValue)
    {
        _modeText.text = _qualityNames[newValue];
    }
}

