<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![License: MIT][license-shield]][license-url]
[![Banao Express][hackathon-shield]][hackathon-url]
[![No backend][nobackend-shield]][nobackend-url]
[![Vanilla JS][js-shield]][js-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/YOUR_USERNAME/dukan-link">
    <img src="images/logo.png" alt="dukan.link logo" width="96" height="96">
  </a>

  <h3 align="center">dukan.link</h3>

  <p align="center">
    Your shop, in one link. Add products, share one link, get orders on WhatsApp.
    <br />
    <a href="#usage"><strong>Explore the walkthrough »</strong></a>
    <br />
    <br />
    <a href="YOUR_LIVE_LINK">View Demo</a>
    &middot;
    <a href="https://github.com/YOUR_USERNAME/dukan-link/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/YOUR_USERNAME/dukan-link/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#how-the-shop-link-works">How the shop link works</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#deploy">Deploy</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#known-limitations">Known Limitations</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![dukan.link screenshots][product-screenshot]](YOUR_LIVE_LINK)

Thousands of small sellers in Pakistan run their shops on Instagram and WhatsApp. Orders arrive as DMs, prices are repeated all day, photos are re-sent, and nothing is organised. Shopify and similar tools need a laptop, setup time, a payment gateway and fees, so sellers who live on their phones never make the switch.

**dukan.link** is one phone, one WhatsApp number and one link:

* The seller signs up, adds a shop name and their WhatsApp number
* They add products with a photo, price and description
* They get a real shop link to share in groups, status and their bio
* Buyers open the link, add items to a cart and tap **Send order on WhatsApp**
* The seller gets a clean, pre-filled order message and confirms payment and delivery in the chat they already use

No payment gateway, no commission, no app install for buyers.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![HTML5][html-shield]][html-url]
* [![CSS3][css-shield]][css-url]
* [![JavaScript][js-badge]][js-url]

Single file, no build step, no dependencies. Fonts: Bricolage Grotesque and Nunito Sans. Developed with AI assistance (Claude) during the hackathon window.

### How the shop link works

There is no backend. The shop is packed into the link itself:

1. Shop name, WhatsApp number, message template and products are serialised to JSON
2. The JSON is compressed with the browser's built-in `CompressionStream` (deflate) and base64url encoded
3. Small 96px product thumbnails can be included (first 8 products) so the shared page shows photos
4. The result is placed in the URL hash: `https://your-site/#s=<payload>`
5. Opening the link decodes the payload in the buyer's browser and renders the shop

Data decoded from a link is treated as untrusted: strings are length-limited, prices are clamped, only `data:image/jpeg;base64` thumbnails are accepted, and all text is HTML-escaped before rendering.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

The whole app is one file, `index.html`.

### Prerequisites

* A modern browser (Chrome, Edge, Safari or Firefox, recent versions)
* Optional, for a local server: Node.js
  ```sh
  npm install npm@latest -g
  ```

### Installation

1. Clone the repo
   ```sh
   git clone https://github.com/YOUR_USERNAME/dukan-link.git
   ```
2. Open `index.html` in your browser, or serve the folder
   ```sh
   npx serve .
   ```

### Deploy

