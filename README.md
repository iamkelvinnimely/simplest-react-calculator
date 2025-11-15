# Simplest Working Calculator

A minimal yet functional arithmetic calculator built with React, created as part of the **Meta Front-End Development Professional Certificate** course on Coursera. This project demonstrates core React concepts including hooks, state management, form handling, and DOM manipulation.

##  Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [How to Use](#how-to-use)
- [Code Architecture](#code-architecture)
- [Known Issues & Future Enhancements](#known-issues--future-enhancements)
- [Learning Outcomes](#learning-outcomes)
- [Course Information](#course-information)

##  Features

- **Arithmetic Operations**: Add, subtract, multiply, and divide numbers
- **Running Total Display**: View your accumulated result in real-time
- **Numeric Input**: Input field with numeric validation
- **Reset Functions**: 
  - Reset Input: Clear the current input field
  - Reset Result: Reset the total back to zero
- **Clean UI**: Minimal, intuitive interface with clear button styling
- **Responsive Design**: Works across different screen sizes

##  Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 19.2.0 | JavaScript library for building the UI |
| **React DOM** | 19.2.0 | Rendering React components to the DOM |
| **React Scripts** | 5.0.1 | Build and development server configuration |
| **Testing Library** | 16.3.0 | Testing utilities for React components |
| **Jest** | (via CRA) | JavaScript testing framework |

### Key React Concepts Used:
- **useState Hook**: Managing the `result` state
- **useRef Hook**: Direct DOM access for input and result elements
- **Functional Components**: Modern React approach
- **Form Events**: Handling button clicks and form submissions

##  Project Structure

`
calculator-app/
 public/
    index.html          # Root HTML template
    manifest.json       # PWA manifest
    robots.txt          # SEO robots file
 src/
    App.js              # Main calculator component
    App.css             # Component styling
    index.js            # React entry point
    index.css           # Global styles (if present)
 package.json            # Project dependencies and scripts
 README.md               # This file
`

### Component Hierarchy:
`
<App>
   Display (result state)
   Input Field (numeric)
   Buttons (operation handlers)
`

##  Installation & Setup

### Prerequisites
- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **npm** (v6 or higher) - Comes with Node.js

### Step-by-Step Instructions

1. **Clone or download this repository**
   powershell
   cd calculator-app
   

2. **Install dependencies**
   powershell
   npm install
   

3. **Start the development server**
   powershell
   npm start
   
   The app will open automatically at `http://localhost:3000`

4. **Build for production** (optional)
   powershell
   npm run build
   

##  How to Use

1. **Enter a number** in the input field
2. **Click an operation button** (Add, Subtract, Multiply, or Divide)
   - Your number is applied to the running total
   - The display updates to show the result
3. **Enter another number** and click an operation to continue
4. **View your result** in the display area at the top
5. **Reset as needed**:
   - Click "reset input" to clear the input field
   - Click "reset result" to start over with a total of 0

### Example Calculation:
- Input: `5`  Click "add"  Result: `5`
- Input: `3`  Click "multiply"  Result: `8` 
- Input: `2`  Click "add"  Result: `10`

##  Code Architecture

### State Management
The calculator uses **one piece of state**:
powershell
const [result, setResult] = useState(0);

This tracks the running total of all operations.

### DOM References
Two refs provide direct DOM access:
powershell
const inputRef = useRef(null);      // Access to the input field
const resultRef = useRef(null);     // Access to the result display


### Operation Functions
Each arithmetic function follows the same pattern:
powershell
function operation(e) {
  e.preventDefault();                           // Prevent form submission
  setResult((result) => result OP value);       // Apply operation
  // where OP is +, -, *, or /
}


The **functional update** pattern (`setResult(prevState => ...)` ) ensures the latest state is used, preventing stale closures.

### User Flow
1. User types a number  stored in `inputRef.current.value`
2. User clicks operation  function reads input value
3. Operation applies to `result` state  display updates
4. Input field retains value for next operation

##  Known Issues & Future Enhancements

### Current Limitations
- **Comment Inconsistencies**: Some function comments don't match their implementation (e.g., `times()` function is documented as "plus function")
- **No Error Handling**: Division by zero will result in `Infinity`; no user feedback
- **No Input Clearing**: Input field isn't automatically cleared after operations
- **Limited Decimal Support**: No decimal point input capability
- **No Calculation History**: Previous calculations aren't tracked
- **No Keyboard Support**: Must click buttons; no keyboard number entry

### Future Enhancement Ideas
- Add decimal point support for more precise calculations
- Implement error handling and user feedback
- Auto-clear input field after each operation
- Add keyboard event listeners for number entry
- Add calculation history or memory functions
- Display more decimal places or implement rounding
- Add additional operations (percentage, square root, etc.)
- Improve accessibility (ARIA labels, keyboard navigation)
- Add dark mode toggle
- Create unit tests with React Testing Library

##  Learning Outcomes

This project reinforced key React fundamentals:

 **React Hooks**: Practical use of `useState()` and `useRef()` for state and DOM manipulation
 **Component Lifecycle**: Understanding when state updates trigger re-renders
 **Event Handling**: Form submission and button click events with `preventDefault()`
 **State Immutability**: Using functional updates to avoid state mutation bugs
 **Functional Components**: Building components without class syntax
 **CSS Styling**: Basic styling with vanilla CSS and responsive design principles
 **Form Handling**: Creating controlled and uncontrolled input elements
 **Create React App Workflow**: Project setup, development server, and build processes

##  Course Information

**Course**: React Basics  
**Part of**: Meta Front-End Development Professional Certificate  
**Platform**: Coursera  
**Provider**: Meta (Facebook)

This course is part of a comprehensive professional certificate program covering:
- HTML & CSS Fundamentals
- React Basics (this course)
- Advanced React
- Front-End JavaScript
- Capstone Project

[Learn more about the program](https://www.coursera.org/professional-certificates/meta-front-end-developer)

##  License

This project was created as part of a Coursera learning program. Feel free to use it as a reference or starting point for your own projects.

##  Contributing

This is a learning project, but suggestions and improvements are welcome! If you have ideas for enhancements or spot issues, feel free to contribute.

---

**Created**: November 2025  
**Last Updated**: November 2025
