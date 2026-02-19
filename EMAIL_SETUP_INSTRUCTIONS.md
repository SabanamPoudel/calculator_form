# Email Setup Instructions for Calculator Form

The form is now configured to send all user-submitted data to **sabanampoudel5@gmail.com** when they click the Submit button. However, you need to complete the following setup steps:

## Step 1: Create an EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account (allows 200 emails per month)
3. Verify your email address

## Step 2: Add Email Service

1. Log in to your EmailJS dashboard
2. Go to **Email Services** section
3. Click **Add New Service**
4. Choose **Gmail** (recommended) or any other email service
5. Connect your Gmail account (sabanampoudel5@gmail.com)
6. Note down your **Service ID** (e.g., `service_abc123`)

## Step 3: Create Email Template

1. Go to **Email Templates** section
2. Click **Create New Template**
3. Give it a name like "Calculator Form Submission"
4. Use this template content:

```
Subject: New Business Setup Calculator Form Submission from {{from_name}}

From: {{from_name}}
Email: {{from_email}}
Phone: {{phone}}
Preferred Language: {{preferred_language}}

BUSINESS DETAILS:
==================
Emirate: {{emirate}}
Jurisdiction: {{jurisdiction}}
Legal Structure: {{legal_structure}}
Business Activity: {{business_activity}}
Trade License Type: {{trade_license_type}}
Living in UAE: {{living_in_uae}}
UAE Residency Visa: {{residency_visa}}
Primary Purpose: {{primary_purpose}}
Has Business Plan: {{business_plan}}

REQUIREMENTS:
==================
Number of Owners/Shareholders: {{owners_count}}
Initial Visas Needed: {{visas_count}}
Dependent Visas: {{dependent_visas_count}}
Office Space Type: {{office_space_type}}
Service Location: {{service_location}}
Customer Type: {{customer_type}}
Business Start Timeline: {{business_start_timeline}}
Annual Turnover: {{annual_turnover}}
Additional Services: {{additional_services}}

---
Full Details:
{{message}}
```

5. Set the **To Email** field to: `{{to_email}}`
6. Note down your **Template ID** (e.g., `template_xyz789`)

## Step 4: Get Your Public Key

1. Go to **Account** section in EmailJS dashboard
2. Find your **Public Key** (also called User ID)
3. Copy it (looks like: `xYz123AbC456`)

## Step 5: Update the HTML File

Open `index.html` and find these lines (around line 10-13):

```javascript
emailjs.init('YOUR_PUBLIC_KEY');
```

Replace `YOUR_PUBLIC_KEY` with your actual public key from Step 4.

Then find this line (around line 1745):

```javascript
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
```

Replace:
- `YOUR_SERVICE_ID` with your Service ID from Step 2
- `YOUR_TEMPLATE_ID` with your Template ID from Step 3

Example:
```javascript
emailjs.init('xYz123AbC456');
// ... later in the code
emailjs.send('service_abc123', 'template_xyz789', templateParams)
```

## Step 6: Test the Form

1. Open the `index.html` file in your web browser
2. Fill out all the form steps
3. Click Submit on the final step
4. You should receive an email at sabanampoudel5@gmail.com with all the form data
5. The user will see the "Thank You" page from Biz Limited

## Troubleshooting

- **No email received?** Check your EmailJS dashboard to see if the email was sent
- **Email in spam?** Check your spam folder and mark EmailJS emails as "Not Spam"
- **Error in console?** Open browser Developer Tools (F12) and check the Console tab for error messages
- **Free tier limit:** EmailJS free tier allows 200 emails/month. Upgrade if you need more.

## Alternative: Using Formspree (Simpler Setup)

If EmailJS is too complicated, you can use Formspree instead:

1. Go to [https://formspree.io/](https://formspree.io/)
2. Sign up and create a new form
3. Get your form endpoint URL
4. I can help you modify the code to use Formspree instead

---

**Note:** The form will still show the thank you page even if email sending fails. All form data is collected and ready to be sent to sabanampoudel5@gmail.com once you complete the setup above.
