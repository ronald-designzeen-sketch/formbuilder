# Custom Form Builder - Design Zeen Marketing Agency

A powerful, self-hosted form builder that generates embeddable forms for your websites. No monthly fees - deploy once on Netlify and use forever!

## 🚀 Features

### Form Builder
- **Visual Form Builder**: Drag-and-drop interface to create forms
- **10+ Field Types**: Text, Email, Phone, Textarea, Dropdown, Radio, Checkboxes, Date, File Upload, Number
- **Multi-Step Forms**: Break long forms into multiple pages for better user experience
- **Customizable Design**: Change colors, labels, placeholders, and button text
- **Field Validation**: Required fields, email validation, phone validation

### Email Notifications
- **Multiple Recipients**: Send notifications to unlimited email addresses
- **Custom Email Content**: Automatically formatted emails with all form data
- **Professional HTML Emails**: Beautiful, responsive email templates

### Embed Anywhere
- **Universal Embed Code**: Works on any website platform (WordPress, Wix, Squarespace, HTML, etc.)
- **Responsive Design**: Looks great on desktop, tablet, and mobile
- **Customizable**: Matches your website's branding

### Data Management
- **Local Storage**: All forms saved in browser (can be exported)
- **Submission Tracking**: Keep track of all form submissions
- **Export Capability**: Export form data as needed

## 📦 What's Included

```
form-builder/
├── index.html              # Main form builder application
├── embed.html              # Embedded form renderer
├── netlify.toml            # Netlify configuration
├── package.json            # Dependencies
├── netlify/
│   └── functions/
│       └── send-email.js   # Email notification function
└── README.md               # This file
```

## 🌐 Deploy to Netlify (FREE)

### Step 1: Prepare Your Files

1. Download all files from the `form-builder` folder
2. Create a new folder on your computer called "form-builder"
3. Place all files inside this folder

### Step 2: Create a GitHub Repository (Optional but Recommended)

