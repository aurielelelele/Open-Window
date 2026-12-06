
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #0b0b0b;
    color: white;
}

nav {
    display: flex;
    justify-content: space-between;
    padding: 25px 8%;
    align-items: center;
    position: sticky;
    top: 0;
    background: #0b0b0b;
    z-index: 10;
}

.logo {
    font-size: 24px;
    font-weight: bold;
}

nav a {
    color: #aaa;
    text-decoration: none;
    margin-left: 25px;
}

nav a:hover {
    color: white;
}

.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 80px 12%;
}

.hero p {
    color: #999;
    margin-bottom: 20px;
}

.hero h1 {
    font-size: clamp(45px, 8vw, 85px);
    line-height: 1.1;
    margin-bottom: 25px;
}

.hero span {
    color: #888;
}

.btn {
    display: inline-block;
    width: fit-content;
    padding: 14px 25px;
    border: 1px solid white;
    color: white;
    text-decoration: none;
    transition: 0.3s;
}

.btn:hover {
    background: white;
    color: black;
}

section {
    padding: 90px 12%;
}

.section-title {
    font-size: 35px;
    margin-bottom: 35px;
}

.about {
    color: #aaa;
    line-height: 1.8;
    max-width: 650px;
}

.projects {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 20px;
}

.project {
    background: #161616;
    padding: 30px;
    border: 1px solid #292929;
    transition: 0.3s;
}

.project:hover {
    transform: translateY(-8px);
    border-color: #888;
}

.project h3 {
    margin-bottom: 15px;
}

.project p {
    color: #999;
    line-height: 1.6;
}

.contact p {
    color: #aaa;
    margin-bottom: 25px;
}

footer {
    padding: 30px;
    text-align: center;
    color: #666;
    border-top: 1px solid #222;
}

@media(max-width: 600px) {
    nav {
        padding: 20px 5%;
    }

    nav a {
        margin-left: 10px;
        font-size: 12px;
    }

    section {
        padding: 65px 7%;
    }

    .hero {
        padding: 60px 7%;
    }
}
</style>
</head>

<body>

<nav>
    <div class="logo">RAY.</div>
    <div>
        <a href="#about">About</a>
        <a href="#work">Work</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<div class="hero">
    <p>HELLO, I'M RAY.</p>
    <h1>Creative mind.<br>
    <span>Digital creator.</span></h1>
    <p>Building ideas into meaningful digital experiences.</p>
    <a href="#work" class="btn">Explore my work ↗</a>
</div>

<section id="about">
    <h2 class="section-title">About Me.</h2>
    <p class="about">
        I'm a creative individual passionate about design,
        technology, and digital creativity. I enjoy exploring
        new ideas, learning new skills, and creating projects
        that represent my vision.
    </p>
</section>

<section id="work">
    <h2 class="section-title">Selected Work.</h2>

    <div class="projects">
        <div class="project">
            <h3>Project 01</h3>
            <p>Describe your first project here.</p>
        </div>

        <div class="project">
            <h3>Project 02</h3>
            <p>Describe your second project here.</p>
        </div>

        <div class="project">
            <h3>Project 03</h3>
            <p>Describe your third project here.</p>
        </div>
    </div>
</section>

<section id="contact" class="contact">
    <h2 class="section-title">Let's Connect.</h2>
    <p>Have a project or an interesting idea?</p>
    <a href="mailto:your@email.com" class="btn">
        Contact Me ↗
    </a>
</section>

<footer>
    © 2026 Ray. All rights reserved.
</footer>

</body>
</html>

HTML
