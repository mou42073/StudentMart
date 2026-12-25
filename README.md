<div align="center">

# 🛒 StudentMart

### The student-only campus marketplace for Pundra University

*Buy and sell used books, calculators, and campus essentials, safely.*

<br>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Open_App-06b6d4?style=for-the-badge)](https://mou42073.github.io/StudentMart/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted_on-GitHub_Pages-222?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## 📑 Table of Contents

- [About](#-about)
- [Why StudentMart?](#-why-studentmart)
- [Key Features](#-key-features)
- [Quick Start](#-quick-start)
- [User Roles](#-user-roles)
- [How Listings Work](#-how-listings-work)
- [Data and Privacy](#-data-and-privacy)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)

---

## 📖 About

**StudentMart** is a front-end campus marketplace built for **Pundra University of Science and Technology**. Students can list and discover textbooks, scientific calculators, lab coats, drawing tools, and tech accessories, all inside one trusted, university-only space.

> 👉 **Try it now:** [mou42073.github.io/StudentMart](https://mou42073.github.io/StudentMart/)
> Tap **Explore Demo Dashboard** to skip sign-up and see it with sample data.

---

## 💡 Why StudentMart?

| Problem | StudentMart's answer |
|---------|----------------------|
| Textbooks are expensive every semester | Buy used books from seniors in your own department |
| Random social media groups feel unsafe | Every listing is **approved by a moderator** before going live |
| Hard to agree on price and place | Built-in **buyer–seller chat** with campus meetup points |
| Listings get lost in group chats | Searchable, filterable, sortable marketplace |

---

## ✨ Key Features

### 🛍️ For Buyers
- Browse approved listings across four categories: **Used Books**, **Calculators & Tech**, **Lab & Drafting Gear**, and **Accessories**
- Filter by condition: *Like New*, *Good*, or *Fair*
- Sort by **newest**, **price: low to high**, or **price: high to low**
- ❤️ Save favorites to revisit later
- 💬 Message sellers directly to negotiate and plan a meetup

### 🏷️ For Sellers
- Post items with title, price (৳ BDT), condition, department/semester tag, meetup point, and description
- 📸 Upload a photo (PNG, JPG, WEBP) or pick a quick preset graphic
- Track approval status in **My Listings**
- Mark items as **sold** or remove them anytime

### 🛡️ For Moderators
- Review pending listings in the **Listing Approval** queue
- Approve submissions so they appear on the marketplace
- Dashboard stats: **Active Listings**, **Pending Approvals**, **Total Sold**, and **Active Threads**

---

## 🚀 Quick Start

<details open>
<summary><b>▶️ Option 1: Use the live site</b></summary>

<br>

Just open **https://mou42073.github.io/StudentMart/** in any modern browser.

</details>

<details>
<summary><b>💻 Option 2: Run locally</b></summary>

<br>

```bash
# 1. Clone the repository
git clone https://github.com/mou42073/StudentMart.git

# 2. Move into the folder
cd StudentMart

# 3. Open index.html in your browser, or start a local server
python -m http.server 8000
```

Then visit `http://localhost:8000`.

</details>

<details>
<summary><b>🌐 Option 3: Deploy your own copy</b></summary>

<br>

1. Fork this repository
2. Go to **Settings → Pages**
3. Set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`
4. Click **Save**, and your site goes live in a minute or two

</details>

---

## 👥 User Roles

| Role | What they can do |
|------|------------------|
| 🎓 **Student** | Browse, favorite, message sellers, post listings, manage own listings |
| 🛡️ **Admin Moderator** | Everything a student can do, plus approve pending listings |

Switch roles any time from the header.

---

## 🔄 How Listings Work

```
 Student posts item
        │
        ▼
 ⏳ Pending approval  ──►  🛡️ Moderator reviews
                                   │
                                   ▼
                        ✅ Approved: visible on marketplace
                                   │
                                   ▼
                  💬 Buyers message seller  ──►  🤝 Campus meetup
                                   │
                                   ▼
                          ✔️ Seller marks as sold
```

---

## 🔒 Data and Privacy

- All data (listings, messages, favorites, and the approval queue) is stored in your browser's **`localStorage`**.
- Nothing is sent to a server.
- Uploaded images are processed locally.
- To reset the demo, clear this site's Local Storage in DevTools (**Application → Local Storage**) and reload.

---

## ⚠️ Limitations

This is a **front-end demo**, so please keep in mind:

- 🔑 Login and password reset are **simulated**
- 🖥️ Data is **per browser**, so it is not shared between users or devices
- 🖼️ Very large images may hit browser storage limits

---

## 🗺️ Roadmap

- [ ] Real authentication with university email verification
- [ ] Backend database for shared, multi-user listings
- [ ] Real-time chat notifications
- [ ] Seller ratings and reviews
- [ ] Keyword search bar
- [ ] Report listing option

---

## 🤝 Contributing

Ideas and improvements are welcome!

1. Fork the project
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

---

<div align="center">

**Built for the students of Pundra University of Science and Technology** 🎓

⭐ If you like this project, give it a star!

</div>
