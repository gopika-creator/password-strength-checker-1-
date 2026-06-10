# Password Strength Checker

A simple Python-based cybersecurity project that evaluates password strength and provides improvement suggestions.

## Features

- Checks password length
- Detects uppercase letters
- Detects lowercase letters
- Detects numbers
- Detects special characters
- Rates password strength
- Provides recommendations

## Technologies Used

- Python 3
- Regular Expressions (Regex)

## Project Structure

```text
password-strength-checker/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/gopika-creator/password-strength-checker.git
```

Navigate into the project:

```bash
cd password-strength-checker
```

Run:

```bash
python main.py
```

## Sample Output

### Weak Password

```text
Enter a password: hello

Password Strength: Weak

Suggestions:
- Increase password length to at least 8 characters.
- Add at least one uppercase letter.
- Add at least one number.
- Add at least one special character.
```

### Strong Password

```text
Enter a password: Secure@123

Password Strength: Strong

Excellent password!
```

## Future Enhancements

- Password entropy calculation
- Password breach checking API
- GUI version using Tkinter
- Web application using Flask

## Author

Gopika Lakshmi
Cybersecurity Student
