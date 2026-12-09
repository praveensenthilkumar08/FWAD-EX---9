# FWAD-EX---9
Ex09 Event Registration Web Application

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

Step 7:
Link frames to show navigation or interactions.

Step 8:
Select the specific frame while generating code using Anima plugin.

CODE:

html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Event Registration</title>
<style>
  body { font-family: Arial, sans-serif; margin: 0; background: #F4F6FD; color: #1A1D33; }
  .navbar { background: #2B3A8F; color: white; padding: 16px 24px; display: flex; justify-content: space-between; }
  .container { max-width: 900px; margin: auto; padding: 30px 20px; }
  .screen { display: none; }
  .active { display: block; }
  .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 20px; }
  .card { background: white; border: 1px solid #D9DEF2; border-radius: 12px; padding: 20px; }
  .date { color: #2B3A8F; font-weight: bold; }
  .btn { background: #F2A93B; border: none; padding: 10px 18px; border-radius: 8px; cursor: pointer; font-weight: bold; }
  .btn2 { background: white; border: 2px solid #2B3A8F; color: #2B3A8F; padding: 10px 18px; border-radius: 8px; cursor: pointer; }
  .form-box { background: white; padding: 25px; border-radius: 12px; max-width: 450px; margin: auto; }
  label { display: block; margin-top: 12px; font-weight: bold; }
  input, select { width: 100%; padding: 10px; margin-top: 5px; border: 1px solid #D9DEF2; border-radius: 6px; }
  .error { color: red; font-size: 13px; }
  .center { text-align: center; }
  .regid { border: 2px dashed #F2A93B; padding: 8px; display: inline-block; font-weight: bold; margin: 15px; }
</style>
</head>
<body>

<div class="navbar"><h2>TechFest 2026</h2><span>Event Registration</span></div>

<div class="container">

  <!-- Frame 1: Home -->
  <div id="home" class="screen active">
    <h1>Pick an event and save your seat</h1>
    <p>Registration closes on 20 December 2026.</p>
    <div class="grid" id="eventList"></div>
  </div>

  <!-- Frame 2: Register -->
  <div id="register" class="screen">
    <div class="form-box">
      <h2>Register</h2>
      <p id="selectedEvent"></p>
      <label>Full name</label><input type="text" id="name">
      <div class="error" id="nameErr"></div>
      <label>Email</label><input type="email" id="email">
      <div class="error" id="emailErr"></div>
      <label>Phone number</label><input type="tel" id="phone" maxlength="10">
      <div class="error" id="phoneErr"></div>
      <label>Department</label>
      <select id="dept">
        <option value="">Select department</option>
        <option>CSE</option><option>IT</option><option>ECE</option>
        <option>EEE</option><option>MECH</option>
      </select>
      <div class="error" id="deptErr"></div>
      <br>
      <button class="btn" onclick="submitForm()">Register now</button>
      <button class="btn2" onclick="show('home')">Back to events</button>
    </div>
  </div>

  <!-- Frame 3: Success -->
  <div id="success" class="screen">
    <div class="form-box center">
      <h1>✅</h1>
      <h2>You're registered!</h2>
      <p id="msg"></p>
      <div class="regid" id="regId"></div><br>
      <button class="btn" onclick="show('home')">Register for another event</button>
    </div>
  </div>

</div>

<script>
  const events = [
    { title: "Hackathon", date: "22 Dec 2026", desc: "24-hour coding challenge in teams." },
    { title: "UI/UX Design Contest", date: "23 Dec 2026", desc: "Design a mobile app screen in Figma." },
    { title: "Paper Presentation", date: "23 Dec 2026", desc: "Present research on new technologies." },
    { title: "Web Development Workshop", date: "24 Dec 2026", desc: "Hands-on HTML, CSS and JavaScript." }
  ];
  let current = "";

  events.forEach(e => {
    let card = document.createElement("div");
    card.className = "card";
    card.innerHTML = `<p class="date">${e.date}</p><h3>${e.title}</h3><p>${e.desc}</p>`;
    let btn = document.createElement("button");
    btn.className = "btn";
    btn.innerText = "Register";
    btn.onclick = () => {
      current = e.title;
      document.getElementById("selectedEvent").innerText = e.title + " - " + e.date;
      show("register");
    };
    card.appendChild(btn);
    document.getElementById("eventList").appendChild(card);
  });

  function show(id) {
    document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
    document.getElementById(id).classList.add("active");
  }

  function submitForm() {
    let name = document.getElementById("name").value.trim();
    let email = document.getElementById("email").value.trim();
    let phone = document.getElementById("phone").value.trim();
    let dept = document.getElementById("dept").value;
    let valid = true;

    document.getElementById("nameErr").innerText = name ? "" : "Enter your full name.";
    document.getElementById("emailErr").innerText = /^\S+@\S+\.\S+$/.test(email) ? "" : "Enter a valid email.";
    document.getElementById("phoneErr").innerText = /^\d{10}$/.test(phone) ? "" : "Enter a 10-digit phone number.";
    document.getElementById("deptErr").innerText = dept ? "" : "Select your department.";

    if (!name || !/^\S+@\S+\.\S+$/.test(email) || !/^\d{10}$/.test(phone) || !dept) valid = false;

    if (valid) {
      document.getElementById("msg").innerText =
        "Thanks, " + name + ". Your seat for " + current + " is confirmed.";
      document.getElementById("regId").innerText = "TF26-" + Math.floor(10000 + Math.random() * 90000);
      show("success");
    }
  }
</script>

</body>
</html>

OUTPUT:
<img width="827" height="527" alt="image" src="https://github.com/user-attachments/assets/3ddf6782-2c20-4c9f-aa3a-59f21447cf62" />


Home Page: The page shows the TechFest 2026 navigation bar and the heading, along with event cards for Hackathon, UI/UX Design Contest, Paper Presentation and Web Development Workshop. Each card has a Register button.
Registration Page: The form has fields for Name, Email, Phone number and Department. Error messages appear for invalid or empty fields.
Success Page: The page shows a confirmation message with the event name and a unique registration ID, such as TF26-48213.

RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
