# Personal Portfolio Website

A responsive, single-page personal portfolio website designed to showcase my academic background, research experience, and key projects in Electronic Circuits and Systems, VLSI Design, and ML Hardware Accelerators.

## 🚀 Overview

This portfolio serves as a central hub for my professional identity. It highlights my M.S. coursework at UC San Diego, my B.Tech foundation from IIT Bombay, and my hands-on experience in RTL design, full-custom analog CMOS, and embedded systems. 

The site features a modern dark theme, smooth scrolling navigation, and interactive elements to effectively present my skills, experience, and downloadable resume.

## ✨ Features

* **Single-Page Application (SPA) Feel:** Smooth, animated scrolling and dynamic section loading without page refreshes.
* **Responsive Design:** Fully mobile-friendly layout built on the Bootstrap framework.
* **Interactive Hero Section:** Features a dynamic typing animation to cycle through professional roles.
* **Categorized Project Portfolio:** A grid layout with Isotope filtering to easily sort through Research Experience and Key Course Projects.
* **Visual Skill Badges:** Clean, uniform badges combining Devicon SVGs and text to showcase programming languages and EDA software proficiencies.
* **Embedded Resume:** An integrated PDF viewer that allows visitors to read my resume directly on the page, complete with a direct download button.

## 🛠️ Technologies Used

* **Frontend:** HTML5, CSS3
* **Scripting:** JavaScript, jQuery
* **Framework:** Bootstrap 4
* **Libraries & Plugins:**
  * [Typed.js](https://mattboldt.com/demos/typed-js/) - Typing animation in the header.
  * [Isotope](https://isotope.metafizzy.co/) - Filtering and sorting for the projects grid.
  * [Venobox](https://veno.es/venobox/) - Lightbox plugin for project detail popups.
  * [Owl Carousel](https://owlcarousel2.github.io/OwlCarousel2/) - For any slider elements.
  * [Waypoints](http://imakewebthings.com/waypoints/) - Triggering animations on scroll.
* **Icons:** Boxicons, Remixicon, Icofont, and [Devicon](https://devicon.dev/) (for tech stack logos).

## 📁 Directory Structure

```text
├── index.html                  # Main HTML file containing all sections
├── README.md                   # Project documentation
└── assets/
    ├── css/
    │   └── style.css           # Main stylesheet including custom overrides
    ├── js/
    │   └── main.js             # Main JavaScript file for interactivity
    ├── img/                    # Directory for profile pictures and project thumbnails
    │   ├── education/          # University logos (UCSD, IITB)
    │   └── project/            # Project thumbnail images
    ├── resume/
    │   └── Rohan_Nafde_Resume.pdf # Downloadable/embedded resume file
    └── vendor/                 # Third-party CSS/JS libraries (Bootstrap, jQuery, etc.)