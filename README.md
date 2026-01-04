# 🎉 Eventide

**Eventide** is a modern, feature-rich event management platform built with Next.js 15, TypeScript, and PostgreSQL. It enables users to create, discover, and manage events with features like registration workflows, organizer approval systems, email-based check-ins, AI-powered content generation, and comprehensive event analytics.

![Next.js](https://img.shields.io/badge/Next.js-15.5-black?style=flat&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-336791?style=flat&logo=postgresql)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=flat&logo=prisma)




## ✨ Features

### 🎯 Core Features
- **Event Creation & Management**: Create events with detailed information, custom questions, and flexible settings
- **Event Discovery**: Browse and search events with advanced filtering (category, type, price, location)
- **User Authentication**: Secure authentication using NextAuth.js with Google OAuth
- **Registration System**: Complete registration workflow with custom questions and organizer approval
- **Event Types**: Support for In-Person, Online, and Hybrid events
- **Pricing Options**: Free and paid events with revenue tracking

### 🎫 Registration & Check-In
- **Custom Registration Forms**: Add custom questions for attendees
- **Approval Workflow**: Organizers can approve/reject/waitlist registrations
- **QR Code Generation**: Unique QR codes for each registered attendee
- **Email-Based Check-In**: Hosts can check in attendees using their email
- **Registration Status Tracking**: Real-time status updates for attendees

### 🤖 AI-Powered Features
- **Event Description Enhancement**: Use gemini AI to improve event descriptions
- **Auto-Fill Event Details**: Describe your event in natural language (min 30 words) and AI fills the form
- **LinkedIn Post Generation**: AI-generated LinkedIn posts for attendees after events end
- **Smart Content**: Powered by Gemini's 3.3 70B model

### 📅 Integrations
- **Google Calendar**: Add events directly to Google Calendar after registration
- **Real-Time Updates**: Live event updates and registration status
- **Email Notifications**: Automated email notifications for registrations and status changes

### 📊 Analytics & Management
- **Event Dashboard**: Comprehensive dashboard for event organizers
- **Attendee Management**: View and manage all registrations
- **Revenue Tracking**: Track ticket sales and revenue per event
- **Event Statistics**: Total events, attendees, and engagement metrics

### 🎨 User Experience
- **Modern Dark UI**: Sleek dark theme with smooth animations
- **Responsive Design**: Fully responsive across all devices
- **Real-Time Search**: Instant search and filtering
- **Interactive Components**: Built with shadcn/ui and Radix UI

---

## 🛠 Tech Stack

### Frontend
- **Framework**: [Next.js 15](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/) + [Radix UI](https://www.radix-ui.com/)
- **Icons**: [Lucide React](https://lucide.dev/)
- **QR Codes**: [qrcode.react](https://github.com/zpao/qrcode.react)
- **QR Scanner**: [react-qr-reader](https://github.com/JodusNodus/react-qr-reader)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/)
- **API Routes**: Next.js API Routes
- **Authentication**: [NextAuth.js](https://next-auth.js.org/)
- **Database ORM**: [Prisma](https://www.prisma.io/)
- **Database**: [PostgreSQL](https://www.postgresql.org/) (Neon)

### AI & ML
- **AI Provider**: [gemini](https://gemini.com/)
- **Model**: Gemini 3.3 70B Versatile
- **SDK**: [gemini-sdk](https://www.npmjs.com/package/gemini-sdk)

### Development Tools
- **Package Manager**: pnpm
- **Linting**: ESLint
- **Type Checking**: TypeScript
- **Git Hooks**: Husky (optional)



## 🤖 AI Features

### 1. Event Description Enhancement
- **Model**: Gemini 3.3 70B
- **Purpose**: Improve event descriptions to be more engaging
- **Usage**: Click "Enhance" button in event creation form

### 2. AI Form Auto-Fill
- **Model**: Gemini 3.3 70B
- **Purpose**: Fill entire event form from natural language description
- **Usage**: Write 30+ words describing your event, click "Fill with AI"

### 3. LinkedIn Post Generation
- **Model**: Gemini 3.3 70B
- **Purpose**: Generate professional LinkedIn posts for attendees
- **Usage**: Available after event ends for checked-in attendees

---

## 🎨 UI Components

Built with [shadcn/ui](https://ui.shadcn.com/), including:

- **Forms**: Input, Textarea, Select, Checkbox, Radio Group
- **Navigation**: Tabs, Dropdown Menu
- **Feedback**: Badge, Button, Card, Dialog, Sonner (Toast)
- **Layout**: Separator, Avatar
- **Custom**: QR Code display, Event cards, Registration forms

---
