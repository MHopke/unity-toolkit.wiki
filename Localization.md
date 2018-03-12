# Overview
The localization framework provides a really basic way to enable in-app localization. It reads from a CSV, setup with a column for each language. 

### LocalizationManager
This is a singleton class that handles loading the data from the csv, and broadcasting new content definitions when the language is changed.

### LocalizationComponent
Attach this to any GameObject that needs to have content localized. It listens to change events and then runs through all variables on the other scripts to find any that need changing based on the `LocalizationKey`attribute.

### LanguageDropdown
This is a starter UI class for a dropdown that changes the app's current language.