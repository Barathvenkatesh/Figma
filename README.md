# Ex09 Event Registration Web Application
## Date:1/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

```
   <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="images" src="img/images-1.png" />
<img class="img" src="img/images-6.png" />
<img class="images-2" src="img/images-5.png" />
<p class="THE-ULTIMATE-SPORTS" >THE ULTIMATE SPORTS <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DAY EVENT</p>
<button class="toggle-button" ><div class="content" ><div class="state-layer" ><img class="icon" src="img/icon.svg" />
<div class="label" >LOGIN</div></div></div></button>
<button class="toggle-button-tonal" ><div class="state-layer-wrapper" ><div class="state-layer" ><img class="icon" src="img/image.svg" />
<div class="text-wrapper" >REGISTER</div></div></div></button></div>
</body>
</html>

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .images {
  top: 598px;
  left: 0;
  width: 412px;
  height: 319px;
  aspect-ratio: 1.78;
  position: absolute;
  object-fit: cover;
}

.android-compact .img {
  top: 17px;
  left: 9px;
  width: 384px;
  height: 77px;
  aspect-ratio: 5.02;
  position: absolute;
  object-fit: cover;
}

.android-compact .images-2 {
  top: 136px;
  left: 112px;
  width: 163px;
  height: 157px;
  aspect-ratio: 1.04;
  position: absolute;
  object-fit: cover;
}

.android-compact .THE-ULTIMATE-SPORTS {
  position: absolute;
  top: 352px;
  left: 77px;
  width: 259px;
  font-family: "Inria Serif-Regular", Helvetica;
  font-weight: 400;
  color: #5014a9;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .toggle-button {
  all: unset;
  box-sizing: border-box;
  width: 133px;
  height: 85px;
  top: 407px;
  left: 121px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
}

.android-compact .content {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  background-color: #c76f70;
  border-radius: 100px;
  overflow: hidden;
  box-shadow: var(--m3-elevation-light-1);
}

.android-compact .state-layer {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 10px 16px;
  position: relative;
  flex: 0 0 auto;
}

.android-compact .icon {
  position: relative;
  width: 20px;
  height: 20px;
}

.android-compact .label {
  position: relative;
  display: flex;
  align-items: center;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--m3-label-large-font-family);
  font-weight: var(--m3-label-large-font-weight);
  color: var(--iris-100);
  font-size: var(--m3-label-large-font-size);
  letter-spacing: var(--m3-label-large-letter-spacing);
  line-height: var(--m3-label-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-label-large-font-style);
}

.android-compact .toggle-button-tonal {
  all: unset;
  box-sizing: border-box;
  width: 116px;
  height: 64px;
  top: 492px;
  left: 134px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: absolute;
}

.android-compact .state-layer-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  position: relative;
  flex: 0 0 auto;
  margin-left: -4.5px;
  margin-right: -4.5px;
  background-color: #5d83b0;
  border-radius: 100px;
  overflow: hidden;
}

.android-compact .text-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--m3-label-large-font-family);
  font-weight: var(--m3-label-large-font-weight);
  color: #4a4459;
  font-size: var(--m3-label-large-font-size);
  letter-spacing: var(--m3-label-large-letter-spacing);
  line-height: var(--m3-label-large-line-height);
  white-space: nowrap;
  font-style: var(--m3-label-large-font-style);
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="images" src="img/images-3.png" />
<div class="text-wrapper" >SPORTS DAY EVENTS</div>
<img class="star-filled" src="img/star-filled.svg" />
<img class="img" src="img/star-filled.svg" />
<img class="star-filled-2" src="img/star-filled.svg" />
<div class="icon-wrapper" ><img class="icon" src="img/icon.svg" /></div>
<img class="star-filled-3" src="img/star-filled.svg" />
<div class="div" >CRICKET</div>
<div class="text-wrapper-2" >BASKETBALL</div>
<div class="text-wrapper-3" >FOOTBALL</div>
<div class="text-wrapper-4" >VOLLEYBALL</div>
<div class="text-wrapper-5" >KABBADI</div></div>
</body>
</html>

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 71px;
  left: 50px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #ff0004;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .star-filled {
  position: absolute;
  top: 201px;
  left: 50px;
  width: 24px;
  height: 24px;
}

.android-compact .img {
  top: 239px;
  height: 24px;
  position: absolute;
  left: 52px;
  width: 24px;
}

.android-compact .star-filled-2 {
  top: 286px;
  height: 24px;
  position: absolute;
  left: 52px;
  width: 24px;
}

.android-compact .icon-wrapper {
  top: 333px;
  height: 28px;
  display: flex;
  position: absolute;
  left: 52px;
  width: 24px;
}

.android-compact .icon {
  flex: 1;
  width: 20px;
}

.android-compact .star-filled-3 {
  top: 162px;
  height: 24px;
  position: absolute;
  left: 52px;
  width: 24px;
}

.android-compact .div {
  position: absolute;
  top: 148px;
  left: 98px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 191px;
  left: 98px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 235px;
  left: 98px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 276px;
  left: 95px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 321px;
  left: 95px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}



    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" ><img class="pngtree-dynamic" src="img/pngtree-dynamic-multi-sports-festival-low-poly-background-image-22652881-1.png" /></div>
</body>
</html>



.image {
  width: 917px;
  height: 917px;
}

.image .pngtree-dynamic {
  position: fixed;
  top: 0;
  left: 267px;
  width: 412px;
  height: 917px;
  aspect-ratio: 1;
  object-fit: cover;
}





    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="images" src="img/images-4.png" />
<img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="text-wrapper" >THANK YOU</div>
<div class="THANKS-TO-REGISTER" >THANKS TO REGISTER<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;THIS EVENT</div>
<div class="div" >CONTACT US</div>
<div class="text-wrapper-2" >PH NO:</div>
<div class="text-wrapper-3" >9790944440</div></div>
</body>
</html>


.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.android-compact .sec-logo {
  position: absolute;
  top: 24px;
  left: 20px;
  width: 372px;
  height: 75px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 109px;
  left: 106px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #b42626;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .THANKS-TO-REGISTER {
  position: absolute;
  top: 171px;
  left: 43px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #4b0c51;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  position: absolute;
  top: 644px;
  left: 113px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 720px;
  left: 20px;
  font-family: "Inknut Antiqua-Regular", Helvetica;
  font-weight: 400;
  color: #151163;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 766px;
  left: 120px;
  font-family: "Frank Ruhl Libre-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}





```


## OUTPUT:




<img width="1181" height="627" alt="Screenshot 2026-12-08 165850" src="https://github.com/user-attachments/assets/f87006fd-392b-425c-a1b0-09986f30c2de" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
