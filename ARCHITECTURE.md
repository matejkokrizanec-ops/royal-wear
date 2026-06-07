# Kavarna Cartel - Architecture Overview

This document provides a visual representation of the architecture for the Kavarna Cartel coffee bar website. The diagram illustrates the main components and data flow of the system.

## Architecture Diagram

```mermaid
graph TD
    A[User Browser] -->|HTTP Request| B[Web Server / Static Hosting]
    B -->|Serves HTML/CSS/JS| C[Frontend Application]
    C -->|Requests Images| D[Image CDN - Unsplash]
    D -->|Returns Images| C
    C -->|User Interaction| E[Navigation & Sections]
    E -->|Menu Section| F[Menu Items]
    E -->|Gallery Section| G[Gallery Images]
    E -->|Contact Section| H[Contact Information]
    H -->|Reservation| I[Email Service<br/>info@cartel.si]
    H -->|Phone| J[Direct Contact<br/>+386 40 123 456]
    
    style A fill:#4A90E2
    style B fill:#7ED321
    style C fill:#F5A623
    style D fill:#BD10E0
    style I fill:#50E3C2
    style J fill:#50E3C2
```

## Component Description

### **Frontend (Client)**
- **Technology**: HTML5, CSS3, JavaScript
- **Framework**: Vanilla JavaScript (no framework required)
- **Styling**: CSS Grid, Flexbox, Responsive Design
- **Languages**: Slovenian (sl)
- **Features**: 
  - Responsive navigation menu
  - Hero section with call-to-action
  - About section with imagery
  - Menu grid with specialty offerings
  - Image gallery
  - Contact and reservation section

### **Web Server / Static Hosting**
- **Deployment Options**: 
  - GitHub Pages
  - Netlify
  - Vercel
  - Firebase Hosting
- **Content Delivery**: Static HTML, CSS, and JavaScript files
- **Performance**: CDN-enabled for fast global delivery

### **Image CDN (Unsplash)**
- **Purpose**: Provides high-quality, royalty-free images
- **Usage**: Header background, about section, menu cards, gallery
- **Integration**: Direct URL linking with query parameters for optimization

### **Contact & Reservation Mechanism**
- **Email**: info@cartel.si
- **Phone**: +386 40 123 456
- **Hours**: Monday–Sunday: 07:00 – 22:00
- **Future Enhancement**: Can integrate with reservation systems or email services

## Data Flow

1. **User requests the website** → Browser sends HTTP request to web server
2. **Server responds** → Serves index.html with embedded CSS and JavaScript
3. **Browser renders page** → CSS applies styling and layout
4. **Images load** → Frontend fetches images from Unsplash CDN
5. **User interaction** → JavaScript handles navigation and smooth scrolling
6. **Contact/Reservation** → User can email or call for reservations

## Current Status

This website is a **static site** with no backend database or API integration. All content is hardcoded in HTML, and all images are external resources from Unsplash.

## Future Enhancements

- **Backend API**: For dynamic menu management and orders
- **Reservation System**: Integration with booking/calendar service
- **CMS Integration**: To manage menu items and gallery without code changes
- **Email Service**: Automated confirmation emails for reservations
- **Analytics**: Track user behavior and conversion metrics
