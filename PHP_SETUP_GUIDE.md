# PHP Setup Guide for CarePlus Health

## The Issue
Your admin dashboard is showing "not valid JSON" because PHP is not installed or not running properly on your Windows system.

## Quick Solutions

### Option 1: Install XAMPP (Recommended)
1. Download XAMPP from https://www.apachefriends.org/download.html
2. Install XAMPP (includes PHP, Apache, MySQL)
3. Start XAMPP Control Panel
4. Start Apache service
5. Copy your TYproject folder to `C:\xampp\htdocs\`
6. Access via `http://localhost/TYproject/admin.html`

### Option 2: Install PHP Standalone
1. Download PHP from https://windows.php.net/download/
2. Extract to `C:\php`
3. Add `C:\php` to your Windows PATH
4. Restart command prompt
5. Run `php -S localhost:8000` from your project folder

### Option 3: Use the Fallback Version
If you can't install PHP right now, use the fallback admin page:
- Open `admin-fallback.html` in your browser
- This shows data from local storage (browser cache)
- Limited but functional for testing

## Testing Your Setup

1. Open `test-api.html` in your browser
2. Click the test buttons to check if PHP is working
3. If you see "Valid JSON" responses, PHP is working correctly

## Current Status
- ✅ Backend API endpoints created
- ✅ Admin dashboard created  
- ✅ Fallback version available
- ❌ PHP not installed/running (causing JSON error)

## Next Steps
1. Install PHP using one of the options above
2. Test with `test-api.html`
3. Use `admin.html` for full database functionality
4. Use `admin-fallback.html` as backup

## Files Created
- `api/get_appointments.php` - Retrieves appointments
- `api/get_contacts.php` - Retrieves contacts  
- `admin.html` - Main admin dashboard
- `admin-fallback.html` - Local storage fallback
- `test-api.html` - API testing page
