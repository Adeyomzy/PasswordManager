# Password Manager

A simple and secure password manager built with Python and Tkinter that helps you generate strong passwords and store your login credentials safely.

## Features

- **Password Generator**: Automatically generates strong, random passwords with a mix of letters, numbers, and symbols
- **Secure Storage**: Save website credentials (website, email/username, password) to a local text file
- **User-Friendly Interface**: Clean GUI built with Tkinter
- **Input Validation**: Ensures all fields are filled before saving
- **Confirmation Dialog**: Asks for confirmation before saving credentials

## Requirements

- Python 3.x
- tkinter (usually comes pre-installed with Python)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/PasswordManager.git
cd PasswordManager
```

2. Make sure you have a `logo.png` file in the same directory as `main.py`

## Usage

Run the application:
```bash
python main.py
```

1. Enter the website name
2. Enter your email/username
3. Either enter a password manually or click "Generate Password" to create a strong password
4. Click "Add" to save your credentials
5. Confirm the details in the popup dialog

All passwords are stored in `data.txt` in the format: `website | email | password`

## Screenshot

The application features a simple interface with:
- Logo display at the top
- Input fields for Website, Email/Username, and Password
- Generate Password button for automatic password creation
- Add button to save credentials

## Future Enhancements

- Search functionality to find saved passwords
- Encryption for stored passwords
- Password strength indicator
- Edit/Delete saved entries
- Copy to clipboard functionality

## License

This project is open source and available for personal use.

## Note

This is a basic password manager intended for learning purposes. For production use, consider implementing encryption and more robust security measures.
