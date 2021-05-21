# Writing a Toggle Spell 🔮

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

## Reusable Spells ✨

Alright fine, our UI code is neatly ordered, but why does that matter? Well, I’m glad I pretended you asked:

Spells make UI code easily reusable, not only inside your game but across projects as well. A Spell like this:
```csharp
[Serializable]
public class AudioParameterSpell : ISliderSpell
{
    public AudioMixer audioMixer;
    public string parameterName;
    public float valueMargin = 80;

    public float GetValue()
    {
        audioMixer.GetFloat(parameterName, out float value);
        return value + valueMargin;
    }

    public void OnValueChanged(float sliderValue)
    {
        audioMixer.SetFloat(parameterName, sliderValue - valueMargin);
    }

    public void ResetUI(Slider slider)
    {
        slider.minValue = -80 + valueMargin;
        slider.maxValue = 20 + valueMargin;
    }
}
```

Can be used to set e.g. the volume of an audio mixer and will never have to be rewritten.

It is strongly recommended to write spells in this reusable manner. It encourages fast iteration, code reuse, and there is little lost when it doesn't work out. If you ever need a Slider to influence multiple settings (e.g. a difficulty slider), don't stack those settings in a single spell. Simply put multiple witches on the same Slider. No need to rewrite a singly monolithic spell, simply remove the one spell that is causing you trouble.