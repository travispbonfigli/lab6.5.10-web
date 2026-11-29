# lab6.5.10-web

Cisco DevNet Associate **lab 6.5.10** with a web front end: a Python Flask app that compares plaintext, hashed, and salted-hashed password storage.

## Where the code is

The maintained version of this project lives in **[python-password-web-app](https://github.com/travispbonfigli/python-password-web-app)**. That repo has the security fixes (parameterized SQL queries, a salted PBKDF2 "V3" method), setup instructions, and tests.

The `master` branch of this repo holds the original March 2023 snapshot of the lab code, kept for reference. It is not maintained, contains known SQL injection issues, and shouldn't be used as a starting point.

## License

[GPL-3.0](LICENSE)
