# Library
> Android by default uses the locale of the device to select the appropriate language dependent resources. And most of the time this behavior is enough for common applications.

But for our application, we want to be able to change the language "on the fly"!
To do this, we use the library LocaleHelper.java. This library allows us to:
* Remember the language change after the application is closed
* Update currently visible UI properly according to the selected language, and without restarting the activity

LocaleHelper.java is located in the package "ch.epfl.qedit.util".

# Access current app language
The current language of the app can be accessed with the following call:
```
Locale.getDefault().getLanguage()
```
It will return a String which is the language code ("en" for English, "fr" for French, etc.).

# Add a language
To add a language, you need to:
* Create a folder res/strings-\<language-code\> (e.g. res/strings-fr for French)
* Create a new file "strings.xml" in this folder
* Populate this file by translating all the translatable strings
* In the original strings.xml, add the new language to "languages_list" and the new language code to "languages_codes". The languages in these two lists must be in the same order, otherwise there will be translation bugs.
In the original strings.xml, the untranslatable strings have the attribute
```
translatable="false"
```
These strings must not be translated (i.e. they must not be added in the new strings.xml).
There is nothing else to do. The new language will appear in the option to select a language in LoginActivity.
Note that the default strings.xml is for English. In fact, if the language of the system does not have an associated string resource, this default string resource is loaded and therefore the app is in English.

# Insert a string in the code
To insert a string in the application:
```
getResources().getString(R.string.<string_name>)
```
or
```
getResources().getStringArray(R.array.<string_array_name>)[<position>]
```
for arrays. In the tests:
```
<the activity rule>.getActivity().getString(R.string.<string_name>)
```

# Maintain the change language support
If you create a new activity, in order to ensure that it is translated, you need to do two things.

First, update the activity title in the method "onCreate":
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    setTitle(R.string.<activity_title);
}
```
Second, add the override method "attachBaseContext" in the activity java file:
```
@Override
/** This method is needed to apply the desired language at the activity startup */
protected void attachBaseContext(Context base) {
    super.attachBaseContext(LocaleHelper.onAttach(base));
}
```

# Set the language
To set the application language without restarting the app, create the global variables
```
private Context context;
private Resources resources;
```
and initialize them:
```
@Override
protected void onCreate(Bundle savedInstanceState) {
    ...
    context = getBaseContext();
    resources = getResources();
    ...
}
```
Next, use the helper:
```
context = LocaleHelper.setLocale(this, languageCode);
```
The language is changed. Now, we need to use the resources of this context:
```
resources = context.getResources();
```
All the strings in the current class must be accessed with the global variable "resources".
Finally, you need to update the currently displayed strings and the title of the activity. For example, in LoginActivity:
```
tokenText.setHint(resources.getString(R.string.token_hint));
loginButton.setText(resources.getString(R.string.login_button_text));
setTitle(resources.getString(R.string.title_activity_login));
```