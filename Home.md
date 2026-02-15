# RentalVOD Project Laravel

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/RentalVOD-Project-Laravel/Build.yml?label=build&logo=github)](https://github.com/dawidolko/RentalVOD-Project-Laravel/actions)
[![License](https://img.shields.io/github/license/dawidolko/RentalVOD-Project-Laravel)](https://github.com/dawidolko/RentalVOD-Project-Laravel/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/RentalVOD-Project-Laravel?style=social)](https://github.com/dawidolko/RentalVOD-Project-Laravel/stargazers)

## Overview

A comprehensive video-on-demand rental platform built with Laravel framework, featuring movie catalog, rental management, streaming capabilities, and payment processing. This full-stack application provides a complete solution for online video rental services with user subscriptions, viewing history, and content management.

### Key Features

- 🎬 **Movie Catalog** - Browse and search video content
- 💳 **Rental System** - Pay-per-view and subscription models
- 📺 **Streaming** - Video playback integration
- 👤 **User Accounts** - Profile management and watch history
- 🔍 **Advanced Search** - Filter by genre, year, rating
- ⭐ **Reviews & Ratings** - User feedback system
- 📊 **Admin Dashboard** - Content and user management
- 💰 **Payment Integration** - Secure transaction processing

## Technology Stack

- **Laravel** - PHP framework
- **MySQL** - Database management
- **Blade** - Templating engine
- **JavaScript** - Frontend interactivity
- **CSS3** - Styling and layout
- **Bootstrap** - UI components
- **Video.js** - Video player

## Project Structure

```
RentalVOD-Project-Laravel/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── views/
│   ├── js/
│   └── css/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/RentalVOD-Project-Laravel.git

# Navigate to project
cd RentalVOD-Project-Laravel

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Seed database
php artisan db:seed

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.