# Text Mesh Pro Witches 🧙‍♀️

UI Witches has optional [Text Mesh Pro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html) support. 

If you have Text Mesh Pro installed, 2 additional witches and spell types will be added to your book of magic:

UI | Witch | Spell
--- | --- | ---
Dropdown - TextMeshPro    | Dropdown - TextMeshPro Witch    | ITMP_DropdownSpell
TextMeshPro - Input Field | TextMeshPro - Input Field Witch | ITMP_InputFieldSpell

> Editors note: I'd like to apologize for the unconventional naming. The package tries to follow established rules as closely as possible and as such hands are tied when extending Text Mesh Pro, which doesn't adhere to [general guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/general-naming-conventions).

## Text Mesh Pro Spells 💫

If you want to write spells for Dropdown - TextMeshPro and TextMeshPro - Input Field, you will have to inherit from ITMP_DropdownSpell and ITMP_InputFieldSpell respectively, NOT IDropdownSpell and IInputFieldSpell. However, since most of the methods are the same for these respective interfaces, it is very easy to extend a spell to use both.

For example:
```csharp
[Serializable]
public class DoubleDropdownSpell: IDropdownSpell, ITMP_DropdownSpell
{
    public int GetValue() {} // Same for both interfaces
    public void ResetUI(Dropdown dropdown) {}
    public void ResetUI(TMP_Dropdown tmp_Dropdown) {}
    public void OnValueChanged(int dropdownIndex) {} // Same for both interfaces
}
```

### Best Practices

It is recommended to put TMP Spell extensions in another file. This allows these extensions to be excluded by the compiler when appropriate, most notably if you are writing reusable code and want TMP to remain optional.

File 1:
```csharp
[Serializable]
public class DoubleDropdownSpell: IDropdownSpell
{
    public int GetValue() {}
    public void ResetUI(Dropdown dropdown) {}
    public void OnValueChanged(int dropdownIndex) {}
}
```

File 2:
```csharp
namespace TMPro // Note the use of a namespace so the spell extension can have the same name.
{
    [Serializable]
    public class MyDropdownSpell : global::MyDropdownSpell, ITMP_DropdownSpell
    {
        public void ResetUI(TMP_Dropdown tmp_Dropdown) {}
    }
}
```

It is also recommended to put the second file in a folder with an Assembly Definition that's using Text Mesh Pro as a constraint, but omitting this step and allowing an error to be thrown on projects that don't have TMP installed is valid as well.