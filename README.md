# Motion Interior Design Studio - Premium Official Version

A premium interior design studio portfolio platform built with **React 19**, **TypeScript**, **Vite**, **Tailwind CSS**, and **Supabase**.

##  Features

- **Premium UI/UX**: Immersive, fluid animations powered by Framer Motion.
- **Admin Dashboard**: Comprehensive control panel at `/admin` for managing:
  - **Portfolio**: Projects with image galleries.
  - **Bookings**: Real-time appointment management.
  - **Content**: Edit hero text, about section, services, and contact info.
  - **Testimonials**: Manage client kind words.
  - **Settings**: Brand logo, business name, and footer configuration.
- **Responsive Design**: Fully optimized for mobile, tablet, and desktop.
- **Image Optimization**: Custom utility for client-side compression and transparency support.

##  Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/rudranilchakraborty308-cloud/motion-interior-design-studio-official.git
   cd motion-interior-design-studio-official
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory and add your Supabase credentials:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Run Development Server**:
   ```bash
   npm run dev
   ```

5. **Build for Production**:
   ```bash
   npm run build
   ```

##  Database Schema (Supabase)

To get started, ensure your Supabase project has the following tables:
- `bookings`
- `portfolio`
- `content` (with an ID named `global`)
- `testimonials`

##  Admin Access

Admin dashboard is accessible at `/admin`. 
*Note: Access is currently restricted to specific authenticated emails as defined in `src/admin/AdminApp.tsx`.*

##  License

MIT
