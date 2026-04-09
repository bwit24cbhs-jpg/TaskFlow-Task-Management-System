# TaskFlow – Task Management System

TaskFlow is a professional full-stack academic prototype designed to demonstrate a robust RESTful API and a lightweight client-side application for task management.

---

## 📁 Project Structure
- **[API/](file:///e:/Biwash%20bhai%20assigment/cet252/API/)**: Node.js/Express backend with SQLite database.
- **[CLIENT/](file:///e:/Biwash%20bhai%20assigment/cet252/CLIENT/)**: Vanilla HTML, CSS, and JavaScript frontend.
- **[APIDOC/](file:///e:/Biwash%20bhai%20assigment/cet252/APIDOC/)**: Auto-generated documentation site.
- **[DESIGN_DOC.md](file:///e:/Biwash%20bhai%20assigment/cet252/DESIGN_DOC.md)**: UI/UX wireframes and high-fidelity specifications.

---

## 🛠️ Quick Start Instructions

### **1. Setup the Backend (API)**
1.  Navigate to the `API/` folder:
    ```bash
    cd cet252/API
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Initialize the SQLite database with 20 realistic records:
    ```bash
    npm run db:init
    ```
4.  Start the API server:
    ```bash
    npm start
    ```
    The full application is now available at **`http://localhost:3000`**.

### **2. Accessing the UI**
- **Unified Dashboard**: Simply visit `http://localhost:3000` in your browser.

---

## 🧪 Testing & Documentation
- **Run Functional Tests (TestCafe)**:
  ```bash
  cd cet252/API
  npm test
  ```
- **View API Documentation**:
  Start the API server and visit `http://localhost:3000/apidoc`.

---

## 🌿 Git Workflow
This project follows a professional Git workflow with feature branches and conventional commits. Detailed instructions can be found in the [API/README.md](file:///e:/Biwash%20bhai%20assigment/cet252/API/README.md).
