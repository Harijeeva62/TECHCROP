# TechCorp Website

A modern, responsive business website built with React, Vite, TailwindCSS, and Supabase.

## 🚀 Quick Start

### Clone and Run (No Configuration Needed!)

```bash
# Clone the repository
git clone <your-repo-url>
cd project

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will run in **demo mode** without any configuration! Visit `http://localhost:5173` to see it in action.

> **Note:** In demo mode, the contact form will display a warning. To enable full functionality with database storage, follow the Supabase Configuration section below.

## 📦 Available Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build locally
npm run lint     # Run ESLint
```

## 🔧 Supabase Configuration (Optional)

To enable contact form submissions with database storage:

### 1. Create Environment File

```bash
cp .env.example .env
```

### 2. Add Your Supabase Credentials

Edit the `.env` file and add your Supabase project credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

**Where to find these values:**
1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Go to Settings → API
4. Copy the URL and anon/public key

### 3. Set Up Database Table

Run the migration in your Supabase project:

```sql
-- Located in: supabase/migrations/20260316065532_create_contact_submissions_table.sql
CREATE TABLE contact_submissions (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  name text NOT NULL,
  email text NOT NULL,
  message text NOT NULL,
  created_at timestamp with time zone DEFAULT timezone('utc'::text, now()) NOT NULL
);
```

### 4. Restart Development Server

```bash
npm run dev
```

The contact form will now save submissions to your Supabase database!

## 🌐 Deployment

### Build for Production

```bash
npm run build
```

The optimized files will be in the `dist/` folder.

### Deploy to Vercel/Netlify

1. **Add environment variables** in your hosting platform's dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

2. **Build command:** `npm run build`
3. **Output directory:** `dist`

## 📁 Project Structure

```
project/
├── public/              # Static assets
├── src/
│   ├── components/      # Reusable React components
│   ├── pages/          # Page components
│   ├── context/        # React context providers
│   ├── lib/            # External service configurations
│   ├── App.js          # Main app component
│   └── main.js         # App entry point
├── supabase/           # Database migrations
├── .env.example        # Environment variables template
└── package.json        # Dependencies and scripts
```

## 🛠️ Tech Stack

- **React** - UI library
- **Vite** - Build tool and dev server
- **TailwindCSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Framer Motion** - Animation library
- **Supabase** - Backend as a service (optional)
- **Lucide React** - Icon library
- **Leaflet** - Interactive maps

## 🎨 Features

- ✅ Fully responsive design
- ✅ Dark mode support
- ✅ Smooth animations with Framer Motion
- ✅ Contact form with Supabase integration
- ✅ Interactive maps (OpenStreetMap)
- ✅ SEO optimized
- ✅ Works without configuration (demo mode)

## 🐛 Troubleshooting

### White Screen After Cloning?

The app now prevents this! It will run in demo mode even without environment variables. If you still see a white screen:

1. Check browser console (F12) for errors
2. Clear your browser cache
3. Ensure all dependencies are installed: `npm install`
4. Try: `rm -rf node_modules package-lock.json && npm install`

### Contact Form Not Working?

If you see a yellow warning on the contact page, Supabase is not configured. Follow the **Supabase Configuration** section above.

## 📝 License

MIT License - feel free to use this project for your own purposes.

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

---

**Made with ❤️ using React and Vite**
