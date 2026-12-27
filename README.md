# My Cloud App

## Overview
My Cloud App is a simple web application that allows users to enter their name and receive a personalized greeting. The application demonstrates basic HTML, CSS, and JavaScript functionality and can be deployed on a cloud hosting platform.

## Features
- Simple and user-friendly interface.
- Accepts user input through an HTML form.
- Displays a personalized greeting.
- Prevents page reload during form submission.
- Uses `textContent` to safely display user input and prevent HTML injection.
- Responsive layout for different screen sizes.

## Technologies Used
- **HTML5** – Defines the structure of the application.
- **CSS3** – Provides styling and layout.
- **JavaScript** – Handles form submission and dynamically displays greetings.

## Project Structure

```text
My-Cloud-App/
│
└── index.html
```

## How to Run the Application

1. Download or clone the project repository.
2. Open the project folder.
3. Open `index.html` in any modern web browser.
4. Enter your name in the input field.
5. Click the **Submit** button.
6. A personalized greeting will appear on the screen.

## How It Works

1. The user enters their name in the input field.
2. JavaScript listens for the form's `submit` event.
3. `event.preventDefault()` prevents the browser from reloading the page.
4. The entered name is retrieved using the `value` property.
5. `trim()` removes unnecessary whitespace.
6. `textContent` displays the greeting safely.

**Example Output:**

```text
Welcome to My Cloud App

Enter your name: [Midhush] [Submit]

Hello, Midhush!
```

## Cloud Deployment

This application is a static web application and can be deployed using platforms such as:

- GitHub Pages
- Netlify
- Vercel

After deployment, the application can be accessed through a public URL.

## Future Enhancements
- Add user authentication.
- Store user information.
- Improve the user interface.
- Integrate a cloud database.
- Add more interactive features.

## Author
Developed as a basic cloud application project.

## License
This project is intended for educational purposes.
