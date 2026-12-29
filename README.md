# SeungJun Tak — Academic Website

Personal academic website of SeungJun Tak (M.S.–Ph.D. student, Intelligent Robotics, Sungkyunkwan University).

- Live site: https://takseungjun.github.io/Taksume.github.io/
- CV PDF: [`assets/files/SeungJun-Tak-CV.pdf`](assets/files/SeungJun-Tak-CV.pdf)

## Updating the CV PDF

When changing the CSS or JavaScript, update the corresponding `?v=` value in
`index.html` so returning visitors load the matching files instead of cached ones.

The header downloads `assets/files/SeungJun-Tak-CV.pdf` directly. After updating
the CV content in `index.html`, regenerate this file so the website and PDF agree:

1. Open the local website in Chrome and use **Print → Save as PDF**.
2. Use A4 paper, 100% scale, and the default margins; turn off headers and footers.
   The print stylesheet arranges the full CV and hides navigation and video controls.
3. Save the result as `assets/files/SeungJun-Tak-CV.pdf`, check its content and page
   breaks, and include the updated PDF with the website changes.