1. Go to [GitHub.com](https://github.com) and create a free account
2. Click "New Repository"
3. Name it "custom-form-builder"
4. Make it Public
5. Upload all your files to this repository

### Step 3: Deploy to Netlify

#### Option A: From GitHub (Recommended)

1. Go to [Netlify.com](https://netlify.com) and sign up for free
2. Click "Add new site" → "Import an existing project"
3. Choose "GitHub" and authorize Netlify
4. Select your "custom-form-builder" repository
5. Build settings should auto-detect - just click "Deploy"
6. Your site will be live in 1-2 minutes!

#### Option B: Drag and Drop

1. Go to [Netlify.com](https://netlify.com) and sign up for free
2. Drag your entire "form-builder" folder onto the Netlify dashboard
3. Your site will be live in 1-2 minutes!

### Step 4: Configure Email Notifications

For email notifications to work, you need to set up environment variables:

1. In your Netlify dashboard, go to "Site settings"
2. Click "Environment variables"
3. Add these variables:

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
SMTP_FROM=your-email@gmail.com
```

#### Using Gmail:

1. Go to your Google Account settings
2. Enable 2-Factor Authentication
3. Go to "App Passwords" section
4. Generate a new app password for "Mail"
5. Use this password as `SMTP_PASS`

#### Using Other Email Services:

- **Outlook/Hotmail**: 
  - Host: `smtp-mail.outlook.com`
  - Port: `587`

- **Yahoo**:
  - Host: `smtp.mail.yahoo.com`
  - Port: `587`

- **SendGrid** (Recommended for high volume):
  - Host: `smtp.sendgrid.net`
  - Port: `587`
  - User: `apikey`
  - Pass: Your SendGrid API key

### Step 5: Custom Domain (Optional)

1. In Netlify, go to "Domain settings"
2. Click "Add custom domain"
3. Follow the instructions to connect your domain

## 📖 How to Use

### Creating Your First Form

1. Open your deployed site (e.g., `https://your-site.netlify.app`)
2. Click "Create New Form"
3. Give your form a name
4. Add fields by clicking on field types in the left panel
5. Customize each field:
   - Edit the label
   - Add placeholder text
   - Mark as required
   - Add options (for dropdowns, radio, checkboxes)

### Configuring Multi-Step Forms

1. Go to the "Settings" tab
2. Enable "Multi-Step Form"
3. In the "Builder" tab, edit each field
4. Set the "Step Number" for each field
5. Preview to see your multi-step form in action

### Setting Up Email Notifications

1. Go to the "Settings" tab
2. Click "Add Email" under "Email Notifications"
3. Enter the email address that should receive notifications
4. Add multiple emails if needed
5. Test your form to ensure emails are being sent

### Customizing Your Form

**In the Settings Tab:**
- **Submit Button Text**: Change what the button says
- **Success Message**: Customize the thank you message
- **Redirect URL**: Send users to a specific page after submission
- **Form Color**: Change the primary color of your form

### Embedding Your Form

1. Click "Get Embed Code" button
2. Copy the embed code
3. Paste it into your website

**For WordPress:**
- Use a Custom HTML block
- Paste the embed code

**For Wix:**
- Add an "Embed HTML" element
- Paste the code

**For Squarespace:**
- Add a Code Block
- Paste the embed code

**For HTML websites:**
- Simply paste the code where you want the form to appear

## 🎨 Embed Code Examples

### Standard Embed (600px height)
```html
<iframe 
  src="https://your-site.netlify.app/embed/FORM_ID" 
  width="100%" 
  height="600" 
  frameborder="0" 
  style="border:none;">
</iframe>
```

### Full Height Embed (Auto-adjusts)
```html
<iframe 
  src="https://your-site.netlify.app/embed/FORM_ID" 
  width="100%" 
  height="100%" 
  frameborder="0" 
  style="border:none; min-height:600px;">
</iframe>
```

### Responsive Container
```html
<div style="max-width: 800px; margin: 0 auto; padding: 20px;">
  <iframe 
    src="https://your-site.netlify.app/embed/FORM_ID" 
    width="100%" 
    height="700" 
    frameborder="0" 
    style="border:none; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  </iframe>
</div>
```

## 🛠️ Advanced Configuration

### Customizing Form Styles

The forms use Tailwind CSS for styling. To customize further:

1. Edit `embed.html`
2. Modify the Tailwind classes in the component
3. Redeploy to Netlify

### Adding Custom Field Types

To add new field types:

1. Open `index.html`
2. Add your field type to `FIELD_TYPES` object
3. Add rendering logic in `FormField` component
4. Redeploy

### Webhook Integration

To send form data to external services:

1. Open `embed.html`
2. In the `handleSubmit` function, add:

```javascript
await fetch('https://your-webhook-url.com', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(submission)
});
```

## 🔒 Security & Privacy

- All form data is stored locally in browser localStorage
- Email notifications use secure SMTP connections
- No data is sent to third-party services (except your email provider)
- Forms can be embedded in iframes safely

## 📊 Tracking Submissions

Submissions are stored in browser localStorage. To view them:

1. Open browser Developer Tools (F12)
2. Go to Application/Storage tab
3. Look for `formSubmissions` in localStorage
4. You can export this data as JSON

### To Add Database Storage:

You can modify the serverless function to save to:
- Airtable
- Google Sheets
- Firebase
- MongoDB
- Any database of your choice

## 🆘 Troubleshooting

### Emails Not Sending

1. Check environment variables are set correctly
2. Verify SMTP credentials
3. Check Netlify function logs
4. Test with a simpler SMTP service first

### Form Not Displaying

1. Check the embed code is correct
2. Verify the form ID exists
3. Check browser console for errors
4. Ensure iframe is allowed on your platform

### Multi-Step Not Working

1. Verify "Multi-Step" is enabled in settings
2. Check each field has a step number assigned
3. Preview the form to test

### Data Not Saving

1. Check browser localStorage isn't full
2. Try in a different browser
3. Clear cache and reload

## 💡 Tips for Success

1. **Test Thoroughly**: Always test your forms before going live
2. **Mobile Preview**: Check how forms look on mobile devices
3. **Keep It Simple**: Don't overwhelm users with too many fields
4. **Use Multi-Step**: Break long forms into logical steps
5. **Clear Labels**: Make sure field labels are clear and descriptive
6. **Required Fields**: Only mark truly essential fields as required
7. **Success Messages**: Write friendly, clear success messages
8. **Email Testing**: Send test submissions to verify emails work

## 🚀 Next Steps

Once deployed, you can:

1. Create multiple forms for different purposes
2. Embed them across multiple websites
3. Track all submissions in one place
4. Customize forms to match your brand
5. Add as many email recipients as needed

## 📞 Support

This is an open-source project created for Design Zeen Marketing Agency. 

For questions or issues:
- Check this README first
- Review Netlify documentation
- Test in incognito mode to rule out caching issues

## 📝 License

Free to use for commercial and personal projects.

---

**Created by Design Zeen Marketing Agency**
Durban, South Africa
Registration: 2025/782698/07

Enjoy unlimited forms without monthly fees! 🎉
# formbuilder
