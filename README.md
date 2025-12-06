# Alumni Management System

A comprehensive web-based platform for managing alumni networks, events, job postings, and community engagement.

## Features

### For Alumni
- **User Registration & Profile Management** - Alumni can create and manage their profiles with personal information, batch year, course details, and profile pictures
- **Event Calendar** - View and register for upcoming alumni events and reunions
- **Job Board** - Access career opportunities posted by fellow alumni and organizations
- **Discussion Forums** - Engage with the alumni community through topic-based forums
- **Photo Gallery** - Browse and share memories from events and gatherings
- **Alumni Directory** - Connect with fellow graduates and expand your network

### For Administrators
- **User Management** - Verify and manage alumni accounts
- **Event Management** - Create, edit, and manage alumni events with banners and schedules
- **Job Posting Management** - Moderate and publish career opportunities
- **Forum Moderation** - Manage discussion topics and community engagement
- **Gallery Management** - Upload and organize event photos
- **Course Management** - Maintain list of courses and programs
- **System Settings** - Configure site name, contact information, cover images, and about content

## Technology Stack

- **Backend**: PHP with MySQL database
- **Frontend**: HTML5, CSS3, JavaScript, jQuery
- **Framework**: Bootstrap 4
- **Additional Libraries**:
  - Font Awesome (icons)
  - Select2 (enhanced dropdowns)
  - jQuery Datetimepicker
  - Magnific Popup (image viewer)
  - jQuery Text Editor

## Installation

1. **Prerequisites**
   - PHP 7.2 or higher
   - MySQL/MariaDB
   - Apache/Nginx web server
   - phpMyAdmin (optional)

2. **Database Setup**
   ```bash
   # Import the database
   mysql -u root -p < alumni/database/alumni_db.sql
   ```

3. **Configuration**
   - Update database credentials in `alumni/admin/db_connect.php`
   ```php
   $conn = new mysqli('localhost', 'username', 'password', 'alumni_db');
   ```

4. **File Permissions**
   - Ensure write permissions for upload directories:
     - `alumni/admin/assets/uploads/`

5. **Access the Application**
   - Frontend: `http://localhost/alumni/`
   - Admin Panel: `http://localhost/alumni/admin/`

## Default Admin Credentials

Check `alumni/admin/readme.txt` for default login credentials.

## Project Structure

```
alumni/
├── admin/              # Admin panel
│   ├── assets/        # CSS, JS, images, uploads
│   ├── *.php          # Admin functionality files
├── database/          # SQL database file
├── css/               # Frontend stylesheets
├── *.php              # Frontend pages
└── README.md          # This file
```

## Key Pages

- `index.php` - Main entry point with navigation
- `home.php` - Homepage with upcoming events
- `alumni_list.php` - Alumni directory
- `gallery.php` - Photo gallery
- `careers.php` - Job listings (requires login)
- `forum.php` - Discussion forums (requires login)
- `about.php` - About the organization

## Database Tables

- `alumnus_bio` - Alumni profile information
- `events` - Event listings and schedules
- `careers` - Job postings
- `forum_topics` & `forum_comments` - Discussion forums
- `gallery` - Photo gallery
- `courses` - Academic programs
- `users` - Admin users
- `system_settings` - Site configuration

## Security Notes

- Change default admin credentials immediately after installation
- Keep PHP and database software updated
- Use HTTPS in production
- Implement proper input validation and sanitization
- Regular database backups recommended

## Support

For issues or questions, contact the system administrator at the email configured in system settings.

## License

This project is for educational and organizational use.
