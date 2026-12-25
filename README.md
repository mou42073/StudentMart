# StudentMart — Campus Marketplace

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-06b6d4?style=for-the-badge)](https://mou42073.github.io/StudentMart/)

A student-only campus marketplace for **Pundra University of Science and Technology**. Students can buy and sell used textbooks, scientific calculators, lab coats, drawing tools, and tech accessories. Every listing is reviewed by a moderator before it goes live, and buyers and sellers can chat directly to arrange safe campus meetups.

Everything runs in the browser with no backend. Data is stored in `localStorage`, so it persists between visits on the same device.

**Live demo:** https://mou42073.github.io/StudentMart/

> Click **Explore Demo Dashboard** on the home screen to jump in with pre-loaded listings, messages, and a moderation queue.

---

## Features

- **Used book marketplace:** Find affordable semester textbooks, lab manuals, and reference guides from seniors across departments.
- **Calculators and accessories:** Trade scientific calculators, Arduino kits, drafting boards, lab aprons, and laptop accessories.
- **Post a listing:** Add a title, category, price (৳ BDT), condition, department/semester tag, meetup point, description, and a product photo.
- **Image upload with presets:** Upload a PNG, JPG, or WEBP photo (processed locally in the browser) or choose a quick preset graphic: Book, Calculator, Lab Gear, or Accessory.
- **Listing approval queue:** New listings go to a moderator console and only appear on the marketplace after approval.
- **Buyer–seller messaging:** Message a seller directly to agree on prices and safe meetup points.
- **My Listings:** Track approval status, mark items as sold, or remove listings.
- **Saved favorites:** Bookmark items while browsing.
- **Filter and sort:** Filter by category (Used Books, Calculators & Tech, Lab & Drafting Gear, Accessories) and condition (Like New, Good, Fair). Sort by newest, price low to high, or price high to low.
- **Role switching:** Switch between **Student** and **Admin Moderator** views from the header.
- **Moderator stats:** Active listings, pending approvals, total sold, and active message threads.
- **Authentication screens:** Log in, Register (with department selection), and Forgot password (simulated).

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | CSS |
| Logic | Vanilla JavaScript |
| Storage | Browser `localStorage` |
| Hosting | GitHub Pages |

No build tools, frameworks, or package installs are required.

---

## Getting Started

### Run locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/mou42073/StudentMart.git
   cd StudentMart
   ```

2. **Open the app**

   Open `index.html` in your browser by double-clicking it.

   Or serve it with a local server:
   ```bash
   # Python
   python -m http.server 8000

   # Node
   npx serve
   ```
   Then visit `http://localhost:8000`.

### Deploy your own copy with GitHub Pages

1. Fork or push the project to your own GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a minute or two, your site will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

---

## How to Use

### Student
1. Click **Explore Demo Dashboard**, or register and log in with your university email.
2. Browse the **Marketplace**, then filter or sort to find what you need.
3. Click **Save Favorite** to bookmark an item, or **Message Seller** to start a chat.
4. Open **Sell an Item** to post a listing. It will be sent for approval.
5. Use **My Listings & Favorites** to track status, mark items as sold, or remove them.

### Admin Moderator
1. Switch to **Admin Moderator** in the header.
2. Open **Listing Approval** to review pending submissions.
3. Approve listings so they appear on the marketplace.

---

## Data Storage

All data is stored in your browser using `localStorage`, including listings, messages, favorites, and the moderation queue. To reset the app to its default demo data, clear this site's Local Storage in your browser's DevTools (**Application → Local Storage**) and reload the page.

---

## Project Structure

```
StudentMart/
├── index.html    # Complete app: markup, styles, and JavaScript
└── README.md
```

---

## Notes and Limitations

- This is a front-end demo. **Login is simulated** and no real passwords or emails are verified.
- Data lives only in the current browser and is not shared between users or devices, so messages and listings made by one user will not appear for another.
- Image uploads are converted and stored locally in the browser, so very large images may hit storage limits.
- To make it production-ready, add a backend with a database, real authentication, and server-side image storage.

---

## Roadmap Ideas

- Real authentication using university email verification
- Backend database and shared listings across users
- Real-time chat notifications
- Reviews and seller ratings
- Report listing button for moderators
- Search bar with keyword matching

---

## Author

Repository: [mou42073/StudentMart](https://github.com/mou42073/StudentMart)

---

## License

This project is open source and available under the [MIT License](LICENSE).
