# CBC Limo - Premium Luxury Transportation

A modern, responsive website for CBC Limo's premium limousine services built with Next.js, TypeScript, and Tailwind CSS.

## Features

- 🚗 **Modern 3D Splash Screen** - Animated car entrance with rotating 3D view
- 📧 **Contact Form Backend** - Fully functional email system with API routes
- 🎨 **Beautiful UI/UX** - Modern design with luxury aesthetics
- 📱 **Responsive Design** - Works perfectly on all devices
- 🌐 **Bilingual Support** - English and French language support
- ⚡ **Fast Performance** - Optimized for speed and SEO

## Contact Form Backend Setup

### 1. Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Email Configuration
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
ADMIN_EMAIL=admin@cbclimo.
```

### 2. Gmail Setup (Recommended)

For Gmail, you need to use an App Password:

1. Go to your [Google Account settings](https://myaccount.google.com/)
2. Enable 2-factor authentication
3. Go to Security → App passwords
4. Generate a new app password for "Mail"
5. Use this password in your `EMAIL_PASS` variable

### 3. Alternative Email Providers

You can modify the email configuration in `app/api/contact/route.ts`:

```typescript
const transporter = nodemailer.createTransporter({
  service: 'outlook', // or 'yahoo', 'hotmail', etc.
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASS,
  },
})
```

### 4. Production Deployment

For production hosting (like Hostinger, Vercel, Netlify):

1. **Vercel**: Add environment variables in the Vercel dashboard
2. **Netlify**: Add environment variables in the Netlify dashboard
3. **Hostinger**: Add environment variables in your hosting control panel

## API Endpoints

### POST `/api/contact`

Handles contact form submissions and sends emails.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "service": "Airport Transfer",
  "date": "2024-01-15",
  "time": "14:30",
  "pickup": "Toronto Airport",
  "destination": "Downtown Toronto",
  "passengers": "2",
  "message": "Additional requirements..."
}
```

**Response:**
```json
{
  "success": true,
  "message": "Quote request submitted successfully! We will contact you within 15 minutes."
}
```

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd cbclim
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables (see above)

4. Run the development server:
```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Build for Production

```bash
npm run build
npm start
```

## File Structure

```
cbclim/
├── app/
│   ├── api/
│   │   └── contact/
│   │       └── route.ts          # Contact form API endpoint
│   ├── contact/
│   │   └── page.tsx              # Contact page with form
│   ├── home/
│   │   └── page.tsx              # Homepage
│   ├── fleet/
│   │   └── page.tsx              # Fleet page
│   ├── about/
│   │   └── page.tsx              # About page
│   ├── splash/
│   │   └── page.tsx              # 3D splash screen
│   └── layout.tsx                # Root layout
├── components/
│   ├── ui/                       # UI components
│   └── header.tsx                # Navigation header
├── public/                       # Static assets
└── package.json
```

## Technologies Used

- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Nodemailer** - Email sending functionality
- **Lucide React** - Icon library

## Support

For support or questions, contact:
- Phone: +1 (416) 716-3400
- Email: info@cbclimo.com

## License

This project is proprietary to CBC Limo.


