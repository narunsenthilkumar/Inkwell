# Inkwell — A Modern Content Platform

A secure, scalable content management platform for writers, thinkers, and creators. Publish articles, engage with readers, and build your audience with built-in commenting functionality.

## Features

- 📝 **Create & Publish** - Write and publish articles with a rich editor
- 💬 **Comments System** - Engage with readers through nested comments
- 👤 **User Management** - Sign up, login, and manage user profiles
- 🎨 **Modern Design** - Beautiful, responsive UI built with Tailwind CSS
- 🌓 **Dark Mode** - Dark theme support for comfortable reading
- 🔐 **Secure** - Role-based access control with admin and user roles
- ⚡ **Fast** - React-powered interactive experience

## Tech Stack

- **Frontend Framework**: React 18
- **Styling**: Tailwind CSS
- **Build Tool**: Babel (for JSX transformation)
- **Fonts**: Inter, Fraunces, JetBrains Mono
- **UI Components**: Custom components with vanilla React

## Project Structure

```
Blog_with_comments/
├── index.html          # Main application file (React components included)
├── README.md           # Project documentation
├── .gitignore          # Git ignore rules
└── LICENSE             # MIT License
```

## Getting Started

### Prerequisites

- Web browser (Chrome, Firefox, Safari, or Edge)
- No build step required - runs directly in the browser

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/inkwell.git
   cd inkwell
   ```

2. Open the application:
   - Open `index.html` directly in your web browser
   - Or serve with a local server:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```

3. Access the application at `http://localhost:8000`

## Usage

### User Accounts

Pre-loaded demo accounts for testing:

| Email | Password | Role |
|-------|----------|------|
| ada@inkwell.dev | password | Admin |
| marcus@inkwell.dev | password | User |
| sofia@inkwell.dev | password | User |
| yuki@inkwell.dev | password | User |

### Features Guide

- **Create Post**: Write articles using the editor
- **Add Comments**: Engage with posts through threaded comments
- **Edit Profile**: Update your bio and avatar
- **Manage Content**: View and manage your published posts

## Development

### Project is currently using:

- Client-side React with inline JSX (via Babel standalone)
- Local state management for users, posts, and comments
- Mock data for development and testing

### Next Steps for Enhancement

- [ ] Backend API integration (Node.js/Express, Python/Django, etc.)
- [ ] Database integration (MongoDB, PostgreSQL, etc.)
- [ ] Authentication system (JWT, OAuth)
- [ ] Image upload functionality
- [ ] Email notifications
- [ ] Search and filtering
- [ ] User followers system
- [ ] Content moderation tools

## Browser Support

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Optimizations

- Inline React and Babel for instant load
- Tailwind CSS for optimized styling
- Smooth animations and transitions
- Responsive design for all screen sizes

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

## Support

For support, please open an issue in the GitHub repository or contact the maintainers.

## Roadmap

- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Analytics dashboard
- [ ] Advanced SEO features
- [ ] API for third-party integrations
- [ ] Webhooks system

---

Built with ❤️ for creators and writers.
