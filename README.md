# Clean Auto Garage Website

A professional website for Clean Auto Garage - car repair and maintenance service in Utawala, Nairobi.

## Project Structure

```
clean-auto-garage/
├── index.html          # Homepage
├── contact.html        # Contact page with services, contact form, and map
├── css/
│   └── style.css      # Styling for the entire website
├── js/
│   └── script.js      # JavaScript for interactivity and form handling
└── images/            # Directory for service images
    ├── hero-car.jpg
    ├── engine-repair.jpg
    ├── brake-service.jpg
    ├── tire-service.jpg
    ├── oil-change.jpg
    ├── battery-service.jpg
    └── electrical.jpg
```

## Features

✅ **Homepage** - Hero section with welcome message and services overview
✅ **Contact Page** - Featuring:

- Email: cleanautogarage@gmail.com
- Phone: 0794 242 986
- Contact form for service bookings
- All 6 services with pricing
- Google Map showing Utawala, Nairobi location
  ✅ **Responsive Design** - Works on desktop, tablet, and mobile devices
  ✅ **Services Listing** - Engine Repair, Brake Service, Tire Service, Oil Change, Battery Service, Electrical Repair
  ✅ **Interactive Features** - Smooth scrolling, form validation, Google Maps integration

## How to Add Images

1. **Download Images**: Use free stock photo sites like:
   - Pexels.com
   - Unsplash.com
   - Pixabay.com

   Search for:
   - "car repair" or "mechanic working" for hero-car.jpg
   - "engine repair" for engine-repair.jpg
   - "brake service" for brake-service.jpg
   - "tire service" for tire-service.jpg
   - "oil change" for oil-change.jpg
   - "car battery" for battery-service.jpg
   - "car electrical system" for electrical.jpg

2. **Save Images**: Place all images in the `images/` folder with the exact filenames listed above

3. **Image Size**: Recommended sizes:
   - Hero image: 500x400px
   - Service cards: 400x250px

## How to Enable Google Maps

1. **Get API Key**:
   - Go to https://developers.google.com/maps
   - Click "Get Started"
   - Create a new project
   - Enable Maps JavaScript API
   - Create an API key

2. **Update contact.html** (optional):
   - Add your Google Maps API key in the `data-google-maps-api-key` attribute on the `#map` element.
   - If you leave it blank, the site will automatically display a fallback OpenStreetMap view.

   Example:

   ```html
   <div
     id="map"
     class="map-container"
     data-google-maps-api-key="YOUR_ACTUAL_API_KEY_HERE"
   ></div>
   ```

## Contact Information

- **Email**: cleanautogarage@gmail.com
- **Phone**: 0794 242 986
- **Location**: Utawala, Nairobi, Kenya
- **Working Hours**:
  - Monday - Friday: 8:00 AM - 6:00 PM
  - Saturday: 9:00 AM - 4:00 PM
  - Sunday: Closed

## Services & Pricing

| Service           | Starting Price |
| ----------------- | -------------- |
| Engine Repair     | KES 5,000      |
| Brake Service     | KES 3,000      |
| Tire Service      | KES 2,500      |
| Oil Change        | KES 1,500      |
| Battery Service   | KES 2,000      |
| Electrical Repair | KES 3,500      |

## How to Use

1. **Open in Browser**:
   - Double-click `index.html` to open in default browser
   - Or right-click and select "Open with" your preferred browser

2. **Navigation**:
   - Home page has hero section and services overview
   - Services link scrolls to services section
   - Contact page shows contact form, services details, and map

3. **Contact Form**:
   - Fill in your details and select service
   - Submit to open your email client with pre-filled information
   - Message will be sent to cleanautogarage@gmail.com

4. **Map**:
   - Interactive Google Map showing Utawala location
   - Click marker for contact details popup

## Customization

You can easily customize:

- Colors: Edit CSS in `css/style.css`
- Prices: Update in `contact.html` service cards
- Contact Info: Update email, phone, and hours in HTML files
- Services: Add or remove service cards by copying service-card div

## Browser Compatibility

- Chrome ✓
- Firefox ✓
- Safari ✓
- Edge ✓
- Mobile browsers ✓

## Future Enhancements

- Online booking system
- Customer testimonials section
- Photo gallery of completed repairs
- Blog with car maintenance tips
- WhatsApp integration
- Email backend for form submissions
