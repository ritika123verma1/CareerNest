# 🚀 CareerNest - Online Job Portal & Community Platform

**CareerNest** is a full-stack job platform designed to bridge the gap between job seekers and hiring companies, featuring an integrated real-time **Discussion Chamber** and **Automated Quality Assurance**.

---

### ✨ Key Features

* **Job Search & Advanced Filtering:** Search top jobs globally with dynamic filtering based on job roles, categories, and experience levels.
* **Company Job Posting:** Employers can submit and post new job listings via an interactive creation form.
* **Bookmark & Save Jobs:** Job seekers can easily save/bookmark preferred opportunities for quick access.
* **Discussion Chamber (Powered by Sanity CMS):**
  * Interactive rich text editor (bold, italics, list formatting, etc.).
  * Automated image previewing using Regex URL parsing & direct media uploads.
  * Nested comment/reply threads for peer discussions.
* **Fully Responsive UI:** Optimized across Desktop, Tablet, and Mobile screens.
* **Automated UI Testing:** End-to-End browser test suite to ensure robust application workflows.

---

### 📷 Screenshots

#### Home Page
![Home Page](https://user-images.githubusercontent.com/114575434/215274848-ce9787c7-8bdc-43c5-9f58-f7862b4cecd7.png)

#### Jobs Page
![Jobs Page](https://user-images.githubusercontent.com/114575434/215274857-f2aefecd-f349-4c8c-b703-0c4ad410159a.png)

#### Job Category Filter
![Job Category Filter](https://user-images.githubusercontent.com/114575434/215274869-908a1630-83c9-44c6-bf37-dfb76262a895.png)

#### Discussion Chamber
![Discussion Chamber](https://user-images.githubusercontent.com/114575434/215274887-06fa1c2e-79b1-47f0-b0ee-bdb34d6f1281.png)

---

### 🛠️ Tools & Technologies Used

* **Frontend:** React.js, JavaScript (ES6+), HTML5, CSS3
* **Backend & CMS:** Sanity.io (Headless CMS)
* **Test Automation:** Java, Selenium WebDriver, TestNG, Maven
* **Tools & Deployment:** VS Code, Git, GitHub, Vercel

---

### 🧪 Automated Testing Suite (QA)

This project incorporates an **End-to-End UI Automation Framework** built using **Selenium WebDriver** and **TestNG** in Java to validate core user journeys.

**Test Coverage:**
* Navigation & Page Title Assertions
* Component Rendering & Availability Verification
* Cross-browser execution using ChromeDriver

**Run Tests Locally:**
```bash
cd automate_tests
mvn test
