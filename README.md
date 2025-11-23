# Chiabeatz <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>James NIELEN NGONG - Portfolio</title>
<meta name="theme-color" content="#0d0d0d">
<style>
/* --- Global Styles --- */
body {
    margin:0;
    font-family: 'Arial', sans-serif;
    background: #0d0d0d;
    color: #fff;
    overflow-x: hidden;
}

/* Particle Canvas */
#neonCanvas {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    z-index: -1;
    pointer-events: none;
    background: #0d0d0d;
}

/* Section Styles with Neon Gradient */
section {
    padding: 70px 20px;
    max-width: 900px;
    margin: 40px auto;
    border-radius: 15px;
    background: linear-gradient(270deg, #ff6ec4, #7873f5, #00ffff, #fffb00);
    background-size: 800% 800%;
    animation: gradientShift 20s ease infinite;
    box-shadow: 0 0 30px rgba(0,255,255,0.3), 0 0 60px rgba(255,110,196,0.3);
}
@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}

/* Neon Flicker Text */
@keyframes neonFlicker {
    0%, 19%, 21%, 23%, 25%, 54%, 56%, 100% {
        text-shadow:0 0 5px #0ff,0 0 10px #ff6ec4,0 0 20px #fffb00,0 0 30px #00ffff;
    }
    20%, 22%, 24%, 55% { text-shadow:none; }
}
h1,h2,.card h3,.card p { animation: neonFlicker 2s infinite alternate; }

/* Card Styles */
.card {
    background: rgba(0,0,0,0.6);
    padding: 25px;
    border-radius: 15px;
    margin-bottom: 25px;
    box-shadow: 0 0 15px #0ff, 0 0 30px #ff6ec4;
    transition: transform 0.3s, box-shadow 0.3s;
}

