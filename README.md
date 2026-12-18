# Ex.07 Restaurant Website
## Date:18-12-2026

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
Publish the website in the given URL.

## PROGRAM:
'''
css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px;
    background: #f5f5f2;
    color: #17243a;
    font-family: Arial, sans-serif;
}

.header {
    text-align: center;
    padding: 25px;
}

.header h1 {
    font-size: 42px;
    letter-spacing: 7px;
    color: #17243a;
    margin-bottom: 5px;
}

.header p {
    color: #c28b20;
    font-weight: bold;
    letter-spacing: 3px;
}

nav {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 15px;
    padding: 20px;
    background: #17243a;
    border-radius: 12px;
}

nav a {
    text-decoration: none;
    color: white;
    font-size: 17px;
    font-weight: bold;
}

nav a:hover {
    color: #f3bd38;
}

.hero {
    margin-top: 30px;
    min-height: 350px;
    border-radius: 15px;
    background:
      linear-gradient(90deg,
      rgba(10,20,35,.85),
      rgba(10,20,35,.15)),
      url("images/banner.jpg") center/cover;
    display: flex;
    align-items: center;
    padding: 35px;
    color: white;
}

.hero-content {
    max-width: 550px;
}

.hero h2 {
    font-size: 42px;
}

.hero p {
    font-size: 18px;
    line-height: 1.7;
}

.btn {
    display: inline-block;
    background: #f3bd38;
    color: #17243a;
    padding: 14px 25px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 6px;
    margin-top: 15px;
}

.home-cards,
.food-grid,
.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-top: 35px;
}

.home-card,
.food-item,
.team-card {
    background: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,.08);
}

.home-card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 8px;
}

.home-card a {
    color: #bd8615;
    font-weight: bold;
}

.about {
    text-align: center;
    padding: 45px 20px;
    line-height: 1.8;
}

.page-heading {
    text-align: center;
    margin: 40px 0;
}

.page-heading h1 {
    color: #17243a;
    font-size: 35px;
}

.page-heading p {
    color: #bd8615;
}

.food-item img,
.team-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 8px;
}

.food-item strong {
    color: #bd8615;
    font-size: 19px;
}

.team-card {
    text-align: center;
}

.team-card p {
    color: #bd8615;
}

.contact-box {
    max-width: 650px;
    margin: auto;
    background: white;
    padding: 35px;
    border-radius: 15px;
    line-height: 1.8;
    box-shadow: 0 4px 12px rgba(0,0,0,.08);
}

footer {
    text-align: center;
    background: #17243a;
    color: white;
    padding: 25px;
    margin-top: 45px;
    border-radius: 10px;
}

@media (max-width: 750px) {
    .home-cards,
    .food-grid,
    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 500px) {
    .home-cards,
    .food-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .hero h2 {
        font-size: 28px;
    }
}
'''

## OUTPUT:
<img width="1896" height="961" alt="image" src="https://github.com/user-attachments/assets/0782c6af-6197-4b01-a9b8-a14ee69baf15" />
<img width="1917" height="962" alt="image" src="https://github.com/user-attachments/assets/d2a95381-fff4-4914-923b-36c4955e3c00" />
<img width="1917" height="951" alt="image" src="https://github.com/user-attachments/assets/97682361-a0e2-4595-a520-573fbd37b776" />
<img width="1912" height="872" alt="image" src="https://github.com/user-attachments/assets/b4f21410-42b5-433f-b341-9aa533571734" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
