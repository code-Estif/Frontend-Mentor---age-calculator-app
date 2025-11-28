# Age Calculator App

A beautiful, responsive age calculator application that calculates your age in years, months, and days. Built as a solution to the [Frontend Mentor Age Calculator App challenge](https://www.frontendmentor.io/challenges/age-calculator-app-dF9DFFpj-Q).

![Age Calculator App Preview](./preview.jpg)

## 🚀 Features

- **Accurate Age Calculation**: Calculates age in years, months, and days with precise date handling
- **Form Validation**: Comprehensive validation with helpful error messages:
  - Validates empty fields
  - Checks day range (1-31) and month range (1-12)
  - Prevents future dates
  - Validates actual calendar dates (e.g., prevents invalid dates like 31/04/1991)
- **Responsive Design**: Fully responsive layout that works perfectly on:
  - Mobile devices (375px)
  - Tablets (768px+)
  - Desktop screens (1440px+)
- **Smooth Animations**: Number animations when displaying calculated age
- **Interactive Elements**: Hover and focus states for all interactive components
- **Pixel-Perfect Design**: Matches the provided design specifications exactly

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: 
  - Custom properties
  - Flexbox for layout
  - Media queries for responsiveness
  - Custom font loading (@font-face)
- **JavaScript (Vanilla)**: 
  - Form validation
  - Date calculations
  - DOM manipulation
  - Animation using requestAnimationFrame

## 📁 Project Structure

```
age-calculator-app-main/
├── assets/
│   ├── fonts/
│   │   └── Poppins (various weights)
│   └── images/
│       ├── favicon-32x32.png
│       └── icon-arrow.svg
├── design/
│   ├── desktop-design.jpg
│   ├── desktop-completed.jpg
│   ├── mobile-design.jpg
│   └── active-states.jpg
├── index.html
├── style.css
├── script.js
├── style-guide.md
└── README.md
```

## 🎨 Design Specifications

### Colors

- **Primary Purple**: `hsl(259, 100%, 65%)`
- **Error Red**: `hsl(0, 100%, 67%)`
- **White**: `hsl(0, 100%, 100%)`
- **Light Grey**: `hsl(0, 0%, 94%)`
- **Medium Grey**: `hsl(0, 0%, 86%)`
- **Text Grey**: `hsl(0, 1%, 44%)`
- **Black**: `hsl(0, 0%, 0%)`

### Typography

- **Font Family**: Poppins
- **Font Weights**: 400 (Regular, Italic), 700 (Bold), 800 (ExtraBold Italic)
- **Input Font Size**: 32px (desktop), 20px (mobile)
- **Result Font Size**: 104px (desktop), 56px (mobile)

### Layout

- **Mobile**: 375px width
- **Desktop**: 1440px width
- **Card Border Radius**: 24px 24px 200px 24px (desktop), 20px 20px 100px 20px (mobile)

## 🚀 Getting Started

### Prerequisites

No build tools or dependencies required! This is a pure HTML, CSS, and JavaScript project.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/age-calculator-app-main.git
```

2. Navigate to the project directory:
```bash
cd age-calculator-app-main
```

3. Open `index.html` in your web browser:
   - Simply double-click the file, or
   - Use a local server (recommended):
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```

4. Open your browser and navigate to `http://localhost:8000`

## 💻 Usage

1. Enter your birth date:
   - **Day**: Enter a day (1-31)
   - **Month**: Enter a month (1-12)
   - **Year**: Enter your birth year

2. Click the purple circular button (or press Enter) to calculate your age

3. View your age displayed in:
   - Years
   - Months
   - Days

## ✨ Key Features Implementation

### Date Validation

The app includes comprehensive date validation:
- Checks for empty fields
- Validates numeric ranges
- Ensures dates are not in the future
- Validates actual calendar dates (handles leap years, month lengths, etc.)

### Age Calculation

The age calculation accurately handles:
- Month boundaries (e.g., if today is March 15 and birthday is April 20)
- Year boundaries
- Different month lengths (28, 29, 30, 31 days)
- Leap years

### Animations

The result numbers animate from 0 to the final calculated value using `requestAnimationFrame` for smooth performance.

## 📱 Responsive Breakpoints

- **Mobile**: Default styles (up to 767px)
- **Tablet**: `@media (min-width: 768px)`
- **Desktop**: `@media (min-width: 1440px)`

## 🎯 Challenges Solved

- ✅ Pixel-perfect design matching
- ✅ Responsive layout for all screen sizes
- ✅ Comprehensive form validation
- ✅ Accurate date calculations
- ✅ Smooth number animations
- ✅ Accessible form elements
- ✅ Error handling and user feedback

## 🔮 Future Enhancements

Potential improvements:
- Add keyboard navigation support
- Implement date picker component
- Add support for different date formats
- Add time zone handling
- Add age in weeks/hours/minutes
- Save calculation history

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Design challenge by [Frontend Mentor](https://www.frontendmentor.io)
- Font: [Poppins](https://fonts.google.com/specimen/Poppins) by Google Fonts

## 👤 Author

Built as a solution to Frontend Mentor challenge.

---

**Note**: This project was built as a practice project for improving front-end development skills. Feel free to use it as a reference or starting point for your own projects!
