# HTML
```
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <title>CodePen - Candy Color Button Animation</title>
  <link rel="stylesheet" href="./style.css" />
</head>

<body>
  <!-- partial:index.partial.html -->
  <header>
    <link href="https://fonts.googleapis.com/css2?family=Lato&display=swap" rel="stylesheet" />
  </header>

  <h1>Computer Information Systems Courses</h1>
  <p>Required Courses</p>

  <div class="frame">
    <button class="custom-btn btn-1">
      Computer Skills for Problem-Solving <br />CS 135
    </button>
    <button class="custom-btn btn-1">
      <span>Intro to Object-Oriented Programming<br />CIS 225</span>
    </button>
    <button class="custom-btn btn-1">
      <span>Information Systems in Organizations<br />CIS 236</span>
    </button>
    <button class="custom-btn btn-1">
      <span>Advanced Object-Oriented Programming<br />CIS 315</span>
    </button>
    <button class="custom-btn btn-1">
      Systems Analysis and Design<br />CIS 330
    </button>
    <button class="custom-btn btn-1">IT Infrastructure<br />CIS 344</button>
    <button class="custom-btn btn-1">
      Database Development and Management<br />CIS 366
    </button>
    <button class="custom-btn btn-1">Web Development<br />CIS 376</button>
    <button class="custom-btn btn-1">
      Software Architecture<br />CIS 476
    </button>
    <button class="custom-btn btn-1">
      Projects in Information Systems<br />CIS 486
    </button>

    <br /><br />

    <p>Electives for CIS majors</p>
    <button class="custom-btn btn-2">
      Intro to Information Security<br />ITE 249
    </button>
    <button class="custom-btn btn-2">
      Intro to Human Computer Interaction/User Experience (HCI/UX)<br />CIS
      289
    </button>
    <button class="custom-btn btn-2">
      Advanced IT Infrastructure<br />CIS 444
    </button>
    <button class="custom-btn btn-2">
      Advanced Database Management Systems<br />CIS 445
    </button>
    <button class="custom-btn btn-2">
      Decision Support Using Spreadsheet<br />CIS 446
    </button>
    <button class="custom-btn btn-2">CIS Internship<br />CIS 480</button>
    <button class="custom-btn btn-2">Capstone HCI/UX<br/>CIS 489</button>
  </div>
</body>

</html>
```
# CSS
---
```
body {
  background: #e0e5ec;
}

h1 {
  position: relative;
  text-align: center;
  color: #353535;
  font-size: 50px;
  font-family: "Cormorant Garamond", serif;
}

p {
  font-family: 'Lato', sans-serif;
  font-weight: 300;
  text-align: center;
  font-size: 18px;
  color: #676767;
}

.frame {
  width: 100%;
  margin: 40px auto;
  text-align: center;
}

button {
  margin: 20px;
}

.custom-btn {
  width: fit-content;
  height: 50px;
  color: #fff;
  border-radius: 5px;
  padding: 10px 25px;
  font-family: 'Lato', sans-serif;
  font-weight: 500;
  background: transparent;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  display: inline-block;
  box-shadow: inset 2px 2px 2px 0px rgba(255, 255, 255, .5),
    7px 7px 20px 0px rgba(0, 0, 0, .1),
    4px 4px 5px 0px rgba(0, 0, 0, .1);
  outline: none;
}


/* 1 */
.btn-1 {
  background: #DB9F11;
  border: none;
  z-index: 1;
}

.btn-1:after {
  position: absolute;
  content: "";
  width: 0;
  height: 100%;
  top: 0;
  right: 0;
  z-index: -1;
  background-color: #46166B;
  border-radius: 5px;
  box-shadow: inset 2px 2px 2px 0px rgba(255, 255, 255, .5),
    7px 7px 20px 0px rgba(0, 0, 0, .1),
    4px 4px 5px 0px rgba(0, 0, 0, .1);
  transition: all 0.3s ease;
}

.btn-1:hover {
  color: #fff;
}

.btn-1:hover:after {
  left: 0;
  width: 100%;
}

.btn-1:active {
  top: 2px;
}


/* btn 2 */
.btn-2 {
  background: #46166B;
  border: none;
  z-index: 1;
}

.btn-2:after {
  position: absolute;
  content: "";
  width: 0;
  height: 100%;
  top: 0;
  right: 0;
  z-index: -1;
  background-color: #DB9F11;
  border-radius: 5px;
  box-shadow: inset 2px 2px 2px 0px rgba(255, 255, 255, .5),
    7px 7px 20px 0px rgba(0, 0, 0, .1),
    4px 4px 5px 0px rgba(0, 0, 0, .1);
  transition: all 0.3s ease;
}

.btn-2:hover {
  color: #fff;
}

.btn-2:hover:after {
  left: 0;
  width: 100%;
}

.btn-2:active {
  top: 2px;
}

```



---
## Major in Computer Information Systems (Required)

Computer Skills for Problem-Solving
> CS 135

Introduction to Object-Oriented Programming
> CIS 225

Information Systems in Organizations
> CIS 236

Advanced Object-Oriented Programming
> CIS 315

Systems Analysis and Design
> CIS 330


IT Infrastructure
> CIS 344

Database Development and Management
> CIS 366

Web Development
> CIS 376

Software Architecture
> CIS 476

Projects in Information Systems
> CIS 486

## CIS Electives

Introduction to Information Security
> ITE 249


Introduction to Human Computer Interaction/User Experience (HCI/UX)
> CIS 289

Advanced IT Infrastructure
> CIS 444

Advanced Database Management Systems
> CIS 445


Decision Support Using Spreadsheet
> CIS 446


CIS Internship
> CIS 480

Capstone HCI/UX Project
> CIS 489




