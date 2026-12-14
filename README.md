# Aster Pass login

The page supports Arabic and English, RTL/LTR, light/dark themes, Firebase sign-in, account creation, Google sign-in, password reset, and session persistence.

- index.html: page structure
- styles.css: layout and theme
- app.js: bilingual text, form behavior, Firebase project configuration

To change the page brand, edit productName in APP_CONFIG near the top of app.js. The reset email's sender display name is a Firebase Authentication template setting. This project currently reports that template updates are unavailable, so the Sender name could not be saved. Contact Firebase Support to enable template changes. The From field must remain a valid email address; a display name cannot replace it. Firebase's built-in template normally lets you configure sender name and From address separately: https://firebase.google.com/docs/auth/customize-auth-emails

Serve the page over localhost or HTTPS for Firebase Auth. Opening it as a file:// URL only displays the page.

