## ⚙️ Environment Configuration : 
To ensure the security of the Voltix system, all sensitive credentials and API keys are managed through environment variables. Never hardcode secrets directly into the source code or the Wiki.

## 🚀 Local Setup Instructions
* Locate the Template: Find the .env.example file in the backend root directory.
* Create your Environment File: Create a new file named .env in the same directory.
* Configure Variables: Copy the content from the example file into your .env and replace the placeholders with your specific credentials.

## 🔑 Required Variables
### 1. Django Core Settings
   * SECRET_KEY: A unique, random string used for cryptographic signing. You can generate one or use a placeholder for local development.
   * DEBUG: Set to True for development to see error logs; must be False in production.
   * CORS_ALLOWED_ORIGINS: Essential for frontend-backend communication. Set this to http://localhost:3000.

### 2. Cloudinary (Image Hosting)
These credentials allow the backend to upload product images and store their URLs.
* CLOUDINARY_CLOUD_NAME
* CLOUDINARY_API_KEY
* CLOUDINARY_API_SECRET

## Email Service (Gmail SMTP)
Required for automated flows like account verification and order confirmation emails.
* EMAIL_HOST_USER: Your Gmail address.
* EMAIL_HOST_PASSWORD: A unique Google App Password.
Note: Do not use your standard Gmail password. You must generate an "App Password" from your Google Account security settings.

## ⚠️ Important Security Notes
.gitignore: Always verify that your .env file is listed in .gitignore. This prevents your private keys from being pushed to the public repository.
Source of Truth: The backend remains the source of truth; therefore, the frontend should only receive configuration (like the API Base URL) through its own environment setup.