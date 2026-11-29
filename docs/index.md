---
description: Portfolio of Zoraiz Lajwer — GIS analyst and researcher in remote sensing, gis and spatial data science.
hide:
  - toc
  - navigation
---

<div class="hero">
  <img src="assets/images/profile.webp" alt="Portrait of Zoraiz Lajwer" class="profile-photo" width="255" height="255" fetchpriority="high">
  <div>
    <h1>Zoraiz Lajwer</h1>
    <p><strong>Geospatial Analyst | Cartography & Map Design</strong></p>
    <!-- <p><em>Turning Satellite Imagery into Spatial Insights</em></p> -->
  </div>
</div>

---

## About Me

<div class="about-section" markdown>
<div class="about-text" markdown>

I'm a geospatial analyst who builds tools and designs maps. I enjoy turning satellite imagery and spatial data into clear analysis, well-designed cartography, and practical digital tools.
 
I'm in my final year of a BS in Geographic Information Systems at the University of the Punjab (CGPA 3.71), with a 9-month GIS internship at City Pulse.
 
What I work with
 • Remote sensing: satellite imagery analysis with Google Earth Engine and ArcGIS Pro
 • Cartography: large-format and thematic map design (ArcGIS Pro, QGIS)
 • Spatial analysis and data: vector and raster analysis, PostGIS
 • Building tools: automating workflows and creating small tools with Python and JavaScript
 
I also build side projects, like Spotibar, an open-source Rainmeter skin, because I enjoy understanding how systems work.
 
Open to: GIS analyst, cartography and remote sensing opportunities (internships and remote work welcome).

**Focus areas:** gis,  remote-sensing,  cartography, webgis.


</div>

<!-- Optional image: add docs/assets/images/about.png, then uncomment.
<div class="about-image">
  <img src="assets/images/about.png" alt="Zoraiz Lajwer at work">
</div>
-->

</div>

---

[View My Projects :material-arrow-right:](projects/index.md){ .md-button .md-button--primary }
<!-- [Download CV :material-download:](assets/ZoraizLajwer_CV.pdf){ .md-button } -->

---

## Skills

<div class="grid cards" markdown>

- :material-layers:{ .lg .middle } **GIS & Remote Sensing**

    ---

    - ArcGIS, ArcGIS Pro
    - QGIS
    - Google Earth Engine

- :material-code-braces:{ .lg .middle } **Programming**

    ---

    - Python
    - JavaScript (Google Earth Engine)


</div>


---

## Connect

[GitHub :fontawesome-brands-github:](https://github.com/zoraizlajwer){ .md-button }
[LinkedIn :fontawesome-brands-linkedin:](https://www.linkedin.com/in/zoraizlajwer/){ .md-button }
<button id="emailBtn" onclick="copyAndMail()" class="md-button">Email :material-email:</button>

<script>
function copyAndMail() {
  const email = "zoraizlajwer.gis@gmail.com";
  const btn = document.getElementById("emailBtn");

  // 1. Copy the email to the visitor's clipboard
  navigator.clipboard.writeText(email).then(() => {
    // 2. Visual feedback: Change the button state
    const originalContent = btn.innerHTML;
    btn.innerHTML = "Copied to Clipboard";
    btn.classList.add("md-button--primary"); // Gives it a filled color state if supported
    
    // 3. Trigger the email client safely in the same window context
    window.location.href = `mailto:${email}`;

    // 4. Reset the button text back to normal after 2.5 seconds
    setTimeout(() => {
      btn.innerHTML = originalContent;
      btn.classList.remove("md-button--primary");
    }, 1000);
  }).catch(err => {
    // Fallback: If clipboard fails, still try to launch the email client
    window.location.href = `mailto:${email}`;
  });
}
</script>
