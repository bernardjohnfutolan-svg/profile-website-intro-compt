BERNARD JOHN J. FUTOLAN - PERSONAL PORTFOLIO

PROJECT CONTENTS
- index.html: the website content and section structure
- style.css: colors, typography, layout, cards, and responsive design
- script.js: mobile navigation and active navigation highlighting
- images/: personal photographs and hobby visuals
- icons/: SVG icons used in the skills and contact sections

HOW TO OPEN THE WEBSITE
1. Extract the Personal-Portfolio folder if it is inside a ZIP file.
2. Open the folder.
3. Double-click index.html.
4. The website should open in your browser.

The local HTML, CSS, JavaScript, photographs, and SVG icons do not require hosting.
The Google Fonts used for typography need an internet connection. If offline use is
required, remove the Google Fonts link from index.html; the browser will use the
fallback Georgia and Arial fonts listed in style.css.

HOW TO REPLACE A PHOTO
1. Open the images folder.
2. Replace the relevant image with your new photo.
3. Keep the exact same filename, or update the matching src path in index.html.
4. Save index.html and refresh the browser.

PHOTO FILES AND THEIR PURPOSE
- 01_profile_formal_portrait.png: homepage profile photograph
- 02_about_graduation_selfie.jpg: About Me photograph
- 03_honors_recognition_group_photo.jpg: Achievements photograph
- 04_hobby_music_headphones.jpg: music hobby card (illustrative visual)
- 05_hobby_online_gaming_setup.jpg: online gaming hobby card (illustrative visual)
- 06_hobby_movie_night.jpg: movie hobby card (illustrative visual)

FACEBOOK LINK
The Facebook link currently opens https://www.facebook.com/ as a placeholder.
To use your actual profile, open index.html, find the Facebook contact link, and
replace https://www.facebook.com/ with your complete Facebook profile URL.

FIVE EASY DEMONSTRATION MODIFICATIONS
1. Change the website background:
   In style.css, find --cream: #F8F7F3; inside :root and change the color value.
2. Change the main heading size:
   In style.css, find .hero h1 and change its font-size value.
3. Replace the profile picture:
   Replace images/01_profile_formal_portrait.png with another image using the same
   filename, or update the image src in index.html.
4. Change a section title:
   In index.html, find a heading such as <h2>Things I <em>enjoy.</em></h2> and edit
   the words between the heading tags.
5. Change the card spacing:
   In style.css, find .hobby-grid and adjust the gap value.

IMPORTANT HTML AND CSS CONCEPTS FOR THE DEMONSTRATION
- HTML5 gives the page its structure. Elements such as header, nav, main, section,
  article, and footer describe the purpose of different content areas.
- Navigation links use href values such as #about to jump to sections with matching
  id values.
- Images are inserted with the img element. The alt attribute describes each image
  for visitors who use assistive technology or cannot see the image.
- CSS variables in :root store reusable colors, fonts, and layout values.
- Flexbox is used for one-dimensional layouts, such as the navigation and buttons.
- CSS Grid is used for multi-column layouts, such as the hero, skills, and hobby cards.
- Media queries change the layout for smaller screens.
- Hover effects use :hover and CSS transitions to provide subtle feedback.
- Smooth scrolling is enabled with scroll-behavior: smooth.
- JavaScript toggles the mobile menu and highlights the navigation link for the
  section currently being viewed.

NOTE
The provided recognition photo is a group photograph. It is used as a genuine
recognition-day memory and is not presented as an individual certificate. No school
logos, school photos, or individual certificates have been fabricated.
