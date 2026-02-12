# Smart Bantwal Bus Tracker

A real-time bus tracking application for Bantwal and surrounding areas. Users can search for bus routes, set alarms for departures, report bus changes, and send feedback.

## Features

### User Features
- **Search Bus Routes**: Find buses between two locations with departure times
- **Set Alarms**: Get notified 1 minute before your bus departs
- **Share on WhatsApp**: Share bus information instantly with others
- **Report Changes**: Report any bus timing or route changes
- **Send Feedback**: Provide feedback about the bus service
- **View Your Reports**: Track the status of your submitted reports

### Admin Features
- **Manage Buses**: Add, edit, and delete bus routes with ease
- **Easy Timing Input**: Use hour/minute dropdowns instead of manual text entry
- **Manage Locations**: Add new places/locations to the system
- **View Reports**: Monitor all user-submitted bus change reports
- **View Feedback**: See all user feedback submissions
- **Respond to Reports**: Add notes and mark reports as resolved

## How to Use

### For Users
1. Select your departure location in the "From" dropdown
2. Select your destination in the "To" dropdown
3. Click "Show Buses" to see available buses
4. Click the 🔔 icon to set an alarm (1 min before departure)
5. Use "Share on WhatsApp" to share bus information
6. Use the warning button ⚠️ to report changes
7. Use the chat button 💬 to send feedback

### For Admins
1. Click "Admin" link at the bottom of the page
2. Enter the admin password: `manvith@2007`
3. Manage buses, locations, reports, and feedback using the tabs

#### Adding a Bus
- Go to the "🚌 Buses" tab
- Fill in Bus Name/Number
- Select From and To locations
- Add stops from the list (click "+ Add Place" to add new locations)
- Add departure timings using the hour/minute dropdowns
- Click "Add Bus"

#### Managing Locations
- Go to the "📍 Places" tab
- View all available locations
- Click "+ Add New Place" to add a new location
- Click × to delete custom locations (default locations cannot be deleted)

#### Viewing Reports and Feedback
- Go to the "🚨 Reports" tab to see bus change reports
- Go to the "💬 Feedback" tab to see user feedback
- Add notes to reports and mark them as resolved

## Data Storage

All data is stored in your browser's localStorage:
- Buses and locations
- User feedback and bus change reports
- Bus alarms

**Note**: Data is device-specific and won't sync across devices.

## Admin Password

The admin password is: `manvith@2007`

## Technical Details

- Built with HTML, CSS, and JavaScript
- No backend required - fully client-side
- Responsive design for mobile and desktop
- Notification support for bus alarms
- WhatsApp integration for sharing

## Browser Support

Works on modern browsers supporting:
- localStorage
- ES6 JavaScript
- CSS Flexbox
- Web Notifications API

## Support

For issues or feature requests, please use the feedback feature in the application.

---

**Created by**: Manvith SB  
**Last Updated**: February 2026
