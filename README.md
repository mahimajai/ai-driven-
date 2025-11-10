
# AI-Driven

 Web Application for Text-to-Image Generation and Community “Stories” Sharing

## Project Overview

AI-Driven is a web application built using HTML, CSS, JavaScript (frontend) .It enables users to:

* Generate images from user-entered text (AI integration)
* Share those images as “stories” with others
* Authenticate / log in to the system and manage profiles


## Key Features

* **User Authentication** – login page (`login.html`), main user dashboard (`main.html`), user stories page (`mystories.html`).
* **Image Generation** – a “Create” page allows users to enter text; images are generated (via AI or API) and displayed/uploaded.
* **Responsive UI & Styling** – `style.css`, usage of imagery (`images1.jpeg`, `images2.jpeg`, …) and visual assets (`background.svg`, `logo5.JPG`) for polished UI.


##  Tech Stack
HTML5, CSS3, JavaScript
* **Tools**: VS Code, Git, GitHub
* **Design/Media**: JPEG/PNG image assets under `images*.jpeg`, `logo5.JPG`, etc.

## Project Structure

```
/
├── index.html            # Landing/home page  
├── login.html            # User login page  
├── main.html             # Dashboard or main user page  
├── explore.html          # Feed page to browse content  
├── mystories.html        # User’s personal stories/gallery  
├── style.css             # Global styles  
├── app.js                # Express.js backend application  
├── background.svg        # Decorative background asset  
├── logo5.JPG             # Project logo  
├── images1.jpeg… images15.jpeg   # Sample/generated images & gallery assets  
└── polygon-scatter-haikei.svg    # UI decorative asset  
```

##  How to Run Locally

1. Clone the repository

   ```bash
   git clone https://github.com/mahimajai/ai-driven-  
   cd ai-driven-
   ```
2. Install dependencies (ensure Node.js + npm installed)

   ```bash
   npm install
   ```
   or open main.html file with live server 
   
5. Open `index.html` (or appropriate URL) in a browser and start exploring.


