The golympian library for android support adding various built in theme in your application. The main them of the library is the **HeraTheme** which all other theme subclasses. Changing the theme of your application as as simple as just adding this one line of code in your base activity or any activity you which to change it theme.

`Theme.setTheme(activity, Theme.Themes.FireRed);`

if you want much more functionalities that the Theme class holds you can initialize the **Theme** class with an activity and set supported theme as below

`Theme theme = new Theme(activity);`
`theme.setTheme(Theme.Themes.FireRed);`

During runtime you might want to change the application theme by user selection so instead of using the st them you can user the apply theme function the the Theme class. All it does is called the **recreate()** function of the activity to apply the theme also you can choose to call the **setTheme(..)** function in Theme class and then call the **activity.recreate()** function manually  

`Theme.applyTheme(activity, Theme.Themes.FireRed);`
