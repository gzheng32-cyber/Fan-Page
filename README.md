[style.css](https://github.com/user-attachments/files/36507822/style.css)
[index.html](https://github.com/user-attachments/files/36507824/index.html)[index.html](https://github.com/user-attachments/files/36507835/index.html)
[style.css](https://github.com/user-attachments/files/36507838/style.css)/*********************************
        Universal Styles
**********************************/
 @import url('https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,100..900;1,9..144,100..900&display=swap');

*{
    margin: 0;
    padding: 0;
    font-family: "Fraunces", serif;
    box-sizing: border-box;
}

html{
    scroll-behavior: smooth;
}

body{
    background: darkorange;
    color:#fff;
}
/*********************************
         NavBar Styles
**********************************/


.container{
    padding: 10px 10%;
}

.logo{
    width: 250px;
}

nav{
    display: flex;
    align-self: center;
    justify-content: space-between;
    flex-wrap: wrap;
}

nav ul li{
    display: inline-block;
    list-style: none;
    margin: 10px 20px;
}


nav ul li a{
color: #fff;
text-decoration: none;
font-size:27px ;
position: relative;
}
nav ul li a::after{
    content: '';
    width: 0;
    height: 3px;
    background-color:#ffff ;
    position: absolute;
    left: 0;
    bottom:-6px;
    transition: 0.5s;
}

nav ul li a:hover::after{
    width: 100%;
}

/*********************************
         Header Styles
**********************************/

.row{
    display: flex;
justify-content: space-between;
flex-wrap: wrap;
}

.header-col-1{
    flex-basis:50%
}

.header-col-2 {
    flex-basis: 50%;
    
}

.header-col-2 img{
    width: 100%;
}

.header-text{
    margin-top: 20%;
    font-size: 25px;
}


.header-text h1{
    font-size: 45px;
    margin-top: 20px;
}

.header-text span{
    color:#b88608 ;
    text-shadow: -0.5px 0.5px #594f59;
}
