## Project Title: Design and Development of an Interactive Promotional Website for Showcasing the Diving Experience at Gerbo Dive Resort in Nato, Anini-y


**Designer:** Kristylane V. Padasas / BSIT-3B



**Short Overview of the Project:** This promotional website is designed to establish a strong digital presence for Gerbo Dive Resort, located in Anini-y. The platform targets scuba diving enthusiasts, marine explorers, and tourists seeking an immersive underwater getaway. To engage these users, the website will prominently showcase high-quality visuals of the local marine life, detail the available diving packages and accommodations, and provide a seamless, visually engaging interface for exploring the resort and booking reservations.



## Frameworks used: 

**Tailwind CSS:** Used for layouts/grids, color & gradients, responsiveness and hover effects.

**Flowbite Menu:** Used for the dropdown menu, image carousels and mobile hamburger menu.

**Google fonts API:** Imported the Inter font famil to give the resort a clean, highly legible, and modern enterprise look, and then configured Tailwind to apply it to the <body>.

## The use of AI Tool:

### 1. Typography & Font Consistency

**Use of AI:** Google Gemini <br>
**How it is used:** To troubleshoot and fix a font rendering issue to ensure the Experience page matched the premium typography. <br>
**Prompt:** i want the font to be same as the about: class="text-4xl sm:text-5xl font-extrabold tracking-tight text-gray-900 mb-8">Discover Nato's Marine Sanctuaries"<br>
**How it was applied:** The AI identified a conflict between the Tailwind V4 CDN and the font configuration script. It provided the correct V3 script and added anti-aliasing classes to the HTML body to make the Inter font render crisply.

### 2. Image Carousel Troubleshooting (Experience Page)


**Use of AI:**  Google Gemini <br>
**How it is used:** To debug an issue where images inside a Flowbite carousel were shrinking and misaligning. <br>
**Prompt:** Why the carousel became like this? (attached a screenshot) <br>
**How it was applied:** The AI analyzed the screenshot, identified the CSS positioning error, and provided updated image classes (absolute inset-0 w-full h-full object-cover) to force the images to perfectly fill the carousel container.

### 3. UI Contrast & Accessibility Correction

**Use of AI:**  Google Gemini <br>
**How it is used:** To fix a readability issue where white text was blending into a bright image background. <br>
**Prompt:** The text is not visible enough. Can you suggest what to do to make it visible (attached a screenshot) <br>
**How it was applied:** The AI applied a solid bg-black/50 dark overlay to the hero image and added a custom, heavy CSS drop-shadow (drop-shadow-[0_4px_8px_rgba...) directly to the text, ensuring it remained 100% readable regardless of the image behind it.

### 4. Font Configuration Troubleshooting

**Use of AI:**  Google Gemini <br>
**How it is used:** To debug an issue where my imported Google Font was not applying to the page elements.<br>
**Prompt:** Why is my font not changing to Inter even if I added it in the head? <br>
**How it was applied:** The AI identified a version conflict with the Tailwind CDN script in my <head> tag. I applied the correct V3 configuration script it provided to properly load and render my typography.


### 5. Flexbox Alignment on Package Cards

**Use of AI:**  Google Gemini <br>
**How it is used:** To troubleshoot alignment issues between my text and images to make my horizontal cards responsive.<br>
**Prompt:** How can I make this layout look cleaner and stack on mobile (Screenshot attached)<br>
**How it was applied:** The AI recommended using specific flex-direction classes (flex-col and md:flex-row). I applied these to ensure my package cards stacked correctly on phones but remained horizontal on desktop screens.


### 5. Grid Height Consistency (Accommodations)

**Use of AI:**  Google Gemini <br>
**How it is used:** To solve an issue where uploading different-sized images was breaking the height of my CSS grid.<br>
**Prompt:** How do I fix the broken layout in my accommodation grid (Screenshot attached).<br>
**How it was applied:** The AI use the h-64 and object-cover classes recommended by the AI to my img tags. This standardized the image heights and ensured the three-column grid remained perfectly aligned.


### 6. Grid Height Consistency (Accommodations)

**Use of AI:**  Google Gemini <br>
**How it is used:** To figure out why my hero image wasn't sitting flush against the top of the browser window behind my transparent navbar.<br>
**Prompt:** How do I make the top image stretch all the way up on my dining page(Screenshot attached).<br>
**How it was applied:** The AI pointed out a margin conflict (pt-[88px]) in my tag that was pushing the content down. I removed it, which successfully created a full-width hero banner.


### 7. Image Resolution Enchacer 

**Use of AI:**  Google Gemini <br>
**How it is used:** To enhance the picture that I am using for better website appearance.<br>
**Prompt:** I want you to make this photo clear and hd(photo sent).<br>
**How it was applied:** The AI gave a better quality picture without altering anything.


### 8. Image Zoom within Fixed Containers

**Use of AI:**  Google Gemini <br>
**How it is used:** To create a hover effect where the image zooms without changing the size of the card.<br>
**Prompt:** How do I zoom an image on hover without it going outside its div?.<br>
**How it was applied:** I placed the img inside a div with overflow-hidden and added group-hover:scale-110 transition-transform.


### 9. Carousel Transition Timing

**Use of AI:**  Google Gemini <br>
**How it is used:** To adjust the speed of the automatic image transitions.<br>
**Prompt:** How do I change the speed of a Flowbite carousel?<br>
**How it was applied:** I verified the use of the duration-700 and ease-in-out classes on the data-carousel-item divs.