Drag the folder into [Netlify Drop](https://app.netlify.com/drop), or import the repo in Vercel (framework preset: Other, no build command, output directory `.`). Share links use the deployed address automatically.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

Try it in two minutes:

1. Open the app and tap **Create my store**
2. Create an account (any email, and a password with 8+ characters including a letter and a number)
3. Enter a shop name and **your own WhatsApp number** (`03XX XXXXXXX` or with country code)
4. Tap **Add 4 sample products**, or add your own with a photo
5. Open **WhatsApp message** and edit the template. Placeholders: `{shop}`, `{items}`, `{total}`, `{name}`, `{address}`, `{note}`. The preview updates as you type
6. Tap **Send a test message to my WhatsApp** to see the message arrive on your phone
7. In **Your shop link**, tap **Open as buyer** (or copy the link and open it on another phone)
8. As the buyer: add products, open the order bar, fill in a name and address, tap **Send order on WhatsApp**

**Seller features:** sign up and log in with live validation, WhatsApp number validation, editable message template with live WhatsApp-style preview, add / edit / delete products, sold-out toggle, real shareable link with copy and share buttons, animated launch sequence and a 15 second tutorial video on the home page.

**Buyer features:** clean mobile shop page, product search, product detail sheet, cart with quantity steppers, checkout sheet with a live message preview, one tap to open WhatsApp with the order written.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- KNOWN LIMITATIONS -->
## Known Limitations

This is a hackathon build, so it is clear about what it does not do yet:

* **Accounts are stored on the device only.** Passwords are hashed in the browser with PBKDF2 and never stored in plain text, but this is not a replacement for a real authentication backend
* **The shop lives inside the link.** If a seller changes products, they share the new link. Older links keep showing the older shop
* **No order tracking.** Orders arrive as WhatsApp messages
* **Photos in links are small thumbnails** to keep links short. Full-size photos are only visible to the seller
* **No payments.** Payment and delivery are confirmed in the WhatsApp chat
* **Legal pages** (terms of service and privacy policy) still need to be written before a public launch
* The sample product images are illustrations, not photos

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Sign up and log in
- [x] Real shareable shop link
- [x] Buyer cart and WhatsApp checkout
- [x] Editable WhatsApp message template
- [x] Product edit and sold-out toggle
- [ ] Backend for real accounts, live shops and short links
- [ ] Order inbox and basic analytics for sellers
- [ ] Email verification and password reset
- [ ] Product categories, discounts and delivery areas
- [ ] Easypaisa and JazzCash payment links
- [ ] Urdu language support

See the [open issues](https://github.com/YOUR_USERNAME/dukan-link/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are what make the open source community such a great place to learn, inspire and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Sha, [nexweb.pk](https://nexweb.pk)

Project Link: [https://github.com/YOUR_USERNAME/dukan-link](https://github.com/YOUR_USERNAME/dukan-link)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Banao Express](https://banao.io) for the 72 hour hackathon
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) by Othneil Drew, the structure of this README
* [wyzowl/sfx-kit](https://github.com/wyzowl/sfx-kit) (CC0), the sound effects in the intro video
* [Lucide](https://lucide.dev) for the icon style
* [Google Fonts](https://fonts.google.com): Bricolage Grotesque and Nunito Sans (SIL Open Font License)
* [Shields.io](https://shields.io) for the badges

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[license-shield]: https://img.shields.io/badge/License-MIT-0f7f72.svg?style=for-the-badge
[license-url]: https://github.com/YOUR_USERNAME/dukan-link/blob/main/LICENSE
[hackathon-shield]: https://img.shields.io/badge/Banao%20Express-72h%20hackathon-ff6a3d.svg?style=for-the-badge
[hackathon-url]: https://github.com/YOUR_USERNAME/dukan-link
[nobackend-shield]: https://img.shields.io/badge/Backend-none-25d366.svg?style=for-the-badge
[nobackend-url]: #how-the-shop-link-works
[js-shield]: https://img.shields.io/badge/Vanilla-JavaScript-f7df1e.svg?style=for-the-badge&logo=javascript&logoColor=black
[js-badge]: https://img.shields.io/badge/JavaScript-f7df1e?style=for-the-badge&logo=javascript&logoColor=black
[js-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[html-shield]: https://img.shields.io/badge/HTML5-e34f26?style=for-the-badge&logo=html5&logoColor=white
[html-url]: https://developer.mozilla.org/en-US/docs/Web/HTML
[css-shield]: https://img.shields.io/badge/CSS3-1572b6?style=for-the-badge&logo=css3&logoColor=white
[css-url]: https://developer.mozilla.org/en-US/docs/Web/CSS
[product-screenshot]: images/screenshot.png
