# Figma
Ex08 Event Registration Web Application
Date:
AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:
Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using Anima plugin.

CODE:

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
<div class="frame" ><div class="desktop" ><div class="rectangle" ></div>
<div class="HOME-ABOUT-EVENT" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; HOME&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ABOUT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; EVENT&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SCHEDULE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONTACT</div>
<div class="text" ></div>
<div class="text-wrapper" >TECHFEST 2026</div>
<div class="div" ></div>
<div class="REGISTER-NOW" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <br/>REGISTER NOW</div>
<div class="WELCOME-TO" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WELCOME TO</div>
<div class="TECH-FEST" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; TECH FEST 2026</div>
<p class="EXPLO-EXPOLRE" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; EXPLO&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXPOLRE TECHNOLOGY.BUILD SKILL.CREATE FUTURE</p>
<div class="rectangle-2" ></div>
<div class="explore-events" ><br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Explore Events</div>
<div class="EXPLORE-EVENTS" >&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXPLORE EVENTS</div>
<img class="image" src="img/image-1.png" /></div></div>
</body>
</html>


.frame {
  width: 100%;
  min-width: 1440px;
  min-height: 1024px;
  display: flex;
}

.frame .desktop {
  width: 1440px;
  height: 1024px;
  position: relative;
  background-color: #ffffff;
  overflow: hidden;
}

.frame .rectangle {
  position: absolute;
  top: 0;
  left: 0;
  width: 1440px;
  height: 80px;
  background-color: var(--color-icon-default-default);
}

.frame .HOME-ABOUT-EVENT {
  position: absolute;
  top: 40px;
  left: -45px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 10px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.frame .text {
  position: absolute;
  top: 24px;
  left: 50px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.frame .text-wrapper {
  position: absolute;
  top: 28px;
  left: 30px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.frame .div {
  position: absolute;
  top: 20px;
  left: 517px;
  width: 130px;
  height: 45px;
  background-color: var(--color-icon-positive-on-positive);
}

.frame .REGISTER-NOW {
  position: absolute;
  top: 25px;
  left: 522px;
  width: 120px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.frame .WELCOME-TO {
  position: absolute;
  top: 110px;
  left: -187px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: var(--fuschia-80);
  font-size: 32px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.frame .TECH-FEST {
  position: absolute;
  top: 179px;
  left: -248px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.frame .EXPLO-EXPOLRE {
  position: absolute;
  top: 240px;
  left: -288px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.frame .rectangle-2 {
  position: absolute;
  top: 294px;
  left: 101px;
  width: 180px;
  height: 55px;
  background-color: var(--iris-100);
}

.frame .explore-events {
  position: absolute;
  top: 289px;
  left: 26px;
  width: 245px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
}

.frame .EXPLORE-EVENTS {
  position: absolute;
  top: 349px;
  left: 5px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 20px;
  text-align: center;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.frame .image {
  position: absolute;
  top: 282px;
  left: 364px;
  width: 1039px;
  height: 693px;
  aspect-ratio: 1.5;
  object-fit: cover;
}
OUTPUT:
<img width="1108" height="823" alt="image" src="https://github.com/user-attachments/assets/5bf06607-fd63-48f6-a7f5-ff9ff864c5f7" />


RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
