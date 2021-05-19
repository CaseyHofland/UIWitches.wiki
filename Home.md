# About UI Witches 🧙‍♀️

UI Witches allows you to write reusable UI manipulation code and make it easy for designers to experiment with and add logic to their UI. These witches don't think you should have to spend valuable development time on UI code, so they'll make it disappear!

## Witches & Spells 💫

There are several witches and spells to know about:
* The Button Witch for [Buttons](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Button.html), using IButtonSpells.
* The Dropdown Witch for [Dropdowns](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Dropdown.html), using IDropdownSpells.
* The Input Field Witch for [Input Fields](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-InputField.html), using IInputFieldSpells.
* The Scrollbar Witch for [Scrollbars](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Scrollbar.html), using IScrollbarSpells.
* The Slider Witch for [Sliders](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Slider.html), using ISliderSpells.
* The Toggle Witch for [Toggles](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Toggle.html), using IToggleSpells.

These all function pretty similar. If you write your own IToggleSpell to manipulate a Toggle, then your Toggle Witches can select it.

## Package details 📝

### Installation

Follow the [Installing from a Git URL](https://docs.unity3d.com/Manual/upm-ui-giturl.html) instructions in the Unity Manual.

### Requirements

This version of the package is compatible with Unity 2020.1 and later.

### Dependencies

UI Witches is using [Unity UI 1.0.0](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html).

### Known issues and limitations

* If a Witch has a Spell selected that is renamed or deleted, Unity will throw an error. This is handled, however no solution has been found to keep it from showing up in the console.