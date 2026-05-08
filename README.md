# Smart Email Assistant 📧🤖

**Smart Email Assistant** is an AI-powered productivity tool designed to streamline email communication. By leveraging Google's **Gemini AI** and a robust **Spring Boot** backend, this project provides users with context-aware email drafting and tone-specific replies directly within their browser.

---

## 🚀 Features

- **AI-Powered Drafting:** Automatically generate complete email replies based on a brief prompt or original message context.
- **Tone Customization:** Choose from various professional tones (Casual, Formal, Professional, or Friendly).
- **Chrome Extension Integration:** A seamless UI injected directly into the Gmail compose window for instant access.
- **Context Awareness:** The AI analyzes the thread to ensure responses are relevant and coherent.
- **Efficient Backend:** Built with Spring Boot 3 and Spring AI for high-performance processing.

---

## 🛠️ Tech Stack

### Backend
- **Java 17+**
- **Spring Boot 3.x**
- **Spring AI:** For seamless LLM integration.
- **Google Gemini API:** The core "brain" for natural language generation.
- **Maven:** Dependency management.

### Frontend (Chrome Extension)
- **JavaScript (ES6+):** Logic for DOM manipulation and API communication.
- **HTML/CSS:** Clean and minimalist extension UI.
- **Manifest V3:** Adhering to the latest Chrome security standards.

---

## ⚙️ Installation & Setup

### 1. Backend Setup
1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/ShrishDiwate/Smart_Email_Assistant.git](https://github.com/ShrishDiwate/Smart_Email_Assistant.git)
    cd Smart_Email_Assistant/backend
