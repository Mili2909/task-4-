<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Portfolio</title>
    <link rel="stylesheet" href="potfolio.css">
</head>
<body>

  <!----------------------------------- nav bar section------------------------------------------------------------------>

   <nav class="navbar">
      <div class="logo">Mili</div>
      <ul class="nav-links">
         <li><a href="#home">Home</a></li>
         <li><a href="#about">About</a></li>
         <li><a href="#skills">Skills</a></li>
         <li><a href="#contact">Contact</a></li>
      </ul>
   </nav>

  <!-- -----------------------------------image section ----------------------------------------------------------------->

  <section class="home" id="home">
    <div class="right-side">
      <div class="home-content">
        <h3>Hello, It's Me</h3>
        <h1>Mili </h1>
        <h3>And I'm a <span class="typing-text"></span></h3>
        <p>Passionate about turning ideas into interactive and dedicated to crafting user-friendly web experience. </p>
        <div class="social-media">
          <a href="#"><i class="fa-brands fa-linkedin"></i></a>
          <a href="#"><i class="fa-solid fa-envelope"></i></a>
        </div>
      </div>
    </div>
    
  </section>
 
 <!-- -----------------------------------about section ----------------------------------------------------------------->

  <section class="about" id="about">
    <div class="container">
      <div class="row">
        <div class="about-col-1">
          <img src="images/me3.jpg" >
        </div>
          <div class="about-col-2">
            <h1 class="sub-title">About Me</h1>
            <p>  I'm a self-driven fronted developer with a deep passion for building beautiful and functional web interface. I love crafting intractive designs. I enjoy transforming ideas into reality through code, focusing on smooth user experience and responsive design. I'm always eager to learn, grow , and take on new challenges in the fast-evolving tech world. I'm excited about creating digital experiences that make an impact and always up for the next coding adventure!</p>
            <div class="tab-titles">
              <p class="tab-links active-link" onclick="opentab('Education')">Education</p>
            
            </div>
            <div class="tab-contents active-tab" id="Education">
              <ul>
                <li><span>Graduation   (2023 -2027)</span><br>Guru Jambheshwar University Of Science And Technology (Hisar)</li>
                <li><span>Sr. Sec. Education (2022 - 2023) 78.20%</span><br>St. Vivekanand Millennium School (pinjore)</li>
                <li><span>Sec. Education (2020 - 2021) 89.60%</span><br>St. Vivekanand Millennium School(pinjore)</li>
              </ul>
            </div>
            <div class="tab-contents" id="Experience">
              <ul>
                  <li><span>Campus / Event Roles</span><br>Building Coordinator- Career Verse 2025 </li>
              </ul>
            </div>
          </div>
      </div>
    </div>
  </section>

 <!---------------------------------------------- skills section ------------------------------------------------------>

  <section class="skills" id="skills">
    <h2 class="heading">My <span>Skills</span></h2>
    <div class="skills-row">
      <div class="skills-column">
        <h3 class="title">Coding skills</h3>     
        <div class="skills-box">
          <div class="skills-content">

            <div class="progress">
                <h3>HTML<span>90%</span></h3>
              <div class="bar">
              <span class="fill" style="width: 70%;"></span></div>
            </div>

            <div class="progress">
              <h3>OOPS<span>75%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 75%;"></span></div>
            </div>

            <div class="progress">
              <h3>JAVA<span>60%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 80%;"></span></div>
            </div>

            <div class="progress">
              <h3>C++<span>65%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 65%;"></span></div>
            </div>

            <div class="progress">
              <h3>C<span>90%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 90%;"></span></div>
            </div>

          </div>
        </div>
      </div>

      <div class="skills-column">
        <h3 class="title">Soft skills</h3>      
        <div class="skills-box">
          <div class="skills-content">

            <div class="progress">
              <h3>Team Collaboration <span>95%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 95%;"></span></div>
            </div>

            <div class="progress">
              <h3>Communication<span>83%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 83%;"></span></div>
            </div>
          
            <div class="progress">
             <h3>Problem Solving<span>67%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 67%;"></span></div>
            </div>

            <div class="progress">
              <h3>Leadership<span>80%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 80%;"></span></div>
            </div>

            <div class="progress">
              <h3>Time Management<span>72%</span></h3>
              <div class="bar">
              <span  class="fill" style="width: 72%;"></span></div>
            </div>

          </div>
        </div>
      </div>

    </div>
  </section>
 
 <!--------------------------------------------- Contact Section ----------------------------------------------------->

  <section class="contact" id="contact">
    <h2 class="heading">Contact<span> Me!</span></h2>
    <form action="#">
      <div class="input-box">

        <div class="input-field">
          <input type="text" placeholder="Full Name" required>
          <span class="focus"></span>
        </div>

        <div class="input-field">
          <input type="text" placeholder="Email Address" required>
          <span class="focus"></span>
        </div>

        <div class="input-field">
          <input type="text" placeholder="Mobile Number" required>
          <span class="focus"></span>
        </div>

        <div class="input-field">
          <input type="text" placeholder="Email Subject" required>
          <span class="focus"></span>
        </div>

      </div>
      <div class="textarea-field">
        <textarea name="" id="" cols="30" rows="10" placeholder="Your Message" required></textarea>
        <span class="focus"></span>
      </div>

      <div class="btn-box btns">
        <button type="submit" class="btn">Submit</button>
      </div>
    </form>
  </section>

 <!--------------------------------------------- footer section starts------------------------------------------------->

  <footer class="footer">
    <div class="footer-text">
      <p>Copyright & Copy;  by Mili | All Rights Reserved.</p>
    </div>
    <div class="footer-iconTop">
      <a href="#"><i class="fa-solid fa-arrow-up"></i></a>
    </div>
  </footer>

  <script>
    var tablinks = document.getElementsByClassName("tab-links");
    var tabcontents = document.getElementsByClassName("tab-contents");
    var activeTab = null;

    function opentab(tabname) {
      const tabToToggle = document.getElementById(tabname);

      // If the clicked tab is already active, hide it
      if (activeTab === tabname) {
        tabToToggle.classList.remove("active-tab");
        for (let tablink of tablinks) {
          tablink.classList.remove("active-link");
        }
        activeTab = null;
      } else {
        for (let tablink of tablinks) {
          tablink.classList.remove("active-link");
        }
        for (let tabcontent of tabcontents) {
          tabcontent.classList.remove("active-tab");
        }
        document.querySelector([onclick="opentab('${tabname}')"]).classList.add("active-link");
        tabToToggle.classList.add("active-tab");
        activeTab = tabname;
      }
    }
  </script>

  <script>
    const typedTextSpan = document.querySelector(".typing-text");
    const textArray = ["Frontend Developer"];


  const typingDelay = 70;      
  const erasingDelay = 50;    
  const newTextDelay = 1000;   

    let textArrayIndex = 0;
    let charIndex = 0;

    function type() {
      if (charIndex < textArray[textArrayIndex].length) {
        typedTextSpan.textContent += textArray[textArrayIndex].charAt(charIndex);
        charIndex++;
        setTimeout(type, typingDelay);
      } else {
        setTimeout(erase, newTextDelay);
      }
    }

    function erase() {
      if (charIndex > 0) {
        typedTextSpan.textContent = textArray[textArrayIndex].substring(0, charIndex - 1);
        charIndex--;
        setTimeout(erase, erasingDelay);
      } else {
        setTimeout(type, typingDelay);
      }
    }

    document.addEventListener("DOMContentLoaded", () => {
      if (textArray.length) setTimeout(type, newTextDelay);
    });
  </script>

</body>
</html>
