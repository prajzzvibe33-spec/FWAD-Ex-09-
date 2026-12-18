Ex-09- Event Registration using Figma

## AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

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
Select the specific frame while generating code using the Anima plugin.

## CODE:
``` html

<!DOCTYPE html>
<html>
<head>
    <title>Blush Events</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h2>♡ Blush Events</h2>
    <a href="#register">Register Now</a>
</header>

<section class="hero">
    <p class="tag">YOU ARE INVITED ✨</p>
    <h1>Make Memories<br>With Us.</h1>
    <p>A little celebration, a lot of beautiful moments.</p>
    <a href="#register" class="btn">Join the Event ♡</a>
</section>

<section class="details">
    <div>
        <h3>📅 Date</h3>
        <p>25 January 2027</p>
    </div>
    <div>
        <h3>📍 Venue</h3>
        <p>Chennai, India</p>
    </div>
    <div>
        <h3>⏰ Time</h3>
        <p>10:00 AM onwards</p>
    </div>
</section>

<section class="registration" id="register">
    <h2>Save Your Spot ♡</h2>
    <p>We would love to have you there!</p>

    <form id="eventForm">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>

        <select required>
            <option value="">Select your ticket</option>
            <option>Regular Pass</option>
            <option>VIP Pass</option>
        </select>

        <textarea placeholder="Any message?"></textarea>

        <button type="submit">Register Now ♡</button>
    </form>

    <p id="message"></p>
</section>

<footer>
    Made with love ♡ | Blush Events 2027
</footer>

<script src="script.js"></script>
</body>
</html>
```


## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (296)" src="https://github.com/user-attachments/assets/1e508d48-b531-4cee-a74f-1685fa641451" />
<img width="1920" height="1080" alt="Screenshot (297)" src="https://github.com/user-attachments/assets/39b2faff-083b-449a-b255-7074ad842735" />
<img width="1920" height="1080" alt="Screenshot (298)" src="https://github.com/user-attachments/assets/ae9d27fc-39f0-4bf5-9a33-9e6685edc9f0" />

## RESULT:
The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
