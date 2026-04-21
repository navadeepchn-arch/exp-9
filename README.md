# Experiment 9

## Title  
React Application Deployment using Netlify with State-Based Login System

---

## Description  
This project implements a simple React-based login application to demonstrate frontend state management and deployment of a React application using Netlify. The application uses React hooks to manage user input, authentication state, and conditional rendering between login and dashboard views.

The experiment focuses on building a functional React UI, handling form inputs using controlled components, and deploying a production-ready React build to a hosting platform.

---

## Learning Outcomes  
- Understand React functional components and hooks (useState)  
- Implement controlled form inputs for login system  
- Perform basic client-side validation  
- Use conditional rendering for UI switching  
- Understand React build process for deployment  
- Deploy React applications using Netlify  

---

## Tech Stack  
- React 18+  
- JavaScript (ES6+)  
- HTML5  
- CSS3  
- Node.js (React environment)

---

## Features  
- Simple login UI  
- Controlled form inputs (username & password)  
- Client-side authentication logic  
- Conditional rendering (Login / Dashboard view)  
- Logout functionality  
- Responsive and modern UI design  

---

## Default Login Credentials  
Since this is a demo application, use the following credentials:

- Username: `admin`  
- Password: `1234`

---

## Demo URL  
Add your deployed Netlify link here after deployment.

https://25bcc80001-experiment9.netlify.app/

---

## How to Run Locally  

### Step 1: Install dependencies  
npm install  

### Step 2: Start development server  
npm start  

### Step 3: Open in browser  
http://localhost:3000  

---

## How to Build for Deployment  

npm run build  

This creates a `build/` folder which is used for deployment on Netlify.

---

## Deployment (Netlify)  
1. Run `npm run build`  
2. Upload the `build/` folder to Netlify  
OR  
3. Connect GitHub repository and set:  
   - Build command: `npm run build`  
   - Publish directory: `build`

---

## GitHub Repository  
Add your GitHub repository link here.

https://github.com/navadeepchn-arch/exp-9

---

## Note  
This experiment demonstrates frontend-only authentication using React state management and does not include backend or database integration.