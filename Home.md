# EZ settings is an android library providing easy settings handling via annotations.

## How to use
1. Create a class inerhiting SettingsBase:
2. Annotate class members with @Preference annotation:
  `@Preference(key = "IntDefaultValue", type = SettingsType.Integer, defaultValue = "20")`
		`private int    intDefaultValue;`
3. Field values are initialized during class instantiation.
4. Save values by calling `save()`
5. Use custom save callback `protected void onSave(SharedPreferences.Editor edit)` to create own save implementations