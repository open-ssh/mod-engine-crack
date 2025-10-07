==============================================================================
           MOD ENGINE 2 - PROFESSIONAL WEBSITE DOCUMENTATION
==============================================================================

OVERVIEW
--------
This is a professional, modern, responsive multi-page website for Mod Engine 2,
designed with clean aesthetics and optimal user experience. The website includes
Home, About, Contact, and Download pages with smooth animations and mobile-friendly
navigation.

FILE STRUCTURE
--------------
/
├── index.html          - Home page with hero section, features, and guides
├── about.html          - About page with mission, vision, and timeline
├── contact.html        - Contact page with Google Form integration
├── download.html       - Download page with installation guide
├── style.css           - Complete stylesheet with responsive design
├── script.js           - JavaScript for navigation and interactions
└── README.txt          - This documentation file

==============================================================================
GETTING STARTED
==============================================================================

RUNNING THE WEBSITE LOCALLY
----------------------------
1. Extract all files to a folder on your computer
2. Open index.html in any modern web browser:
   - Google Chrome (recommended)
   - Mozilla Firefox
   - Microsoft Edge
   - Safari
3. Navigate through the site using the menu

No server setup required - the website runs entirely in the browser!

==============================================================================
CUSTOMIZATION GUIDE
==============================================================================

CHANGING COLORS
---------------
Colors are defined in style.css using CSS variables. Find and modify these:

:root {
    --primary-color: #C46C11;      /* Main brand color (orange) */
    --secondary-color: #FFFFFF;     /* White */
    --text-color: #000000;          /* Black text */
    --light-bg: #f8f9fa;            /* Light background */
    --dark-bg: #1a1a1a;             /* Dark background (footer) */
}

To change colors:
1. Open style.css in any text editor
2. Find the :root section at the top
3. Replace hex color codes with your preferred colors
4. Save and refresh the browser

REPLACING GOOGLE FORM LINK
---------------------------
Current form link in contact.html:
https://docs.google.com/forms/d/e/1FAIpQLSfjKqkA45KHm_ka1j-Q-QKeVkT5Aoa21n5ssYN-kCxRCgkbPA/viewform?usp=header

To replace:
1. Open contact.html in a text editor
2. Search for "docs.google.com/forms"
3. Replace with your new Google Form URL
4. Save the file

Location in contact.html:
- Line with class="btn btn-primary btn-large form-button"
- Inside <a href="YOUR_FORM_LINK_HERE">

CHANGING GITHUB REPOSITORY LINK
--------------------------------
Current GitHub link: https://github.com/open-ssh/ModEngine2

To update:
1. Open each HTML file (index.html, about.html, contact.html, download.html)
2. Search for "github.com/open-ssh/ModEngine2"
3. Replace with your GitHub repository URL
4. Update in both navigation and footer sections
5. Save all files

UPDATING DOWNLOAD LINK
-----------------------
Current download link: https://modengine2.com/download/

To change:
1. Open download.html
2. Find the download button (search for "Download Mod Engine 2")
3. Update the href attribute with your new download URL
4. Save the file

You can also update the same link in:
- index.html (hero section and CTA section)
- Navigation bar in all pages

MODIFYING KEYWORDS AND SEO LINKS
---------------------------------
Keywords and internal links are in index.html:

Current keywords:
1. "mod engine 2 elden ring" → https://modengine2.com/
2. "mod engine 2 cracked elden ring" → https://modengine2.com/how-to-launch-elden-ring-with-mod-engine-2/
3. "seamless coop mod engine 2" → https://modengine2.com/how-to-use-seamless-co-op-with-mod-engine-2/

To modify:
1. Open index.html
2. Search for the keyword text
3. Update both the anchor text and href URL
4. Ensure links are natural within the content
5. Save the file

EDITING WEBSITE TEXT CONTENT
-----------------------------
All text content can be edited directly in the HTML files:

- index.html: Hero text, features, guides, descriptions
- about.html: Mission, vision, values, timeline
- contact.html: Contact messages, FAQ items
- download.html: Installation steps, troubleshooting

Simply open the file in a text editor and modify the text between HTML tags.

CHANGING FONTS
--------------
Current font: Poppins (loaded from Google Fonts)

To change:
1. Visit https://fonts.google.com/
2. Select your preferred font
3. Copy the <link> code
4. In each HTML file, replace the existing Google Fonts <link> tag
5. In style.css, update font-family in the body selector:
   
   body {
       font-family: 'YourFontName', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
   }

UPDATING SOCIAL MEDIA LINKS
----------------------------
Currently, only GitHub is linked in the footer.

To add more social links:
1. Open style.css and find .social-links section
2. In footer of each HTML file, add new social icon SVGs
3. Update href attributes with your social media URLs

Example structure:
<div class="social-links">
    <a href="YOUR_GITHUB" target="_blank">
        <!-- SVG icon here -->
    </a>
    <a href="YOUR_TWITTER" target="_blank">
        <!-- SVG icon here -->
    </a>
</div>

==============================================================================
RESPONSIVE DESIGN
==============================================================================

The website is fully responsive and adapts to:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (< 768px)

