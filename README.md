# CineCart - Online Movie Ordering Platform

## Project Description

MovieSphere is a full-featured e-commerce platform designed for ordering movies and managing inventory. It provides a seamless user experience with secure authentication, movie browsing, shopping cart functionality, payment processing, and order management.

## Features

✨ **User Authentication**
- Secure login and registration system
- Email/Phone/Username login options
- Password protection

🎬 **Movie Browsing**
- Comprehensive movie list with details
- Movie statistics and analytics
- Detailed movie information pages

🛒 **Shopping Experience**
- Shopping cart management
- Payment gateway integration
- Order confirmation and tracking

📊 **Admin Dashboard**
- Admin login and authentication
- Stock management and updates
- Order history and analytics
- Movie statistics dashboard

📦 **Order Management**
- Order confirmation page
- Order success notifications
- Order history tracking
- Payment confirmation

## Project Structure

```
cineCart/
├── index.html                 # Login/Home page
├── register.html              # User registration
├── movie-list.html            # Browse available movies
├── movie-details.html         # Individual movie details
├── movie-statistics.html      # Movie analytics
├── cart.html                  # Shopping cart
├── payment.html               # Payment processing
├── order-confirmation.html    # Order confirmation
├── order-history.html         # User order history
├── order-success.html         # Success message
├── admin-login.html           # Admin authentication
├── admin-dashboard.html       # Admin control panel
├── stock-update.html          # Inventory management
└── styles.css                 # Global styling
```

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript
- **Styling**: Custom CSS with Remixicon icons
- **Fonts**: Google Fonts (Poppins, Roboto, Montserrat)
- **Icons**: Remixicon Library
- **Design Pattern**: Responsive web design

## Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for external resources (Google Fonts, Remixicon CDN)

### Installation

1. Clone or download the project files
2. Navigate to the project directory:
   ```bash
   cd cineCart
   ```
3. Open `index.html` in your web browser

### File Setup

Ensure all HTML files are in the same directory as `styles.css` for proper styling.

## Usage

### For Users
1. **Register/Login**: Create an account or log in with existing credentials
2. **Browse Movies**: Navigate to the movie list
3. **View Details**: Click on a movie to see full details
4. **Add to Cart**: Add desired movies to your cart
5. **Checkout**: Proceed to payment
6. **Order Confirmation**: View order confirmation and success page
7. **Track Orders**: Visit order history to track past purchases

### For Admins
1. **Admin Login**: Use admin credentials to access the dashboard
2. **Manage Stock**: Update movie inventory
3. **View Analytics**: Check movie statistics and sales data
4. **Manage Orders**: Monitor customer orders

## Key Pages

| Page | Purpose |
|------|---------|
| `index.html` | User login and authentication |
| `register.html` | New user registration |
| `movie-list.html` | Display all available movies |
| `movie-details.html` | Show detailed movie information |
| `cart.html` | Manage shopping cart items |
| `payment.html` | Process payment transactions |
| `order-success.html` | Confirmation after successful purchase |
| `admin-dashboard.html` | Admin control center |
| `stock-update.html` | Update movie inventory |

## Features in Development

- Backend API integration
- Database connectivity
- Email notifications
- Advanced search and filtering
- User reviews and ratings
- Wishlist functionality
- Multiple payment methods

## Security Notes

- Always use HTTPS in production
- Implement proper backend authentication
- Secure password storage with encryption
- Validate all user inputs
- Implement CSRF protection

## Future Enhancements

- Mobile app development
- Live streaming capabilities
- User profile customization
- Social sharing features
- Recommendation engine
- Subscription plans

## Support

For issues or questions, please contact the development team or create an issue in the project repository.
