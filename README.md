# Project FastAuth (2FA Helper)

![MIT License](https://img.shields.io/badge/License-MIT-green.svg)

A secure browser extension that automates the Okta Verify 2FA code entry step for the University of Melbourne student portal, saving time and reducing friction during login.

---

### Live Demo

![Project FastAuth Demo](public/demo.gif)

*(Note: The `demo.gif` must be in a folder that gets pushed to git, like `public`, for this link to work)*

### The Problem

The University of Melbourne's Single Sign-On (SSO) process requires users to manually enter their username, password, and then a time-sensitive 6-digit 2FA code from their authenticator app. This final step is repetitive and can be a point of frustration, especially when logging in multiple times a day.

### The Solution

This browser extension streamlines the login process by securely automating the final 2FA step. It uses a state-aware observer to detect when the 2FA page is active. Once triggered, it:
1.  Retrieves the user's encrypted 2FA secret key from the browser's secure local storage.
2.  Decrypts the key in memory.
3.  Generates the current Time-based One-Time Password (TOTP).
4.  Injects the code into the input field, dispatches a synthetic `input` event to ensure the web framework recognizes the change, and clicks "Verify".

### Security Considerations

Security was the highest priority in the development of this extension.

*   **No Hardcoded Secrets:** The extension's source code contains absolutely no personal secrets.
*   **Secure Local Storage:** The user's 2FA secret is stored exclusively using the `chrome.storage.local` API, which is sandboxed and does not sync to the cloud.
*   **Encryption at Rest:** Before being saved to storage, the 2FA secret is encrypted using the browser's native `window.crypto.subtle` API with AES-GCM. This provides an additional layer of protection against direct file system access.
*   **No Network Activity:** This extension is 100% local. It makes no external network requests and never transmits your secrets anywhere.

### Installation & Usage (for Development)

1.  Clone this repository: `git clone [your_repo_url]`
2.  Install dependencies: `npm install`
3.  Build the extension: `npm run build`
4.  Open Chrome and navigate to `chrome://extensions`.
5.  Enable "Developer mode".
6.  Click "Load unpacked" and select the `dist` folder from this project.
7.  Click the extension icon in your toolbar to open the popup, enter your Base32 2FA secret key, and click "Save".

---

### License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
