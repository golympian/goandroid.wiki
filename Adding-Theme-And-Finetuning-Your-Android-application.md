The golympian library for android support adding various built in theme in your application. The main them of the library is the **HeraTheme** which all other theme subclasses. Changing the theme of your application as as simple as just adding this one line of code in your base activity or any activity you which to change it theme.

[SOURCE CODE FOR THEME CLASS](https://github.com/golympian/goandroid/blob/master/src/main/java/gig/library/golympian/utilities/Theme.java)

```java
Theme.setTheme(activity, Theme.Themes.REDFIRE);
```

if you want much more functionalities that the Theme class holds you can initialize the **Theme** class with an activity and set supported theme as below

```java
Theme theme = new Theme(activity);
theme.setTheme(Theme.Themes.REDFIRE);
```

During runtime you might want to change the application theme by user selection so instead of using the st them you can user the apply theme function the the Theme class. All it does is called the **recreate()** function of the activity to apply the theme also you can choose to call the **setTheme(..)** function in Theme class and then call the **activity.recreate()** function manually  

```java
Theme.applyTheme(activity, Theme.Themes.REDFIRE);
```

The currently supported themes are and can be assesed using two method : style and Themes enum in Theme class

|  SN  | THEME NAME         | STYLE NAME              |  THEME ENUM VALUE            |
| ---- | -------------------| ----------------------- | ---------------------------- |
|1     | HERATHEME          | R.style.HeraTheme       | Theme.Themes.HERATHEME       |
|2     | REDFIRE            | R.style.RedFire         | Theme.Themes.REDFIRE         |
|3     | NATURE             | R.style.Nature          | Theme.Themes.NATURE          |
|4     | GREENLIFE          | R.style.GreenLife       | Theme.Themes.GREENLIFE       |
|5     | SKYBLUE            | R.style.SkyBlue         | Theme.Themes.SKYBLUE         |
|6     | COOLBLUE           | R.style.CoolBlue        | Theme.Themes.COOLBLUE        |
|7     | AQUAMARINE         | R.style.AquaMarine      | Theme.Themes.AQUAMARINE      |
|8     | BUTTER             | R.style.Butter          | Theme.Themes.BUTTER          |

The screen shots of the first eight themes are shown below

![themes_screenshots](https://github.com/golympian/goandroid/blob/master/images/themes.png)