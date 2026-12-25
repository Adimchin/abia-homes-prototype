ABIA HOMES — CLICKABLE PROTOTYPE
================================

HOW TO OPEN
1. Unzip this folder.
2. Open "index.html" in any web browser (double-click it).
No internet, server, or setup needed — pages, images, fonts and styling
are all inside this folder.

CLICK-THROUGH FLOW
- index.html ............ Landing page (logged out)
  - "Log in" ............ sign-in.html -> Sign in -> logged-in.html
  - "Create free account" sign-up.html (choose role)
      -> Client / Agent / Landlord sign-up page
      -> verify-phone.html
      -> sign-up-success.html
      -> "Log in" -> sign-in.html -> logged-in.html
- logged-in.html ........ Landing page (logged in); "Log out" returns to index.html
- design-system.html .... Design reference (not part of the user flow)

NOTES
- UI/UX prototype only: forms do not save real accounts or data.
- All pictures live in the images/ folder with their original Stitch
  names (image_1.png ... image_16.png).
- Hover/focus and scroll-reveal animations use Tailwind utility classes;
  a small IntersectionObserver script only toggles those classes on scroll.
- Terms of Use / Privacy Policy links are placeholders (#).
