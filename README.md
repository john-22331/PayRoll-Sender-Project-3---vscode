# Payroll Email Automation

This project automates the process of sending payroll-related emails from workers to managers. It includes multiple message templates, SMTP authentication, error handling, and visual feedback.

## Features

- **Multiple Email Templates**: The project includes HTML templates for welcoming new workers and reminding them about payroll details.
- **SMTP Authentication**: Securely connects to an SMTP server to send emails.
- **Error Handling**: Robust error handling to manage SMTP authentication issues and email sending failures.
- **Visual Feedback**: Provides clear feedback to users during the email sending process.

## Project Structure

```
payroll-email-automation
├── src
│   ├── main.py                # Main entry point of the application
│   ├── email_templates         # Directory containing email templates
│   │   ├── welcome_template.html
│   │   └── reminder_template.html
│   └── utils                  # Utility functions and classes
│       ├── smtp_client.py
│       └── error_handler.py
├── tests                      # Directory for unit tests
│   └── test_main.py
├── requirements.txt           # Project dependencies
├── .env.sample                # Sample environment configuration
└── README.md                  # Project documentation
```

## Setup Instructions

1. Clone the repository:
   ```
   git clone <repository-url>
   cd payroll-email-automation
   ```

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Configure your SMTP settings by copying `.env.sample` to `.env` and filling in the required details:
   ```
   SMTP_SERVER=<your_smtp_server>
   SMTP_PORT=<your_smtp_port>
   SMTP_USER=<your_smtp_user>
   SMTP_PASSWORD=<your_smtp_password>
   ```

## Usage Guidelines

To run the application, execute the following command:
```
python src/main.py
```

Follow the prompts to send payroll-related emails.

## Troubleshooting Tips

- Ensure that your SMTP server details are correct in the `.env` file.
- Check your internet connection if you encounter connection issues.
- Review the logs for any error messages related to email sending.

## License

This project is licensed under the MIT License.