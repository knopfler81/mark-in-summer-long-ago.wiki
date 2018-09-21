If you don't have yet, grab a text editor like [Sublim Text](https://www.sublimetext.com/3) it's free and would be very help full 😃 

## Path to edit the layout:
**Admin** > **Features and Options**
On the left menu under **Configuration**, choose **Current Theme**

Choose  **Modyfy the stylesheets**, to change colors, fonts, etc
Then open the file **index.css**

Select all from the text area, copy and past in your text edidor. 
Save the file the name you want but it must end with `.css` _the syntax coloration will help a lot_ ✌️

Considering you want to change to color of the background, you will have to change it in the 4 sections below.
- `body`
- `#newssection`
- `#mainsection`
- `#footersection`

To find each section, in sublim text press **ctrl + f / cmd + f** and in the search bar below enter `body`, press **enter**

You will find this, just replace the background code:

```css
body {
    background: #7D8D9D;
    font: 86%/150% "Trebuchet MS",arial, "Helvetica", sans-serif;
    margin: 0 auto;
    padding:  0;
}
#subheader {
    border-top: 1px solid #222;
    background-size: 100%;
    padding: 1em 0;
    color: #eee;
}
#newssection {
    background: #728292;
    padding: 25px 0 15px 0;
}
#footersection {
    background: #728292;
    padding: 1em 0;
    color: #aaa;
    overflow: hidden;
}
```
And now you want to change the font colors (date, welcome message right above the banner, and the text in the footer). 
Find and replace color:

```css 
#uppertop a {
    /*color: #bbc;*/
    /*color: #8B4513;*/
    color: #CEB47C; 
}
#footersection a {
    /*color: #8B4513;*/
    color: #CEB47C;
}

#footersection {
    background: #728292;
    padding: 1em 0;
    color: #aaa;
    overflow: hidden;
}

// the `a` tags are links
```

When you are happy with all of this copy all and past it in the edit part of the forum. Make sure to delete the old code, then past. 
**Preview**, and if you are happy **Save change**