Mobile navigation automatically converts to a hamburger menu.

==============================================================================
BROWSER COMPATIBILITY
==============================================================================

Tested and compatible with:
✓ Chrome 90+
✓ Firefox 88+
✓ Safari 14+
✓ Edge 90+
✓ Opera 76+

==============================================================================
ADVANCED CUSTOMIZATION
==============================================================================

ADDING NEW PAGES
----------------
1. Duplicate any existing HTML file
2. Update the content inside <main> tags
3. Update <title> and <meta> tags
4. Add navigation link in all pages' nav menu
5. Style as needed in style.css

MODIFYING ANIMATIONS
--------------------
Animations are defined in:
- CSS: @keyframes fadeInUp
- JavaScript: IntersectionObserver in script.js

To disable animations:
- Remove animation properties from CSS
- Comment out IntersectionObserver code in script.js

CHANGING LAYOUT
---------------
Layout uses CSS Grid and Flexbox:
- Grid: .feature-grid, .guide-grid, .download-main
- Flexbox: Navigation, buttons, hero sections

Modify grid-template-columns in style.css to change layouts.

==============================================================================
OPTIMIZATION TIPS
==============================================================================

IMPROVING PERFORMANCE
---------------------
1. Compress images before adding them
2. Minify CSS and JavaScript for production
3. Use a CDN for font loading
4. Enable browser caching
5. Consider using WebP image format

SEO OPTIMIZATION
----------------
1. Update meta descriptions in each HTML file
2. Add relevant keywords naturally in content
3. Use descriptive alt attributes for images
4. Implement structured data (schema.org)
5. Create an XML sitemap

ACCESSIBILITY
-------------
1. Ensure color contrast meets WCAG standards
2. Add alt text to all images
3. Use semantic HTML (header, main, footer, nav)
4. Test with screen readers
5. Ensure keyboard navigation works

==============================================================================
TROUBLESHOOTING
==============================================================================

COMMON ISSUES
-------------

1. Styles not applying:
   - Clear browser cache (Ctrl+F5 or Cmd+Shift+R)
   - Check that style.css is in the same folder as HTML files
   - Verify CSS file path in <link> tag

2. Navigation menu not working on mobile:
   - Ensure script.js is properly linked
   - Check browser console for JavaScript errors
   - Verify nav-toggle and navMenu IDs match

3. Links not working:
   - Check for typos in href attributes
   - Ensure URLs include http:// or https://
   - Verify target="_blank" for external links

4. Layout breaking on mobile:
   - Test responsive design using browser dev tools
   - Check media queries in style.css
   - Verify viewport meta tag is present

5. Fonts not loading:
   - Check internet connection (Google Fonts requires online access)
   - Verify Google Fonts link in HTML
   - Consider downloading fonts locally for offline use

==============================================================================
DEPLOYMENT
==============================================================================

HOSTING OPTIONS
---------------
1. GitHub Pages (Free):
   - Create GitHub repository
   - Upload files
   - Enable Pages in repository settings

2. Netlify (Free):
   - Drag and drop folder to Netlify
   - Automatic deployment

3. Vercel (Free):
   - Import from GitHub
   - Auto-deploy on updates

4. Traditional Web Hosting:
   - Upload via FTP
   - Point domain to hosting

BEFORE DEPLOYMENT
-----------------
1. Test all pages and links
2. Validate HTML (validator.w3.org)
3. Check CSS (jigsaw.w3.org/css-validator)
4. Test on multiple devices and browsers
5. Optimize images and compress files
6. Update all placeholder content
7. Ensure all external links work
8. Test contact form submission

==============================================================================
SUPPORT AND RESOURCES
==============================================================================

HTML/CSS RESOURCES
------------------
- MDN Web Docs: https://developer.mozilla.org/
- W3Schools: https://www.w3schools.com/
- CSS-Tricks: https://css-tricks.com/

DESIGN INSPIRATION
------------------
- Dribbble: https://dribbble.com/
- Behance: https://www.behance.net/
- Awwwards: https://www.awwwards.com/

TOOLS
-----
- Color Picker: https://htmlcolorcodes.com/
- Font Pairing: https://fontpair.co/
- SVG Icons: https://heroicons.com/
- Image Compression: https://tinypng.com/

==============================================================================
LICENSE AND CREDITS
==============================================================================

DESIGN
------
Designed and developed for Mod Engine 2 community
Inspired by modern web design principles

FONTS
-----
Poppins - Google Fonts (Open Font License)

ICONS
-----
GitHub icon and form icons - SVG format

FRAMEWORK
---------
Custom HTML, CSS, and JavaScript (No frameworks required)

==============================================================================
VERSION HISTORY
==============================================================================

Version 1.0 (2024)
- Initial release
- Responsive design for all devices
- Home, About, Contact, and Download pages
- Google Form integration
- Modern UI with smooth animations
- SEO-optimized structure
- Mobile-friendly navigation

==============================================================================

For questions or additional support, please visit:
- Official Site: https://modengine2.com/
- GitHub: https://github.com/open-ssh/ModEngine2

Last Updated: 2024
Created with ❤️ for the Elden Ring Modding Community

==============================================================================
