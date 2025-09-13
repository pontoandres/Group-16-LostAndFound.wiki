# Value Proposition

The **Lost and Found Tracker** delivers clear value for all stakeholders by modernizing the recovery process and building a more connected campus community:

- **For Students & Staff:** Provides a faster, more reliable way to recover personal belongings, reducing stress and uncertainty. Push notifications and verification steps increase trust that items are returned to their rightful owners.  
- **For the University:** Streamlines the management of lost-and-found cases, reducing manual workload for administrative staff. The analytics dashboard generates valuable insights into recovery rates, item categories, and hotspots on campus, supporting better service planning.  
- **For Local Businesses:** Offers a non-intrusive, contextual advertising channel to reach the student community directly within the app. Partnerships can also support reward systems for students who actively return lost items, strengthening business–student relationships.  
- **For the Community:** Encourages responsibility, collaboration, and resource reuse. Items not claimed after a set period can be donated, recycled, or reallocated, reducing waste and promoting sustainable practices across campus.  
- **For Campus Security & Support Services:** Provides a unified, digital system that makes it easier to log found items during rounds, verify claims, and coordinate with other departments, improving efficiency and accountability across the university ecosystem.  


# Important aspects of UI/UX design

## Colour Palette and Rationale

![WhatsApp Image 2025-09-12 at 2 18 20 PM](https://github.com/user-attachments/assets/6e78ebd6-dfc4-443d-9acb-258788ff4b87)

- Our selected color palette is built on a **blue–orange complementary harmony**, expanded with accent tones of purple. This combination provides both strong emotional contrast and visual balance, ensuring the app feels **trustworthy, energetic, and approachable** while also leaving room for modern, creative accents.  
---

### Blues (`#8CFFF7`, `#6BE3D7`, `#25A28B`)
- **Trust & Security**: Blue shades convey reliability and safety, reassuring users that their belongings are handled with care.  
- **Calmness & Clarity**: Lighter aqua tones reduce stress and give the app a clean, refreshing feel, which is essential when users might be anxious about lost items.  
- **Digital Familiarity**: Blue is a color strongly associated with tech and communication platforms, making the interface instantly credible and familiar.  

---

### Oranges (`#FF953E`, `#F75803`)
- **Energy & Urgency**: Orange is dynamic and draws attention, ideal for highlighting calls-to-action such as **“Verify Ownership”** or **“New Match Found.”**  
- **Warmth & Friendliness**: It adds a sense of community and approachability, balancing the formality of the blues.  
- **Engagement Driver**: Psychologically linked with enthusiasm and responsiveness, orange encourages fast user interactions at key moments.  

---

### Purples (`#3C3472`, `#6D64A9`)
- **Creativity & Innovation**: Purple is often associated with imagination, problem-solving, and forward thinking — aligning with the innovative use of AI in the app.  
- **Balance & Depth**: Darker purple (`#3C3472`) provides contrast and depth for secondary elements such as navigation bars or section dividers.  
- **Approachability & Inclusivity**: The softer lavender (`#6D64A9`) complements the intensity of the orange and the calm of the blues, introducing a friendly, modern tone.  
- **Psychological Role**: Purple bridges the gap between the cool stability of blue and the warm energy of orange, reinforcing harmony in the design.  

---

### Why This Combination Works
- **Complementary Core**: The blue–orange pairing balances *trust and calmness* with *energy and urgency*.  
- **Purple as a Mediator**: Purples soften the contrast, adding **depth, creativity, and inclusivity** to the palette while preventing overstimulation.  
- **Guided User Flow**:  
  - **Blues** dominate in backgrounds, navigation, and neutral sections.  
  - **Oranges** are reserved for CTAs, notifications, and urgent actions.  
  - **Purples** enhance highlights, headers, and secondary accents, ensuring readability and visual hierarchy.  
- **Emotional Fit for Purpose**: Users feel **secure** through blue, **motivated to act** through orange, and **engaged in a modern, human-centered design** through purple.  
---
**Conclusion**: The palette’s psychological effect is balanced and purposeful. It conveys **trust, safety, and clarity** through blue; **energy, urgency, and friendliness** through orange; and **creativity, depth, and inclusivity** through purple. This makes it highly appropriate for a university lost-and-found tracker that must be **reliable, approachable, and engaging.**

## Fonts
For the design of the Lost & Found app we wanted a typographic system that felt modern, easy to read, and at the same time distinctive enough to give the app its own identity. Poppins was chosen for the titles because it is a bold, geometric sans-serif that immediately draws attention and conveys a clean and contemporary look, making it ideal for main headings and welcome screens. For instructions and supporting text we used Lato, since it is a very neutral and highly readable font, especially effective at smaller sizes, which helps guide the user through the interface without competing with the more prominent elements. In the form fields we applied Nunito, a rounded sans-serif that feels more approachable and friendly, helping reduce the sense of formality and making the app more user-centered, especially in areas where the user inputs personal data. Finally, for the main action buttons such as “Create account” and “Save,” we introduced Inria Serif, a font with subtle elegance and contrast compared to the sans-serifs, which makes the calls to action stand out clearly while also giving them a touch of uniqueness. By combining these four fonts, the interface achieves a good balance of clarity, accessibility, and visual hierarchy, while also projecting a personality that is both modern and trustworthy for a university community.

## Icons and Images
For our app, we look for icons and images that can convey lots of information to our users while avoiding visual clutter. The visual item used is the illustration of a student holding a box (Login Screen):
- This illustration is relatable and creates empathy. It visually conveys the problem of being unsure what to do with found objects. 
- The sad/confused expression reinforces the emotional connection, which makes the user feel “this app understands my situation”.
- Using books, clothes, and personal items inside the box makes the context clear without words, ensuring immediate recognition of the app’s purpose.
- This kind of visual storytelling reduces cognitive load: users don’t have to read long explanations to understand the app’s function.

The second visual item is found in the Object Report Screen, here we can find a placeholder for an image upload:
- Uses a widely recognized symbol (a landscape photo with an upward arrow). This icon is a universal design convention for uploading, so users intuitively know what to do.

The third visual item can be seen in the Main Object Screen, however, it will be present in more screens since this is the menu icon.
- The burger menu icon is universally recognised as a menu, so users don’t need extra learning effort.
- The burger menu icon was preferred over the "cog wheel" because it has a greater feel of modernity, and has a better fit to the design of the whole app.

The fourth visual item is the magnifying glass in the search bar located in the Main Object Screen.
- The magnifying glass icon has come to represent the search for something.
- This icon with the company of placeholder text, helps users immediately know the functionality of this component. 


## UI prototype

-Login Screen

-On this screen, users can access their account by entering their email address and password. Options are also provided to recover their password if they forget it, or to register if they don't have an account yet.

-Registration Screen

-Here, users can create a new account by completing a simple form that requests basic information such as email address, password, name, and university ID. A highlighted button allows them to complete the registration.

-Main Object Screen

-Users can browse objects registered as lost or found. A search engine is provided to filter results and a grid with icons of common objects is provided, making it easy to identify them quickly.

-Object Report Screen

-In this section, users can register an object they have found. This includes the option to upload an image, add a detailed description, and save the report. Users can also exit without saving.

-Object Detail Screen

-This view displays complete information about a specific object, including an image, a description of the find, and contact information for the person who registered it, to easily coordinate its return.

-[UI prototype.pdf](https://github.com/user-attachments/files/22304571/UI.prototype.pdf)

-UI link in figma

-https://www.figma.com/design/EoWGwV8w0luKzY7W3SBykr/Sin-t%C3%ADtulo?node-id=0-1&t=qEcVi9SoP4JP20Gm-1 
## Navigational Patterns
- **Hierarchical Navigation**  
  Users move step by step from the home screen into specific features, always with a clear way back.  
  Example: Home → Search Items → Item Details → Back to Home.  

- **Flat Navigation**  
  The most important sections can be accessed directly without going through long chains of screens.  
  Example: Home → Report Item / Search Items / My Profile.  

- **Hub-and-Spoke Navigation**  
  The home screen works as a hub: users select a task, complete it, and then return automatically to the hub.  
  Example: Home → Report Lost Item → Submit → Home.  

- **Sequential Navigation**  
  Some processes guide the user step by step to ensure all information is completed.  
  Example: Create Account → Fill Data → Confirm → Done.  
