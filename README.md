# Ex09 Event Registration Web Application
## Date: 12.12.2026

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
    <title>Saveetha Sports Day Registration</title>

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f2f7fc;
            color: #17213a;
        }

        header {
            background: white;
            padding: 15px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 8px #ccc;
        }

        .logo {
            color: #087da5;
            font-size: 20px;
            font-weight: bold;
        }

        .code {
            background: #173e78;
            color: white;
            padding: 8px 12px;
            text-align: center;
            border-radius: 5px;
        }

        .code b {
            font-size: 20px;
        }

        .container {
            max-width: 1000px;
            margin: 30px auto;
            padding: 15px;
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
        }

        .page {
            min-height: 550px;
            padding: 30px 20px;
            border: 5px solid #222;
            border-radius: 30px;
            background: linear-gradient(
                150deg, #b9eff7, white, #fff0df
            );
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        h2 {
            color: #a02b86;
            font-size: 18px;
            margin-top: 35px;
        }

        .emblem {
            width: 130px;
            height: 130px;
            border: 8px double #1687ad;
            border-radius: 50%;
            margin: 35px auto 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #087da5;
            font-weight: bold;
        }

        .emblem span {
            font-size: 35px;
        }

        .btn {
            background: #ff2418;
            color: black;
            border: 2px solid #c9140c;
            padding: 12px 25px;
            margin: 10px;
            width: 65%;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 4px 0 #80100a;
        }

        .btn:hover {
            background: #ff6257;
        }

        .running {
            font-size: 35px;
            margin-top: 35px;
        }

        .event-list {
            margin-top: 35px;
        }

        .event {
            display: block;
            width: 100%;
            padding: 12px;
            margin: 8px 0;
            border: none;
            border-radius: 8px;
            background: #ffffffc9;
            color: #244c9c;
            font-weight: bold;
            text-align: left;
            cursor: pointer;
        }

        .event:hover,
        .event.selected {
            background: #d9ccff;
            outline: 2px solid #7753c8;
        }

        form {
            text-align: left;
            margin-top: 20px;
        }

        label {
            display: block;
            font-size: 13px;
            font-weight: bold;
            margin: 10px 0 5px;
        }

        input, select {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            margin-top: 5px;
        }

        .submit {
            display: block;
            margin: 20px auto;
            width: 60%;
        }

        .thankyou {
            padding-top: 80px;
        }

        .check {
            width: 70px;
            height: 70px;
            background: #d5f4e5;
            color: green;
            border-radius: 50%;
            margin: 30px auto;
            font-size: 45px;
            line-height: 70px;
        }

        .contact {
            margin-top: 70px;
            color: #a05225;
        }

        .sports {
            font-size: 35px;
            margin-top: 50px;
        }

        footer {
            text-align: center;
            padding: 20px;
        }

        @media(max-width: 650px) {
            .container {
                grid-template-columns: 1fr;
            }

            .page {
                min-height: 550px;
            }
        }
    </style>
</head>

<body>

<header>
    <div class="logo">
        SAVEETHA<br>
        <small>ENGINEERING COLLEGE</small>
    </div>

    <div class="code">
        TNEA CODE<br>
        <b>1216</b>
    </div>
</header>

<div class="container">

    <!-- PAGE 1: HOME PAGE -->

    <section class="page">

        <div class="emblem">
            <span>✦</span>
            SAVEETHA
            <small>THE BEST</small>
        </div>

        <h2>SPORTS DAY EVENTS</h2>

        <p>Show your spirit. Play with passion!</p>

        <button class="btn" onclick="login()">
            LOGIN
        </button>

        <button class="btn" onclick="showEvents()">
            REGISTER
        </button>

        <div class="running">
            🏃🏻‍♀️ 🏃🏻 🏃🏽‍♂️
        </div>

        <p>BORN TO WIN</p>

    </section>


    <!-- PAGE 2: SPORTS EVENTS -->

    <section class="page" id="events">

        <h2>SPORTS DAY EVENTS</h2>

        <h3>Choose Your Event</h3>

        <div class="event-list">

            <button class="event" onclick="selectEvent(this, 'Cricket')">
                ★ CRICKET
            </button>

            <button class="event" onclick="selectEvent(this, 'Badminton')">
                ★ BADMINTON
            </button>

            <button class="event" onclick="selectEvent(this, 'Volleyball')">
                ★ VOLLEY BALL
            </button>

            <button class="event" onclick="selectEvent(this, '100 MTS')">
                ★ 100 MTS
            </button>

            <button class="event" onclick="selectEvent(this, '200 MTS')">
                ★ 200 MTS
            </button>

            <button class="event" onclick="selectEvent(this, '400 MTS')">
                ★ 400 MTS
            </button>

            <button class="event" onclick="selectEvent(this, '4×100 Relay')">
                ★ 4×100 RELAY
            </button>

        </div>

        <div class="sports">
            🏃‍♀️ 🏃 🏃‍♂️
        </div>

    </section>


    <!-- PAGE 3: REGISTRATION FORM -->

    <section class="page" id="registration">

        <h2>EVENT REGISTRATION FORM</h2>

        <p>Fill in the details</p>

        <form id="registrationForm">

            <label>Full Name</label>
            <input type="text" id="name"
                   placeholder="Enter your name" required>

            <label>Gender</label>
            <select id="gender" required>
                <option value="">Select Gender</option>
                <option>Female</option>
                <option>Male</option>
                <option>Prefer not to say</option>
            </select>

            <label>Age</label>
            <input type="number" id="age"
                   placeholder="Enter your age" required>

            <label>Register Number</label>
            <input type="text" id="regno"
                   placeholder="Register Number" required>

            <label>Department</label>
            <select id="department" required>
                <option value="">Select Department</option>
                <option>AIDS</option>
                <option>CSE</option>
                <option>IT</option>
                <option>ECE</option>
                <option>EEE</option>
                <option>Mechanical</option>
            </select>

            <label>Mobile Number</label>
            <input type="tel" id="mobile"
                   pattern="[0-9]{10}"
                   placeholder="10 digit mobile number" required>

            <label>Email ID</label>
            <input type="email" id="email"
                   placeholder="Enter email" required>

            <label>Events To Register</label>
            <select id="sportsEvent" required>
                <option value="">Choose Event</option>
                <option>Cricket</option>
                <option>Badminton</option>
                <option>Volleyball</option>
                <option>100 MTS</option>
                <option>200 MTS</option>
                <option>400 MTS</option>
                <option>4×100 Relay</option>
            </select>

            <button class="btn submit" type="submit">
                REGISTER
            </button>

        </form>

    </section>


    <!-- PAGE 4: THANK YOU PAGE -->

    <section class="page thankyou" id="thanks">

        <h2>SAVEETHA SPORTS DAY</h2>

        <div class="check">✓</div>

        <h1>THANK YOU!</h1>

        <p>
            We are eagerly waiting for your participation
            in the sports events.
        </p>

        <div class="sports">
            🏀 🏃‍♀️ 🏸
        </div>

        <div class="contact">

            <h3>Contact Us</h3>

            <p>Saveetha Engineering College</p>
            <p>Thandalam, Chennai</p>
            <p>sports@saveetha.ac.in</p>

        </div>

        <button class="btn" onclick="resetForm()">
            REGISTER AGAIN
        </button>

    </section>

</div>

<footer>
    © 2026 Saveetha Sports Day
    | Play Fair, Play Strong!
</footer>


<!-- JAVASCRIPT -->

<script>

    let selectedSports = "";

    function login() {
        alert("Welcome to Saveetha Sports Day!");
    }

    function showEvents() {
        document.getElementById("events").scrollIntoView({
            behavior: "smooth"
        });
    }

    function selectEvent(button, eventName) {

        selectedSports = eventName;

        document.querySelectorAll(".event").forEach(function(item) {
            item.classList.remove("selected");
        });

        button.classList.add("selected");

        document.getElementById("sportsEvent").value = eventName;

        document.getElementById("registration").scrollIntoView({
            behavior: "smooth"
        });
    }

    document.getElementById("registrationForm")
    .addEventListener("submit", function(event) {

        event.preventDefault();

        if (!this.reportValidity()) {
            return;
        }

        alert("Registration Successful!");

        document.getElementById("thanks").scrollIntoView({
            behavior: "smooth"
        });

    });

    function resetForm() {

        document.getElementById("registrationForm").reset();

        document.querySelectorAll(".event").forEach(function(item) {
            item.classList.remove("selected");
        });

        selectedSports = "";

        document.getElementById("home").scrollIntoView({
            behavior: "smooth"
        });
    }

</script>

</body>
</html>

```

## OUTPUT:
![alt text](<Screenshot (145).png>)
![alt text](<Screenshot (146).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
