VANDU'S BIRTHDAY WEBSITE — QUICK SETUP

1) Add Vandu's photos:
   - Put 6 photos in assets/photos/
   - Name them exactly: photo-1.jpg, photo-2.jpg ... photo-6.jpg
   - You can add more cards by copying a photo-card block in index.html.
   - If your images are PNG, either convert them to JPG or update the file extensions in index.html.

2) Add the birthday song:
   - Copy the MP3 into the assets folder.
   - Rename it song.mp3
   - The music button plays it after the visitor taps it (browsers block autoplay).

3) Personalize:
   - Edit the letter in index.html.
   - Edit quiz questions and answers in script.js.
   - Change secretPassword = "vandu" in script.js to a private word.
   - Edit the secret message in index.html.

4) Preview:
   - Open index.html in Chrome or Edge.
   - Keep the assets folder beside index.html.

5) Publish with GitHub Pages:
   - Create a GitHub repository.
   - Upload index.html, style.css, script.js, README.txt and the complete assets folder.
   - Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
   - Wait for GitHub Pages to publish, then share the website URL.

IMPORTANT:
- This is a static website. The password interaction is a fun surprise, not secure authentication; the password and hidden text can be found in the page source.
- The page currently uses six photo slots. Replace all six sample filenames with your real photos before publishing.
- Add assets/song.mp3 for music.
