# Ex.05 Complex Problem: Restaurant Website
## Date:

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
        <title>Punjabi dhaba</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child1">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child1">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child1">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <footer>
            &copy;2026 [Meganath.G(26019301)]
        </footer>
        <br>
        <h1 class="font-child1">Punjabi dhaba</h1>
        <h2 class="font-child3">Flavours of the heartland,taste of punjab.</h2>
        <h2 class="font-child2">Ghee in the air, spice in the soul, and stories on every table.</h2>
        <h2 class="font-child2">Come for the food, stay for the feeling you can't explain.</h2>
        <img src="bg.png" class="img1">
    </body>
</html>

home.css

body
{
    background-image: linear-gradient(rgba(80, 79, 83, 0.65), rgba(96, 99, 98, 0.65)), url("back.png");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    padding-top: 70px;
    padding-bottom: 25px;
}

.header
{
    display: flex;
    border: 2px solid white;
    padding: 18px;
    background-color: rgb(117, 255, 168);
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

a
{
    color: white;
    text-decoration: none;
}

footer
{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    text-align: center;
    background: grey;
    color: white;
    padding: 8px;

}




.font-child1
{
    font-size: 65px;
    color: white;
    text-align: center;
    margin-top: 35px;
    margin-bottom: 25px;
    font-weight: bold;
}

.font-child2
{
    text-align: center;
    color: white;
    font-size: 22px;
}

.font-child3
{
    color: rgb(54, 255, 9);
    text-align: center;
    font-size: 30px;
    margin: 20px;
}

.img1
{
    height: 350px;
    width: 600px;
    max-width: 90%;
    object-fit: cover;
    display: block;
    margin: 25px auto;
    border: 4px solid white;
    
}

menu.html

<html>
    <head>
        <title>Punjabi dhaba</title>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child1">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child1">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child1">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <footer>
            &copy;2026 [Meganath.G(26019301)]
        </footer>
        <br>
        <h1 class="font-child">MENU</h1>
        <div class="parent-card">
        <div class="card">
            <div class="card-child1">
                <img src="Chicken Fried Rice Recipes.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Chicken Fried Rice</h2>
            </div>
            <div class="card-child3">
                <h2>rs.250</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="panner.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Roti with Panner Butter masala</h2>
            </div>
            <div class="card-child3">
                <h2>rs.399</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="combo.png" class="img">
            </div>
            <div class="card-child2">
                <h2>Combo offer</h2>
            </div>
            <div class="card-child3">
                <h2>rs.499</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="Ultimate Chapati Recipe_ Soft, Delicious, and___.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Chappathi</h2>
            </div>
            <div class="card-child3">
                <h2>rs.100</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="pe.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Peper Chicken</h2>
            </div>
            <div class="card-child3">
                <h2>rs.220/h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="Spicy dum biryani.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Biriyani</h2>
            </div>
            <div class="card-child3">
                <h2>rs.250</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="Authentic Tandoori Chicken Recipe _ Smoky & Juicy Indian Grilled Chicken.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Tandoori Chicken</h2>
            </div>
            <div class="card-child3">
                <h2>rs.550</h2>
            </div>
        </div>
        <div class="card">
            <div class="card-child1">
                <img src="chilli chicken.jpg" class="img">
            </div>
            <div class="card-child2">
                <h2>Chilli Chicken</h2>
            </div>
            <div class="card-child3">
                <h2>rs.300</h2>
            </div>
        </div>
        </div>

menu.css

body
{
    background-image: linear-gradient(rgba(80, 79, 83, 0.65), rgba(96, 99, 98, 0.65)), url("back.png");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    padding-top: 70px;
    padding-bottom: 25px;
}

.header
{
    display: flex;
    border: 2px solid white;
    padding: 18px;
    background-color: rgb(117, 255, 168);
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

a
{
    color: white;
    text-decoration: none;
}

footer
{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    text-align: center;
    background: grey;
    color: white;
    padding: 8px;

}

.font-child
 {
    font-size: 65px;
    color: white;
    font-weight: bold;
    text-transform: uppercase;
    margin: 30px;
    letter-spacing: 3px;
}

.parent-card 
{
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
    padding: 20px;
}

.card 
{
    width: 145px;
    height: 280px;
    background-color: lavenderblush;
    border-radius: 12px;
    border-color: black;
    padding: 12px;
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
}

.card-child1 
{
    width: 100%;
    height: 180px;
}


.card-child2 h2 
{
    font-size: 17px;
    color: black;
    margin: 12px  5px;
}


.card-child3 h2
{
    font-size: 16px;
    color: brown;
    margin: 8px ;
}

.img 
{
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 9px;
}

admin.html

<html>
    <head>
        <title>Punjabi dhaba</title>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child1">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child1">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child1">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <footer>
            &copy;2026 [Meganath.G(26019301)]
        </footer>
        <br>
        <h1 class="font-child">ADMINISTRATION TEAM</h1>
        <div class ="parent-card">
            <div class="card">
                <div class="card-child1">
                    <img src="WhatsApp Image 2026-12-07 at 11.10.56 AM.jpeg" class="img">
                </div>
                <div class="card-child2">
                <h2>Meganath.G</h2>
                </div>
                <div class="card-child3">
                <h2>CEO</h2>
                </div>
            </div>
            <div class="card">
                <div class="card-child1">
                    <img src="THUNIVU _AJITH.jpg" class="img">
                </div>
                <div class="card-child2">
                <h2>Ajith Kumar</h2>
                </div>
                <div class="card-child3">
                <h2>Manager</h2>
                </div>
            </div>
            <div class="card">
                <div class="card-child1">
                    <img src="ronaldo.jpg" class="img">
                </div>
                <div class="card-child2">
                <h2>Cristiano Ronaldo</h2>
                </div>
                <div class="card-child3">
                <h2>Assistant Manager</h2>
                </div>
            </div>
            <div class="card">
                <div class="card-child1">
                    <img src="surya.jpg" class="img">
                </div>
                <div class="card-child2">
                <h2>Surya</h2>
                </div>
                <div class="card-child3">
                <h2>HR Manager</h2>
                </div>
            </div>
            <div class="card">
                <div class="card-child1">
                    <img src="see.jpg" class="img">
                </div>
                <div class="card-child2">
                <h2>Seeman</h2>
                </div>
                <div class="card-child3">
                <h2>Head Chef</h2>
                </div>
            </div>
            <div class="card">
                <div class="card-child1">
                    <img src="vs.jpg" class="img">
                </div>
                <div class="card-child2">
                <h2>VJ Siddhu</h2>
                </div>
                <div class="card-child3">
                <h2>Customer Service Manger</h2>
                </div>
            </div>
        </div>
    
admin.css
body
{
    background-image: linear-gradient(rgba(80, 79, 83, 0.65), rgba(96, 99, 98, 0.65)), url("back.png");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    padding-top: 70px;
    padding-bottom: 25px;
}

.header
{
    display: flex;
    border: 2px solid white;
    padding: 18px;
    background-color: rgb(117, 255, 168);
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

a
{
    color: white;
    text-decoration: none;
}

footer
{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    text-align: center;
    background: grey;
    color: white;
    padding: 8px;

}

.font-child
 {
    font-size: 65px;
    color: white;
    font-weight: bold;
    text-transform: uppercase;
    margin: 30px;
    letter-spacing: 3px;
}

.parent-card {
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    gap: 10px;
    padding: 0 15px;
    width: 100%;
}

.card {
    background-color:white;
    width: 16%;
    height: 380px;
    border-radius: 10px;
    text-align: center;
    padding: 20px 10px;
    
}

.card-child1 {
    width: 100%;
    height: 250px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.img {
    width: 210px;
    height: 250px;
    border-radius: 50%;
    object-fit: cover;
}

.card-child2 h2 
{
    font-size: 23px;
    margin-top: 15px;
    
}

.card-child3 h2 
{
    font-size: 16px;
    color: brown;
    font-weight: normal;
    margin-top: 15px;
}

contact.html

<html>
    <head>
        <title>Punjabi dhaba</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <div class="header">
            <div class="head-child1">
                <a href="home.html">Home</a>
            </div>
            <div class="head-child1">
                <a href="menu.html">Menu</a>
            </div>
            <div class="head-child1">
                <a href="admin.html">Admin</a>
            </div>
            <div class="head-child1">
                <a href="contact.html">Contact</a>
            </div>
        </div>
        <footer>
            &copy;2026 [Meganath.G(26019301)]
        </footer>
        <br>
        <h1 class="font-child">CONTACT US</h1>

    <div class="parent">

        <div class="font-child1">
            <h2>Contact Information</h2>

            <h3>Punjabi dhaba</h3>
            <p>Family Restaurant</p>

            <h3>Address</h3>
            <p>Chennai, Tamil Nadu, India</p>

            <h3>Phone</h3>
            <p>+91 9710230130</p>

            <h3>Email</h3>
            <p>Punjabi dhaba Restaurant</p>

            <h3>Opening Hours</h3>
            <p>Monday - Sunday</p>
            <p>10:00 AM - 4:00 PM</p>
        </div>

    </div>
contact.css

body
{
    background-image: linear-gradient(rgba(80, 79, 83, 0.65), rgba(96, 99, 98, 0.65)), url("back.png");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    padding-top: 70px;
    padding-bottom: 25px;
}

.header
{
    display: flex;
    border: 2px solid white;
    padding: 18px;
    background-color: rgb(117, 255, 168);
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

a
{
    color: white;
    text-decoration: none;
}

footer
{
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    text-align: center;
    background: grey;
    color: white;
    padding: 8px;

}



```


## OUTPUT:
![alt text]({F3226401-6D21-46E1-A186-F1FE8B344ACE}.png)
![alt text]({BEF485A8-E226-4F92-9088-CD1D3362E786}.png)
![alt text]({7E602978-72CB-4946-9904-C77A86D0C868}.png)
![alt text]({3A71ABA3-1A4E-4BD8-A12F-34D83FB9F795}.png)




## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
