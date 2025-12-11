#content {
  max-width: 1600px;
  margin: 0 auto;
}
nav a{
    text-align: center;
    
}
#hero{
  display: grid;
  grid-template-columns: 1fr 3fr 1fr;
  margin-top: -100px;
}

#hero-msg {
    grid-column: 2/3;
    grid-row: 1/2;
    margin-top: 100px;
}

#hero-box{
 grid-column: 1/4;
    grid-row: 1/3;
    z-index: -1;
}

#hero-msg h1,
#hero-msg h4 {
  text-align: center;
  color: white;
}

.button-box{
    text-align: center;
}

main section{
    text-align: center;
}

#background{
    height: 725px;
}

body {
  background-color: #5f7a7b;
  font-family:'Courier New', Courier, monospace;
  font-size: 22px;
  margin: 0;
  padding: 0;
}

h2 {
  margin: 0;
}
header {
  background-color: #5f9ea0;
  font-family: Arial, Helvetica, sans-serif;
  display: grid;
  grid-template-columns: 150px auto;

}

nav a {
  color: #000000;
  text-align: center;
  text-decoration: none;
  display: flex;
  justify-content: space-around;
}

nav a:hover {
  color: rgb(0, 13, 255);
  padding: 35px;
}

.home-title {
  color: #000000;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 2em;
  margin-top: 10px;
}

h4 {
  color: #000000;
}

.book, .join {
  color: #000000;
  background-color: rgb(191, 190, 190);
  text-decoration: none;
  font-size: 18px;
  padding: 15px 30px;
  margin-top: 50px;
  border-radius: 5px;
}
.card-img {
  border: 10px solid #000000;
  transition: transform .5s;
  box-shadow: 5px 5px 10px #6f7364;
}


main section img {
    box-sizing: border-box;
}
           
.book:hover,
.join:hover {
  color: rgb(0, 13, 255);
}

.msg {
  background-color: #5f9ea0;
  line-height: 1.5em;
  padding: 35px;
  grid-column: 6/10;
  grid-row: 6/7;
  box-shadow: 5px 5px 10px #6f7364;
}

.msg h2 {
  color: #000000;
  font-family: Arial, Helvetica, sans-serif;
}

.msg p {
  color: #000000;
  font-size: .8em;
  padding-bottom: 15px;
}

footer {
  background-color: #5f9ea0;
  color: rgb(0, 0, 0);
  padding: 25px 50px;
}

footer a {
  color: rgb(0, 0, 0);
  text-decoration: none;
}

footer a:hover {
  color: rgb(0, 13, 255);
}

footer .social img {
  padding-top: 15px;
}

.icon{
    width: 80px;
    padding-top: 10px;
}

.logo{
    width: 80px;
}

#hero-img{
    width: 100%;
}

footer p {
    font-size: 1.2em;
}    

footer p a:hover {
    text-decoration: underline;
}    
#logo_link {
  padding-top: 5px;
  justify-self: center;
  align-self: center;
}

.rivers-card {
  margin: 200px 0;
}

.camping-card {
  margin: 200px 0;
}

.rapids-card {
  margin: 200px 0;
}

main.home-grid {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
}

.card-img,
.mountains {
  width: 100%;
  display: block;
  box-shadow: 5px 5px 10px #6f7364;

}

.rivers-card { 
  grid-column: 2 / 4; 
  grid-row: 2 / 3; }
.camping-card { 
  grid-column: 5 / 7; 
  grid-row: 2 / 3; }
.rapids-card { 
  grid-column: 8 / 10; 
  grid-row: 2 / 3; }
#background { 
  grid-column: 1 / 11; 
  grid-row: 4 / 9; }
.mountains {
  grid-column: 2 / 7; 
  grid-row: 5 / 8; }
.msg { 
  grid-column: 6 / 10; 
  grid-row: 6 / 7;
  box-shadow: 5px 5px 10px #6f7364;

}

footer {
    background-color: #6f7364;
    padding: 25px 50px;
    margin-top: 200px; 
    display: flex;
    justify-content: space-around;
    align-items: center;
}

@media screen and (max-width: 900px) {
    #hero, .home-grid {
        display: block;
        height: auto;
    }
    nav, footer {
        flex-direction: column;
    }
    nav a {
        display: block;
        padding: 15px;
    }
    #hero {
        margin-top: 0;
    }
    #hero-msg {
        margin-top: 0;
    }
    #hero-msg h4 {
        display: none;
    }
    #hero-msg h1 {
        color: #6f7364;
    }
    .home-title {
        font-size: 25px;
    }
    .rivers-card, .camping-card, .rapids-card { 
        margin: 50px auto;
        width: 60%;
    }
    #background {
        display: none;
    }
    .mountains, .msg {
        width: 80%;
        display: block;
        margin: 0 auto;
    }
    footer {
        margin-top: 25px;
    }
}