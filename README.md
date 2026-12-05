# 🚰 Cleanify

**A website for all your drainage problems.**

Cleanify is a front-end web platform that connects the public with professional drainage-cleaning services. Residents can log in, pick the kind of service they need, report their location and complaint, and (in future versions) get matched with a drainage worker.

> ⚠️ **Status:** Front-end prototype. The pages, navigation and UI flow are complete, but there is no backend yet, so logins and form submissions are demo-only and nothing is stored.

---

## ✨ Features

- **Customer login page** – clean, responsive sign-in screen with email/password fields, "Remember me", forgot-password and create-account options (demo behaviour).
- **Services page** – a single hub listing all available services.
- **Drainage Pipe Cleaning** – submit your location and a description of the problem.
- **Sewer Blockage Removal** – upload a photo of the blockage (with live image preview), plus location and complaint.
- **Regular Maintenance** – schedule recurring upkeep by choosing a location, date and time.
- **Garbage Disposal Locator** – enter your location to find nearby disposal points.
- **Easy navigation** – every service page has a "Back to Service page" link.

## 🗺️ Pages

| Page | File | Purpose |
|------|------|---------|
| Login | `index.html` | Customer sign-in (entry point) |
| Services | `complaintpage.html` | List of all services |
| Drainage Pipe Cleaning | `draingepipe.html` | Location + complaint form |
| Sewer Blockage Removal | `sewer.html` | Photo upload + location + complaint |
| Regular Maintenance | `regular.html` | Location + date/time scheduling |
| Garbage Disposal | `garbage.html` | Location search for nearby disposal points |

**User flow:** `Login → Services → Choose a service → Fill in details → Back to Services`

## 🛠️ Tech Stack

- **HTML5** and **CSS3**
- **JavaScript** (vanilla) – image preview, date/time handling, login demo
- **[Tailwind CSS](https://tailwindcss.com/)** (via CDN) – styling on the login page and form components
- **[Font Awesome 7](https://fontawesome.com/)** (via CDN) – icons
- **[Google Fonts – Inter](https://fonts.google.com/specimen/Inter)** – typography

## 📁 Project Structure

```
Cleanify/
├── index.html              # Login page (entry point)
├── complaintpage.html      # Services hub
├── draingepipe.html        # Drainage pipe cleaning
├── sewer.html              # Sewer blockage removal
├── regular.html            # Regular maintenance
├── garbage.html            # Garbage disposal locator
├── photo.png               # Background image
├── 63acf30b5e4ce76cfd7a4d5f8876f278.jpg   # Logo / header image
└── README.md
```

## 🚀 Getting Started

No build step or dependencies to install.

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Cleanify.git
   cd Cleanify
   ```
2. **Open the app**
   - Double-click `index.html`, **or**
   - Serve it locally (optional):
     ```bash
     npx serve .
     # or
     python -m http.server 8000
     ```
     then visit `http://localhost:8000`.

> An internet connection is needed to load Tailwind, Font Awesome and Google Fonts from their CDNs.

## 🔮 Roadmap

- [ ] Backend and database for real accounts and complaint storage
- [ ] Working authentication and sign-up
- [ ] Worker-side portal to receive and accept requests
- [ ] Location autocomplete / map integration for the garbage-disposal locator
- [ ] Request status tracking and notifications
- [ ] Consistent responsive styling across all service pages
- [ ] Accessibility improvements (labels, input types, keyboard navigation)

## 🤝 Contributing

Contributions, issues and feature requests are welcome! Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m "Add amazing feature"`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 👩‍💻 Author - @elizabeth-sabu1008

**Your Name** – 

## 📄 License

This project is open source. Add a license of your choice (for example [MIT](https://choosealicense.com/licenses/mit/)) and update this section.
