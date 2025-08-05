<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Web Developer Portfolio</title>
    <link rel="stylesheet" href="portfolio.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"> </head>
<body>

    <header class="header">
        <a href="#" class="logo">Laxmipriya</a>
        <nav class="navbar">
            <a href="#home" class="active">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
        <div id="menu-btn" class="fas fa-bars"></div>
    </header>

    <section class="home" id="home">
        <div class="home-content">
            <h3>Hi, My name is </h3>
            <h1>Laxmipriya</h1>
            <p>I'm a passionate beginner web developer eager to build engaging and user-friendly web applications. I love bringing ideas to life through code!</p>
            <div class="social-media">
                <a href="https://www.linkedin.com/in/laxmipriya-swain-a74397362" target="_blank"><i class="fab fa-linkedin-in"></i></a>
                <a href="https://github.com/Khusi78999" target="_blank"><i class="fab fa-github"></i></a>
                <a href="mailto:your.swainlaxmipriya872@gmail.com"><i class="fas fa-envelope"></i></a>
            </div>
            <a href="#projects" class="btn">View My Work</a>
        </div>
        <div class="home-img">
            <img src="home.jpg" alt="Your Profile Picture">
        </div>
    </section>

    <section class="about" id="about">
        <h2 class="heading">About <span>Me</span></h2>
        <div class="about-content">
            <p>Hello! I'm Laxmipriya, a budding web developer with a strong foundation in HTML, CSS, and JavaScript. I'm currently expanding my knowledge in [mention a framework/library you're learning, e.g., React, Node.js].</p>
            <p>I enjoy solving problems and creating intuitive user experiences. My goal is to contribute to meaningful projects and continuously learn and grow in the exciting world of web development.</p>
            <p>Outside of coding, I enjoy [mention a hobby, e.g., reading,singing].</p>
            <a href="resume khusi.pdf" download class="btn">Download CV</a>
        </div>
    </section>

    <section class="skills" id="skills">
        <h2 class="heading">My <span>Skills</span></h2>
        <div class="skills-container">
            <div class="skill-item">
                <i class="fab fa-html5"></i>
                <h3>HTML5</h3>
            </div>
            <div class="skill-item">
                <i class="fab fa-css3-alt"></i>
                <h3>CSS3</h3>
            </div>
            <div class="skill-item">
                <i class="fab fa-js"></i>
                <h3>JavaScript</h3>
            </div>
            <div class="skill-item">
                <i class="fab fa-git-alt"></i>
                <h3>Git & GitHub</h3>
            </div>
            <div class="skill-item">
                <i class="fas fa-terminal"></i>
                <h3>Command Line</h3>
            </div>
            <div class="skill-item">
                <i class="fab fa-react"></i>
                <h3>React (Beginner)</h3>
            </div>
        </div>
    </section>

    <section class="projects" id="projects">
        <h2 class="heading">My <span>Projects</span></h2>
        <div class="projects-container">
            <div class="project-card">
                <img src="student.jpg" alt="">
                <h3>STUDENT MANAGEMENT SYSTEM</h3>
                <p>A student management system project aims to streamline administrative tasks and enhance communication within educational institutions by managing student data, attendance, grades, and communication. This system centralizes information, improving efficiency for administrators, teachers, and students alike. </p>
                
            </div>
            <div class="project-card">
                <img src="LIBRARY.jpg" alt="">
                <h3>LIBRARY MANAGEMENT SYSTEM</h3>
                <p>A Library Management System project aims to digitize and automate library operations, replacing manual record-keeping with a computerized system. It typically involves managing book information, member details, borrowing/returning processes, and potentially features like user login, admin oversight, and notifications. This project enhances efficiency, reduces errors, and provides a user-friendly experience for both librarians and patrons. </p>
            </div>
            <div class="project-card">
                <img src="UNIVERSITY.jpg" alt="">
                <h3>BIGGEST UNIVERSITY</h3>
                <p>A top university excels in academics, offers diverse programs, and boasts a strong faculty. It also provides a vibrant campus life, robust research opportunities, and excellent placement records. Furthermore, a best university fosters a supportive learning environment and contributes to student success</p>
            </div>
        </div>
    </section>

    <section class="contact" id="contact">
        <h2 class="heading">Contact <span>Me</span></h2>
        <form action="https://formspree.io/f/yourformid" method="POST" class="contact-form">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="email" placeholder="Your Email" required>
            <input type="text" name="subject" placeholder="Subject">
            <textarea name="message" cols="30" rows="10" placeholder="Your Message" required></textarea>
            <button type="submit" class="btn">Send Message</button>
        </form>
    </section>

    <footer class="footer">
        <div class="footer-text">
            <p>&copy; 2025 Your Name. All Rights Reserved.</p>
        </div>
        <div class="footer-icon-top">
            <a href="#home"><i class="fas fa-arrow-up"></i></a>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
