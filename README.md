# Ex.05 Complex Problem: Restaurant Website
## Date: 08/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
      
    <head>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
       <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1 align="center">BrewBerry cafe</h1>
       <h2 align="center">"Where every sip feels like Home"</h2>
       <p align="center">"Brewed with Love,Served with Happiness"</p>
     <div class="hema">
       <center>
       <img src="home image.jpg">
       </center>
     </div>
     <footer>
       ©hema(26018380)
   </footer>
    </body>
</html>
```
```
home.css
body{
    background-color:pink;

h1{
   color:brown;
   font-style:italic
   font-size: 90px;
   margin-top:70px;
   margin-left:20px;
   font-weight:790;
   margin-bottom:0px;
}

.header{
    background-color:beige;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
h2{
    font-style:arial;
    color:hotpink;
    font-weight:40px;
    font-size:20px;
    margin-top:0px;
    right:90px;
    margin-left:20px;
}
p{
    font-style:italic;
    font-size:small;
    color:burlywood;
    font-weight:90px;
    font-size:50px;
}
.dinesh{
    justify-content:center;
    display:flex;
    align-items:center;
    gap:70px;

}
.dinesh img{
    width:450px;
    height:350px;
}
footer{
    color:black;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:beige;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
}
```
```
menu.html
<html>
    <head>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
        <h1>MENU</h1>
        <div class="lupin">
            <div class="menu">
                <img src="hot coffee.jpg">
                <h1> HOT COFFEE </h1>
                <p>60 RS</p>
            </div>
            <div class="menu">
                <img src="veggie fingers.jpg">
                <h1>VEGGIE FINGERS</h1>
                <p>100</p>
            </div>
            <div class="menu">
                <img src="cheese sticks.jpg">
                <h1>CHEESE STICKS</h1>
                <p>80</p>
            </div>
            <div class="menu">
                <img src="cheese omelette.jpg">
                <h1>CHEESE OMELETTE</h1>
                <p>120</p>
            </div>
            <div class="menu">
                <img src="chicken popcorn.jpg">
                <h1>CHICKEN POPCORN</h1>
                <p>120</p>
            </div>
            <div class="menu">
                <img src="chicken cheese balls.jpg">
                <h1>CHICKEN CHEESE BALLS</h1>
                <p>150</p>
            </div>
            <div class="menu">
                <img src="choco french fries.jpg">
                <h1>CHOCO FRENCH FRIES</h1>
                <p>150</p>
            </div>
            <div class="menu">
                <img src="cold coffee.jpg">
                <h1>COLD COFFEE</h1>
                <p>70 RS</p>  
            </div>
            <div class="menu">
                <img src="milkshake.jpg">
                <h1>MILKSHAKE</h1>
                <p>120 RS</p>

            </div>
            <div class="menu">
                <img src="brownie.jpg">
                <h1>BROWNIE</h1>
                <p>150 RS</p>
            </div>
            <div class="menu">
                <img src="croissants.jpg">
                <h1>CROISSANTS</h1>
                <p>180 RS</p>                
            </div>
            <div class="menu">
                <img src="pancake.jpg">
                <h1>PANCAKES</h1>
                <P>200 RS</P>
            </div>
        </div>
         <footer>
       © Hema(26018380)
</footer>
    </body>
</html>
```
```
menu.css
body{
    background-color:pink;
h1{
    color:deeppink;
   font-style:italic;
   font-size: 90px;
   margin-top:70px;
   margin-left:27px;
   font-weight:790;
   margin-bottom:0px;
}    
}
.header{
    background-color:beige;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.lupin{
    display:flex;
    justify-content:center;
    align-items:center;
    gap:20px;
    flex-wrap:wrap;
    
    
}
.menu{
    display:flex;
    justify-content:center;
    text-align:center;
    background-color:palevioletred;
    border-radius:10px;
    gap:18px;
    padding:70px;
    width:190px;
    flex-direction:column;
    
  
h1{
    font-style:italic;
    font-size:medium;
    text-align:center;
    color:black
}    



}
.menu img{
    width:190px;
    height:190px;
    border-radius:8px;
    justify-content:center;
}
footer{
    color:black;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:beige;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
```
```
administration.html
<html>
    <head>
        <link href="administration.css" rel="stylesheet">
    </head>
    <body>
       <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
       <h1>ADMINISTRATION</h1>
       <div class="admin">
          <div class="people">
            <img src="hema1.jpg">
            <h1>Hema M</h1>
            <p>ADMIN</p>
          </div>
          <div class="people">
            <img src="vetri vel.jpg">
            <h1>Vetri Vel M</h1>
            <p>GENERAL MANAGER</p>
          </div>
          <div class="people">
            <img src="dhivya.jpeg">
            <h1>Divya S</h1>
            <p>FINANCIAL MANAGER</p>  
          </div>
          <div class="people">
            <img src="asna.jpg">
            <h1>Asna K</h1>
            <p>MARKETING MANAGER</p>
          </div>
        </div>
       <footer>
       © hema(26018380)
       </footer>
     </body>
</html
```
```
administration.css
body{
    background-color:pink;
h1{
    font-style:italic;
    font-weight:790;
    font-size:90px;
    margin-top:40px;
    margin-left:0px;
    color:deeppink;
}    
}
.header{
    background-color:beige;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.admin{
    justify-content:center;
    align-items:center;
    gap:20px;
    display:flex;
    flex-wrap:wrap;
    margin-top:100px;
}
.people{
    display:flex;
    text-align:center;
    align-items:center;
    height:390px;
    background-color:palevioletred;
    gap:20px;
    padding:20px;
    width:190px;
    flex-direction:column;
    border-radius:8px;
 
h1{
    
    font-style:italic;
    font-size:larger;
    text-align:center;
    color:black
   
}    
}
.people img{
    height:200px;
    width: 200px;
    justify-content:center;
    border-radius:8px;
    align-items:center;
    justify-content:center;
    object-fit:cover;
    object-position:top;
}
footer{
    color:black;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:beige;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
```
```
contact.html
<html>
    <head>
        <link href="contact.css" rel="stylesheet">
        </head>
        <body>
             <div class="header">
        <a href="Restaurant.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="administration.html">ADMINISTRATION</a>
        <a href="contact.html">CONTACT US</a>
       </div>
            <h1>CONTACT US:</h1>
            <BR>
            <BR>
        <div class="c">

          <h1>VISIT US @:
            </h1>
            <BR>
            <P>abc nagar, OMR road,near sathyabama</P>
            <h1>PHONE:</h1>
            <BR>
            <P>1234567890</P>
            <h1>EMAIL:
            </H1>
            <BR>
            <P>ABC@GMAIL.COM</P>
        </div>    
             <footer>
       © Hema(26018380)
</footer>
        </body>
</html>
```
```
contact.css
body{
    background-color:pink;
    h1{a
        font-style:italic;
        font-weight:790;
    font-size:90px;
    margin-top:48px;
    margin-left:0px;
    color:deeppink;
    }
}
.header{
    background-color:beige;
    position:fixed;
    top:10px;
    right:0;
    width: 390px;
    text-align:center;
    justify-content:space-around;
    display:flex;
    padding:10px;
}
.c{
    h1{
        color:palevioletred;
        font-size:larger;
        font-size:50px;
    }
    p{
        color:rgb(224, 232, 235);
        font-size:medium;
        font-size:30px;
    }
}
footer{
    color:black;
    padding:10px;
    justify-content:center;
    display:flex;
    background-color:beige;
    position:fixed;
    bottom:0;
    right:0;
    left:0;
}
```


## OUTPUT:
![alt text](<Screenshot (45).png>)
![alt text](<Screenshot (46).png>)
![alt text](<Screenshot (47).png>)
![alt text](<Screenshot (49).png>)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