/* Gallery Grid */
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px,1fr));
    gap: 15px;
}
.gallery-grid img {
    width: 100%;
    border-radius: 10px;
    filter: drop-shadow(0 0 5px #0ff) drop-shadow(0 0 10px #ff6ec4);
}

/* Floating Donate Button */
#floatingBtn {
    position: fixed;
    bottom: 25px; right: 25px;
    background: linear-gradient(90deg,#ff6ec4,#00ffff);
    padding: 15px 20px;
    border-radius: 50px;
    color: #000; font-weight:700;
    text-decoration: none;
    box-shadow:0 0 15px #ff6ec4,0 0 30px #00ffff,0 0 50px #fffb00;
    animation: neonPulse 1.8s ease-in-out infinite alternate;
    z-index:999;
    transition: transform 0.3s, box-shadow 0.3s;
}
#floatingBtn:hover {
    transform: scale(1.15);
    box-shadow:0 0 25px #ff6ec4,0 0 50px #00ffff,0 0 70px #fffb00;
}
@keyframes neonPulse {
    0%{box-shadow:0 0 15px #ff6ec4,0 0 30px #00ffff,0 0 50px #fffb00;}
    50%{box-shadow:0 0 25px #ff6ec4,0 0 50px #00ffff,0 0 80px #fffb00;}
    100%{box-shadow:0 0 15px #ff6ec4,0 0 30px #00ffff,0 0 50px #fffb00;}
}

/* Floating Social Bar */
#floatingSocial {
    position: fixed; top:50%; left:10px;
    transform: translateY(-50%);
    display:flex; flex-direction:column; gap:20px; z-index:999;
}
#floatingSocial a img {
    filter: drop-shadow(0 0 5px #0ff) drop-shadow(0 0 10px #ff6ec4);
    transition: transform 0.3s, filter 0.3s;
    border-radius: 50%;
}
#floatingSocial a img:hover {
    transform: scale(1.3) rotate(-10deg);
    filter: drop-shadow(0 0 15px #0ff) drop-shadow(0 0 30px #ff6ec4) drop-shadow(0 0 45px #fffb00);
}

/* Blog Post Cards */
.blog-post { margin-bottom:25px; }
.blog-post h3 { margin-bottom:10px; }

/* Payments Section */
#payments .card { text-align:center; }

/* Mobile Optimization */
@media (max-width:600px){
    #floatingSocial { left:5px; gap:12px; }
    #floatingSocial a img { width:35px;height:35px; }
    #floatingBtn { bottom:15px; right:15px; padding:10px 15px; font-size:14px; }
    section { padding:50px 15px; border-radius:10px; }
    .card { padding:15px; margin-bottom:20px; box-shadow:0 0 10px #0ff,0 0 20px #ff6ec4; }
    .card h3 { font-size:1.2rem; }
    .card p { font-size:0.95rem; }
    .gallery-grid { grid-template-columns:repeat(auto-fit,minmax(140px,1fr)); gap:10px; }
    h1 { font-size:1.8rem; } h2 { font-size:1.4rem; }
    .blog-post p { font-size:0.95rem; }
}
</style>
</head>
<body>

<!-- Particle Background -->
<canvas id="neonCanvas"></canvas>

<!-- Floating Donate Button -->
<a href="#payments" id="floatingBtn">💸 Donate / Contact</a>

<!-- Floating Social Bar -->
<div id="floatingSocial">
    <a href="https://www.facebook.com/YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/124/124010.png" alt="Facebook"></a>
    <a href="https://www.tiktok.com/@YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/3046/3046121.png" alt="TikTok"></a>
    <a href="https://www.instagram.com/YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/174/174855.png" alt="Instagram"></a>
</div>

<!-- About Section -->
<section id="about">
<h1>About Me</h1>
<div class="card">
<p>Hello! I’m <strong>James NIELEN NGONG</strong>, a passionate developer and designer creating vibrant web experiences.</p>
</div>
</section>

<!-- Projects Section -->
<section id="projects">
<h2>Projects</h2>
<div class="card">
<h3>Project 1</h3>
<p>Awesome web project description here.</p>
</div>
<div class="card">
<h3>Project 2</h3>
<p>Another exciting project description.</p>
</div>
</section>

<!-- Resume Section -->
<section id="resume">
<h2>Resume</h2>
<div class="card">
<p>Download my resume <a href="#" style="color:#0ff;">here</a>.</p>
</div>
</section>

<!-- Contact/Payments Section -->
<section id="payments">
<h2>Contact & Payments</h2>
<div class="card">
<p>Name: James NIELEN NGONG</p>
<p>Phone: 678339048 (MTN Mobile Money Cameroon)</p>
<p>Scan QR to pay:</p>
<img src="https://api.qrserver.com/v1/create-qr-code/?data=tel:+237678339048&size=150x150" alt="MTN QR Code">
</div>
</section>

<!-- Gallery Section -->
<section id="gallery">
<h2>Gallery</h2>
<div class="gallery-grid">
<img loading="lazy" src="https://source.unsplash.com/400x300/?nature,1" alt="Gallery Image 1">
<img loading="lazy" src="https://source.unsplash.com/400x300/?nature,2" alt="Gallery Image 2">
<img loading="lazy" src="https://source.unsplash.com/400x300/?technology,1" alt="Gallery Image 3">
<img loading="lazy" src="https://source.unsplash.com/400x300/?technology,2" alt="Gallery Image 4">
</div>
</section>

<!-- Blog Section -->
<section id="blog">
<h2>Blog</h2>
<div class="blog-post card">
<h3>Blog Post 1</h3>
<p>Exciting article content goes here.</p>
</div>
<div class="blog-post card">
<h3>Blog Post 2</h3>
<p>Another amazing article summary.</p>
</div>
</section>

<!-- Social Media Section -->
<section id="social">
<h2>Social Media</h2>
<div class="card" style="text-align:center; display:flex; justify-content:center; gap:25px; flex-wrap:wrap;">
<a href="https://www.facebook.com/YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/124/124010.png" alt="Facebook" width="50" height="50"></a>
<a href="https://www.tiktok.com/@YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/3046/3046121.png" alt="TikTok" width="50" height="50"></a>
<a href="https://www.instagram.com/YOUR_USERNAME" target="_blank"><img src="https://cdn-icons-png.flaticon.com/512/174/174855.png" alt="Instagram" width="50" height="50"></a>
</div>
</section>

<!-- --- Scripts --- -->
<script>
// Particle Background
const canvas = document.getElementById('neonCanvas');
const ctx = canvas.getContext('2d');
let w = canvas.width = window.innerWidth;
let h = canvas.height = window.innerHeight;
window.addEventListener('resize', () => { w = canvas.width = window.innerWidth; h = canvas.height = window.innerHeight; });

const particles = [];
const particleCount = 50;
for(let i=0;i<particleCount;i++){
    particles.push({x:Math.random()*w,y:Math.random()*h,radius:Math.random()*3+1,dx:(Math.random()-0.5)*0.7,dy:(Math.random()-0.5)*0.7,color:`hsl(${Math.random()*360},100%,50%)`});
}
function animate(){
    ctx.clearRect(0,0,w,h);
    for(let p of particles){
        ctx.beginPath();
        ctx.arc(p.x,p.y,p.radius,0,Math.PI*2);
        ctx.fillStyle = p.color;
        ctx.shadowBlur = 15;
        ctx.shadowColor = p.color;
        ctx.fill();
        p.x+=p.dx; p.y+=p.dy;
        if(p.x>w)p.x=0;if(p.x<0)p.x=w;if(p.y>h)p.y=0;if(p.y<0)p.y=h;
    }
    for(let i=0;i<particles.length;i++){
        for(let j=i+1;j<particles.length;j++){
            let dx=particles[i].x-particles[j].x;
            let dy=particles[i].y-particles[j].y;
            let dist=Math.sqrt(dx*dx+dy*dy);
            if(dist<120){
                ctx.beginPath();
                ctx.moveTo(particles[i].x,particles[i].y);
                ctx.lineTo(particles[j].x,particles[j].y);
                ctx.strokeStyle=`rgba(0,255,255,${1-dist/120})`;
                ctx.lineWidth=1; ctx.stroke();
            }
        }
    }
    requestAnimationFrame(animate);
}
animate();

// Floating Social Bar - Highlight Active Section
const socialIcons = {
    about: document.querySelector('#floatingSocial a:nth-child(1)'),
    projects: document.querySelector('#floatingSocial a:nth-child(2)'),
    contact: document.querySelector('#floatingSocial a:nth-child(3)')
};
const sections = {
    about: document.getElementById('about'),
    projects: document.getElementById('projects'),
    contact: document.getElementById('payments')
};
window.addEventListener('scroll',()=>{
    const scrollY=window.scrollY+window.innerHeight/2;
    for(const[key,section] of Object.entries(sections)){
        const top=section.offsetTop;
        const bottom=top+section.offsetHeight;
        if(scrollY>=top&&scrollY<=bottom){
            for(const icon of Object.values(socialIcons)){
                icon.style.filter="drop-shadow(0 0 5px #0ff) drop-shadow(0 0 10px #ff6ec4)";
                icon.style.transform="scale(1) rotate(0deg)";
            }
            socialIcons[key].style.filter="drop-shadow(0 0 15px #ff6ec4) drop-shadow(0 0 30px #0ff) drop-shadow(0 0 50px #fffb00)";
            socialIcons[key].style.transform="scale(1.4) rotate(-10deg)";
        }
    }
});
</script>

</body>
</html>
