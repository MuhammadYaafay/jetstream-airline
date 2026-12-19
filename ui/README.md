# JetStream Airline Management System UI

A modern, responsive web application for managing airline bookings, built with Next.js and shadcn/ui.

## 🚀 Features

- **Flight Search & Booking**
- **Check-in**
- **Flight Status**
- **Travel Deals & Special Offers**
- **Loyalty Program**
- **My Bookings**
- **Travel Information**
  - Travel Documents
  - Onboard Experience
  - Special Assistance
  - Travel Classes
- **Responsive Design** - Works on desktop, tablet, and mobile devices
- **Dark/Light Mode** - Built-in theme support

## 🛠 Tech Stack

- **Frontend Framework**: Next.js 15
- **UI Library**: shadcn/ui (Radix UI + Tailwind CSS)
- **Styling**: Tailwind CSS
- **Icons**: Lucide Icons
- **Form Handling**: React Hook Form
- **Date Handling**: date-fns
- **State Management**: React Context
- **Type Safety**: TypeScript

## 📦 Getting Started

### Prerequisites

- Node.js 18+
- npm or pnpm

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/JetStream-Airline_Management_System_UI.git
   cd JetStream-Airline_Management_System_UI
   ```

2. Install dependencies
   ```bash
   npm install
   # or
   pnpm install
   ```

3. Run the development server
   ```bash
   npm run dev
   # or
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## 🏗 Project Structure

```
.
├── app/                    # App router pages and routes
│   ├── booking/           # Flight booking flow
│   ├── check-in/          # Online check-in
│   ├── destinations/      # Destination information
│   └── ...
├── components/            # Reusable UI components
│   ├── ui/               # shadcn/ui components
│   ├── header.tsx        # Main navigation header
│   ├── footer.tsx        # Page footer
│   └── ...
├── lib/                   # Utility functions and configs
├── public/                # Static files
└── styles/                # Global styles
```

## 🌟 Key Components

- **Header**: Responsive navigation with user authentication
- **Flight Search**: Intuitive search interface with filters
- **Booking Flow**: Multi-step booking process
- **Flight Cards**: Attractive flight options display
- **Seat Selection**: Interactive seat map
- **Payment Integration**: Secure payment processing
- **Booking Management**: View and manage existing bookings

## 🎨 Theming

This project supports light and dark modes. The theme is managed using `next-themes` and can be toggled via the theme switcher in the header.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
