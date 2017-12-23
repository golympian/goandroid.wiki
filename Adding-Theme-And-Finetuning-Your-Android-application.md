The golympian library for android support adding various built in theme in your application. The main theme of the library is the **HeraTheme** which all other theme subclasses. Changing the theme of your application as as simple as just adding this one line of code in your base activity or any activity you which to change it theme.

[SOURCE CODE FOR THEME CLASS](https://github.com/golympian/goandroid/blob/master/src/main/java/gig/library/golympian/utilities/Theme.java)

***
### USAGE SUMMARY
***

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
***
### CURRENTLY SUPPORTED THEMES
***
The currently supported themes are and can be assesed using two method : style and Themes enum in Theme class

|  SN  | THEME NAME         | STYLE NAME              |  THEME ENUM NAME             |
| ---- | -------------------| ----------------------- | ---------------------------- |
|1     | HERATHEME          | R.style.HeraTheme       | Theme.Themes.HERATHEME       |
|2     | REDFIRE            | R.style.RedFire         | Theme.Themes.REDFIRE         |
|3     | NATURE             | R.style.Nature          | Theme.Themes.NATURE          |
|4     | GREENLIFE          | R.style.GreenLife       | Theme.Themes.GREENLIFE       |
|5     | SKYBLUE            | R.style.SkyBlue         | Theme.Themes.SKYBLUE         |
|6     | COOLBLUE           | R.style.CoolBlue        | Theme.Themes.COOLBLUE        |
|7     | AQUAMARINE         | R.style.AquaMarine      | Theme.Themes.AQUAMARINE      |
|8     | BUTTER             | R.style.Butter          | Theme.Themes.BUTTER          |
|9     | DARK               | R.style.Dark            | Theme.Themes.DARK            |
|9     | NIGHTWALKER        | R.style.NightWalker     | Theme.Themes.NIGHTWALKER     |

The screen shots of the first eight themes are shown below

![themes_screenshots](https://github.com/golympian/goandroid/blob/master/images/themes.png)

***
### ADAPTIVE THEME
***
To enable a very adaptive them in you application ensure you use attribute to set the colors and background colors and other color attribute in the xml and java so that when a new them is applied the view emulate the attribute defined/modified color. USE
> ?attr/colorAttributeName ---- XML 

> R.attr.colorAttributeName --- PROGRAMATICALLY 

e.g if a theme defined it textColor as black and in your xml you use color as **@color/colorWhite** or **R.color.textColor** programatically it will not emulate the theme textColor instead you should use **?attr/textColor** in xml and **R.attr.textColor** programatically so anytime a new theme is applied even at runtime it will emulate the theme's color

You can see list of attributes **_here_**

