# Markeasy

Markeasy is a web platform marketplace to connect companies with digital marketing freelance professionals. This repository contains the frontend version of the project, developed with modern technologies for a responsive and interactive user experience.

## 📋 Features

- **Main Pages**: Home, How It Works, Why Choose, Contact
- **Scroll Animations**: Elements appear smoothly when scrolling the page, with staggered delays
- **Responsive Design**: Adaptive layout for desktop, tablet, and mobile using Tailwind CSS
- **Contact Form**: Interface for sending messages (frontend validation)
- **Floating WhatsApp Button**: Direct link for contact via WhatsApp
- **Smooth Navigation**: Automatic scrolling between sections

## 🛠️ Technologies Used

- **HTML5**: Semantic structure of the pages
- **CSS3**:
  - Tailwind CSS for layout utilities and responsiveness
  - Custom CSS in modular files (base.css, animations.css, components.css)
- **JavaScript**: IntersectionObserver for scroll animations
- **Google Fonts**: Poppins typography

## 📁 Project Structure

```
markeasy-project/
├── frontend/
│   ├── pages/
│   │   ├── index.html      # Home page
│   │   ├── how.html        # How it works
│   │   ├── why.html        # Why choose
│   │   └── contact.html    # Contact
│   ├── css/
│   │   ├── base.css        # Reset, typography, scroll
│   │   ├── animations.css  # Entry animations and hover
│   │   └── components.css  # Button, card, etc. styles
│   └── assets/
│       ├── app.js          # Animation script
│       └── images/         # Site images
└── README.md
```

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/markeasy-project.git
   cd markeasy-project
   ```

2. Open the HTML files in the browser:
   - Navigate to `frontend/pages/`
   - Open `index.html` in a web browser
   - For development, use an extension like Live Server in VS Code

## 🔄 Next Steps

The project is under development and the next implementations include:

- **Backend**: REST API
- **Form Validation**: Both frontend and backend
- **Database**: Storage of messages and users
- **User System**: Registration, login
