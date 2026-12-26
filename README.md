User Profile Card Generator

Project Overview

The User Profile Card Generator is a simple and responsive web application developed using Python Flask, HTML, CSS, and JavaScript.

It allows users to enter their name, a short bio, and a profile image URL. The details are sent to the Flask backend using the Fetch API. After server-side validation, the application returns a JSON response and dynamically displays a stylish profile card without reloading the page.

Features

- User form with Name, Bio, and Image URL fields.
- Flask backend with POST API.
- Server-side input validation.
- Maximum bio length of 300 characters.
- HTTPS image URL validation.
- JSON response from the backend.
- Dynamic profile card generation.
- Safe text rendering using JavaScript "textContent".
- Clear error messages for invalid inputs.
- Responsive user interface.

Technologies Used

- Python
- Flask
- HTML5
- CSS3
- JavaScript
- Fetch API
- JSON

Project Structure

User-Profile-Card-Generator/
│
├── app.py
├── requirements.txt
├── README.md
├── api_contract.md
├── check_profile.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── app.js
│   └── style.css
│
└── screenshots/
    ├── valid-submission.png
    └── invalid-submission.png

Installation and Setup

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/User-Profile-Card-Generator.git

Step 2: Open the Project Folder

cd User-Profile-Card-Generator

Step 3: Install Dependencies

pip install -r requirements.txt

Step 4: Run the Application

python app.py

Step 5: Open in Browser

http://127.0.0.1:5000

API Details

Endpoint: "/profile"

Method: POST

Content-Type: application/json

Sample Request

{
  "name": "Alex Morgan",
  "bio": "Python developer and technology enthusiast.",
  "image_url": "https://example.com/profile.jpg"
}

Response

- HTTP 201 – Profile created successfully.
- HTTP 400 – Invalid input with an error message.

Input Validation

The application validates all user inputs on the Flask server.

- Name is required.
- Bio is required and limited to 300 characters.
- Image URL must be a valid HTTPS URL.
- Invalid inputs return HTTP 400 errors.

Testing

Run the following command while the Flask server is running:

python check_profile.py

The testing script checks:

- Valid profile submission.
- Missing name validation.
- Maximum bio length validation.
- Invalid image URL validation.
- Safe handling of HTML-like text.

Screenshots

Valid Profile Submission

Add your actual screenshot here.

"Valid Profile" (screenshots/valid-submission.png)

Invalid Profile Submission

Add your actual screenshot here.

"Invalid Profile" (screenshots/invalid-submission.png)

Expected Result

The application successfully accepts valid user details, validates them through the Flask backend, and displays a formatted profile card dynamically.

Invalid details are rejected with clear error messages.

Author

Santhosh C.

Biomedical Engineering Student

License

This project is created for educational and internship purposes.
