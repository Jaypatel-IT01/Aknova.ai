# AKNOVA (`aknova.ai`) — Egocentric POV Robotics Data & Enterprise Technology Website

**Created by:** Jay Patel  
**Office Email:** jay.patel@zyder.in
**Domain:** [aknova.ai](https://aknova.ai)  
**LinkedIn:** https://www.linkedin.com/company/aknova-in/

The official web application for **AKNOVA (`aknova.ai`)**, presenting AKNOVA as a specialized first-person / egocentric (POV) video data business serving robotics and embodied AI engineering teams across the **United States and Canada**, alongside full-stack enterprise technology services.

---

## Table of Contents

- [About the Project & Creator](#about-the-project--creator)
- [Website Sections & Features](#website-sections--features)
  - [1. Home (Hero with Video Background)](#1-home-hero-with-video-background)
  - [2. About](#2-about)
  - [3. Robotics Data (Primary — Video-Driven)](#3-robotics-data-primary--video-driven)
  - [4. Technology Services (Secondary)](#4-technology-services-secondary)
  - [5. Contact Form & Email Delivery](#5-contact-form--email-delivery)
- [SEO & AI Assistant Discovery](#seo--ai-assistant-discovery)
- [Skills, Tools & Tech Stack Used](#skills-tools--tech-stack-used)
- [GitHub Media & Video Size Guidelines](#github-media--video-size-guidelines)
- [Project Folder Structure & VS Code Setup](#project-folder-structure--vs-code-setup)
- [Deployment](#deployment)

---

## About the Project & Creator

This website was created by **Jay Patel** (`jay.patel@zyder.in`) for **AKNOVA (`aknova.ai`)**.

AKNOVA focuses on collecting licensed first-person (POV) video and supplying structured, multimodal training data to robotics and embodied AI companies in the **US and Canada**. In addition to primary robotics data services, the site presents AKNOVA's secondary technology offerings covering custom software, AI and LLM APIs, cloud infrastructure, IT and networks, software licensing, and business messaging.

---

## Website Sections & Features

### 1. Home (Hero with Video Background)
- Full-screen hero section featuring a dedicated background video slot (`assets/hero-pov.mp4`) and AI poster fallback (`assets/hero-poster.jpg`).
- Custom **AKNOVA** geometric vector brand logo (optical framing brackets, geometric `A`, and POV lens node) plus an embedded SVG browser tab favicon.
- Clear calls-to-action leading to **Robotics Data**, **Technology Services**, **LinkedIn**, and the **Contact** form.

### 2. About
- Introduces AKNOVA's focus on real-world first-person data for robotics engineering teams across the **United States and Canada**.
- Highlights the balance between **Robotics & Embodied AI Data** and **Enterprise Digital Infrastructure**, supported by an AI-generated laboratory visual (`assets/about-lab.jpg`).

### 3. Robotics Data (Primary — Video-Driven)
Built around video slots (`assets/*.mp4`) with poster images (`assets/robotics-poster.jpg`) for each primary service:
- **Egocentric Video Collection** (`assets/egocentric-collection.mp4`): First-person (POV) video capture of real-world human actions and object manipulation across practical environments with contributor permission governance.
- **Data Annotation & Labelling** (`assets/data-annotation.mp4`): Structured object and action tagging—including items such as **`bottle`**, **`water`**, **`book`**, and **`pen`**—alongside grasp states, contact boundaries, and temporal segments.
- **Video Description & VLM** (`assets/vlm-description.mp4`): Detailed natural-language descriptions of actions, task steps, and state transitions engineered for **Video Learning Models (VLMs)** and multimodal robotics models.
- **Video Data Management** (`assets/video-management.mp4`): Bulk video-data management including ingestion, deduplication, privacy/PII handling, quality assurance, dataset versioning, and delivery workflows.

### 4. Technology Services (Secondary)
Includes an infrastructure visual (`assets/tech-services.jpg`) and six service categories:
- **Software**: Custom Software Development, Websites & Enhancement, Interactive Tools & Calculators, Mobile Apps.
- **AI & Chatbots**: AI Website Chatbots, LLM Tokens & API Credits, AI Call Quality (QMS), AI Agents & Automation.
- **Cloud & Infra**: Cloud Hosting & Management, Server Maintenance, DevOps & Observability.
- **IT & Networks**: Enterprise Networking, Network Security, Enterprise Wi-Fi, Endpoints & HelpDesk.
- **Licenses**: Software Licensing and seat/compliance management.
- **Messaging**: WhatsApp Business API, SMS & RCS, Marketing Automation.

### 5. Contact Form & Email Delivery
Includes a lead-capture form with the following fields:
- **Full Name**
- **Email**
- **Company Name**
- **Business Email**
- **Interested In What Services** (grouped across Robotics Data and Technology Services)
- **Message** & **Submit** button

Submissions are sent via **Web3Forms** (`https://api.web3forms.com/submit`) using access key with email routing configured for **`jay.patel@zyder.in`**.

---

## SEO & AI Assistant Discovery

- **Search Engine & Social Readiness**: Semantic HTML5 structure, `aknova.ai` metadata, and Open Graph tags for clean sharing on LinkedIn and social platforms.
- **AI Search & Assistant Clarity (ChatGPT, Gemini, Claude)**: Includes **JSON-LD (`application/ld+json`)** schema markup defining the `Organization` (`AKNOVA`, `aknova.ai`, US & Canada coverage, LinkedIn link) and service offerings in clear, buyer-relevant language.

---

## Skills, Tools & Tech Stack Used

| Area | Skills, Tools & Technologies | How It Was Used |
| :--- | :--- | :--- |
| **Frontend & UI** | HTML5, Tailwind CSS, Custom CSS | Responsive layout, dark spatial theme, glassmorphism cards, grid backgrounds |
| **Client Logic** | JavaScript (ES6+), Fetch API | Navigation menu toggle, async Web3Forms submission, success/error banners |
| **Email Integration** | Web3Forms API | Delivers contact form inquiries to `jay.patel@zyder.in` |
| **Brand & Visual Assets** | SVG Vector Design, AI Image Generation, HTML5 `<video>` | AKNOVA logo & favicon, About/Tech imagery, video slots & posters |
| **Search & AI Discoverability** | Meta Tags, Open Graph, JSON-LD Schema | Helps search engines and AI assistants understand AKNOVA's services |
| **Development & Source Control** | Visual Studio Code, Git & GitHub | Local editing, folder organization, repository hosting |

---

## GitHub Media & Video Size Guidelines

GitHub enforces strict file size limits on repositories:
- **Web browser upload:** Up to **25 MiB** per file.
- **Standard `git push`:** Warning above **50 MiB**; hard block above **100 MiB** per file (`GH001`).
- **Git LFS & Repo Hygiene:** Keep large `.mp4` videos out of standard Git commits (using `.gitignore` or external object storage / CDN links) so pushes stay fast and reliable.

---

## Project Folder Structure & VS Code Setup

```text
aknova-website/
├── index.html                    # Main webpage, styles, JSON-LD schema & form script
├── README.md                     # Project documentation
├── .gitignore                    # Ignores local/oversized files as needed
└── assets/
    ├── about-lab.jpg             # About section visual
    ├── tech-services.jpg         # Technology Services visual
    ├── hero-poster.jpg           # Home hero background video poster
    ├── robotics-poster.jpg       # Robotics Data video slot poster
    ├── hero-pov.mp4              # [Your video] Home hero background video
    ├── egocentric-collection.mp4 # [Your video] Egocentric POV collection video
    ├── data-annotation.mp4       # [Your video] Object & action annotation video
    ├── vlm-description.mp4       # [Your video] VLM video description video
    └── video-management.mp4      # [Your video] Bulk video-data management video
