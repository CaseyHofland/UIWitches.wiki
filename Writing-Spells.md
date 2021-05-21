# Writing a Toggle Spell

UI Witches gets you started, but its true strength lies in the ease with which you can write your own spells.

This is what an unimplemented spell looks like:
```csharp
[Serializable] // Don’t forget this!
public class MyToggleSpell : IToggleSpell 
{
    public bool GetValue() => default; // Returns the value for the UI to display. This is called every LateUpdate by the UI Witch.
    public void OnValueChanged(bool isOn) {} // When the toggle is changed via e.g. user input, this method is called containing the new value.
    public void ResetUI(Toggle toggle) {} // This is a convenience method for instantly resetting the UI. 
}
```

Now, create a Toggle and add a Toggle Witch Component to it. The Toggle Witch can select a spell, among which our newly created My Toggle Spell.

## Reusable Spells

Alright fine, our UI code is neatly ordered, but why does that matter? Well, I’m glad I pretended you asked:

Spells make UI code easily reusable, not only inside your game but across projects as well. A Spell like this:
```csharp
[Serializable]
public class VolumeSpell : ISliderSpell
{
    public AudioMixer audioMixer;
    public string parameterName;

    public float GetValue()
    {
        audioMixer.GetFloat(parameterName, out float value);
        return value;
    }

    public void OnValueChanged(float sliderValue)
    {
        audioMixer.SetFloat(parameterName, sliderValue);
    }
}
```

Will never have to be rewritten.