# 🔒 Password Generator

A modern, interactive web-based password generator that allows users to create strong, customizable passwords with various options including uppercase letters, lowercase letters, numbers, and symbols.

![Password Generator](https://img.shields.io/badge/Password-Generator-blue)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📋 Table of Contents

- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Flow Chart](#-flow-chart)
- [Architecture Diagram](#-architecture-diagram)
- [Password Generation Algorithm](#-password-generation-algorithm)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

- **Customizable Password Length**: Adjust password length from 1 to 20 characters using an interactive slider
- **Character Type Selection**: Choose from:
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Symbols (~`!@#$%^&*()_-+={[}]|:;"<,>.?/)
- **Real-time Strength Indicator**: Visual strength indicator showing password security level:
  - 🟢 Green: Strong password (uppercase + lowercase + (numbers OR symbols) + length ≥ 8)
  - 🟡 Yellow: Medium password (letters + (numbers OR symbols) + length ≥ 6)
  - 🔴 Red: Weak password (doesn't meet above criteria)
- **One-Click Copy**: Copy generated password to clipboard with a single click
- **Reset Functionality**: Reset all settings and clear the password with one button
- **Responsive Design**: Modern UI with beautiful background and smooth animations
- **Smart Validation**: Automatically adjusts password length if it's less than selected character types

## 🛠️ Technologies Used

- **HTML5**: Structure and semantic markup
- **CSS3**: Styling, animations, and responsive design
- **JavaScript (ES6+)**: Core functionality and interactivity
- **Google Fonts**: League Spartan and Poppins fonts
- **SVG**: Icons and favicon

## 📁 Project Structure

```
password-Generator/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and animations
├── script.js           # Core JavaScript logic
├── .gitignore          # Git ignore file
├── README.md           # Project documentation
│
└── assets/
    ├── img.png         # Background image
    ├── copy.svg        # Copy icon
    └── favicon.svg     # Lock icon favicon
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/manishg1808/password-Generator.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd password-Generator
   ```

3. **Open the project**
   - Simply open `index.html` in your web browser
   - Or use a local server (recommended):
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```

4. **Access the application**
   - Open `http://localhost:8000` in your browser

## 💻 Usage

1. **Set Password Length**: Use the slider to select desired password length (1-20 characters)

2. **Select Character Types**: Check the boxes for:
   - Uppercase letters
   - Lowercase letters
   - Numbers
   - Symbols

3. **Generate Password**: Click the "Generate Password" button

4. **Copy Password**: Click the copy button (📋) next to the password display

5. **Reset**: Click "Reset" to clear all settings and start fresh

## 🔄 How It Works

### Password Generation Process

1. **User Input**: User selects password length and character types
2. **Validation**: System ensures at least one character type is selected
3. **Compulsory Addition**: At least one character from each selected type is added
4. **Random Filling**: Remaining characters are randomly selected from chosen types
5. **Shuffling**: Password is shuffled using Fisher-Yates algorithm for randomness
6. **Strength Calculation**: Password strength is calculated based on complexity
7. **Display**: Generated password is shown with strength indicator

## 📊 Flow Chart

```mermaid
flowchart TD
    A[Start: User Opens App] --> B[Initialize: Set Default Values]
    B --> C[Display UI: Slider, Checkboxes, Buttons]
    C --> D{User Action}
    
    D -->|Adjust Slider| E[Update Password Length]
    E --> F[Update Length Display]
    F --> G[Update Slider Background]
    G --> C
    
    D -->|Toggle Checkbox| H[Update Check Count]
    H --> I{Password Length < Check Count?}
    I -->|Yes| J[Auto-adjust Length to Check Count]
    I -->|No| C
    J --> F
    
    D -->|Click Generate| K{At Least One Checkbox Selected?}
    K -->|No| L[Return: Do Nothing]
    K -->|Yes| M[Validate Length >= Check Count]
    M --> N[Create Function Array Based on Selected Types]
    N --> O[Compulsory Addition: Add One from Each Type]
    O --> P[Random Addition: Fill Remaining Characters]
    P --> Q[Shuffle Password: Fisher-Yates Algorithm]
    Q --> R[Display Password]
    R --> S[Calculate Strength]
    S --> T[Update Strength Indicator Color]
    T --> C
    
    D -->|Click Copy| U{Password Exists?}
    U -->|No| C
    U -->|Yes| V[Copy to Clipboard]
    V --> W[Show 'Copied' Message]
    W --> X[Hide Message After 2s]
    X --> C
    
    D -->|Click Reset| Y[Clear Password Display]
    Y --> Z[Uncheck All Checkboxes]
    Z --> AA[Reset Check Count]
    AA --> AB[Reset Strength Indicator to Grey]
    AB --> C
    
    L --> C
```

## 🏗️ Architecture Diagram

```mermaid
graph TB
    subgraph "User Interface Layer"
        A[HTML Structure]
        B[CSS Styling]
        C[User Interactions]
    end
    
    subgraph "JavaScript Logic Layer"
        D[Event Listeners]
        E[Password Generator]
        F[Strength Calculator]
        G[Clipboard Handler]
        H[UI Updater]
    end
    
    subgraph "Core Functions"
        I[generateUpperCase]
        J[generateLowerCase]
        K[generateRandomNumber]
        L[generateSymbol]
        M[shufflePassword]
        N[calcStrength]
    end
    
    subgraph "Data Storage"
        O[password variable]
        P[passwordLength variable]
        Q[checkCount variable]
    end
    
    A --> D
    B --> A
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    E --> I
    E --> J
    E --> K
    E --> L
    E --> M
    F --> N
    E --> O
    E --> P
    H --> Q
    G --> O
```

## 🔐 Password Generation Algorithm

### Step-by-Step Process

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Generator
    participant Shuffler
    participant StrengthCalc
    
    User->>UI: Select Length & Character Types
    User->>UI: Click Generate Button
    UI->>Generator: Validate Inputs
    Generator->>Generator: Create Function Array
    Generator->>Generator: Compulsory Addition (1 from each type)
    Generator->>Generator: Random Addition (fill remaining)
    Generator->>Shuffler: Pass Password Array
    Shuffler->>Shuffler: Apply Fisher-Yates Shuffle
    Shuffler->>UI: Return Shuffled Password
    UI->>StrengthCalc: Calculate Strength
    StrengthCalc->>UI: Return Strength Level
    UI->>User: Display Password & Strength
```

### Algorithm Details

1. **Function Array Creation**
   ```javascript
   // Based on selected checkboxes, create array of generator functions
   funcArr = [generateUpperCase, generateLowerCase, generateRandomNumber, generateSymbol]
   ```

2. **Compulsory Addition**
   ```javascript
   // Ensure at least one character from each selected type
   for each function in funcArr:
       password += function()
   ```

3. **Random Filling**
   ```javascript
   // Fill remaining length with random characters from selected types
   for remaining length:
       randomIndex = random(0, funcArr.length)
       password += funcArr[randomIndex]()
   ```

4. **Fisher-Yates Shuffle**
   ```javascript
   // Randomly shuffle the password array
   for i from length-1 down to 1:
       j = random(0, i+1)
       swap array[i] and array[j]
   ```

## 📸 Screenshots

### Main Interface
- Clean, modern UI with background image
- Interactive slider for password length
- Checkboxes for character type selection
- Real-time strength indicator
- Copy and Reset buttons

### Features Highlight
- **Password Display**: Shows generated password
- **Length Slider**: Visual feedback with background fill
- **Strength Indicator**: Color-coded (Green/Yellow/Red)
- **Copy Feedback**: "Copied" tooltip appears on successful copy

## 🎨 Design Features

- **Color Scheme**: 
  - Dark violet backgrounds
  - Vibrant yellow accents
  - Cyan highlights
  - White text for contrast

- **Typography**: 
  - League Spartan (primary)
  - Poppins (headings)

- **Responsive**: 
  - Works on desktop and mobile devices
  - Flexible container sizing

## 🔧 Key Functions

### `handleSlider()`
Updates password length display and slider visual feedback

### `generateUpperCase()`
Generates random uppercase letter (A-Z)

### `generateLowerCase()`
Generates random lowercase letter (a-z)

### `generateRandomNumber()`
Generates random number (0-9)

### `generateSymbol()`
Generates random symbol from predefined set

### `shufflePassword()`
Shuffles password using Fisher-Yates algorithm for true randomness

### `calcStrength()`
Calculates password strength based on:
- Character variety
- Password length
- Complexity factors

### `copyContent()`
Copies password to clipboard using Clipboard API

## 🐛 Error Handling

- Validates at least one checkbox is selected before generation
- Automatically adjusts password length if less than selected character types
- Handles clipboard API errors gracefully
- Shows "Failed" message if copy operation fails

## 🚀 Future Enhancements

- [ ] Save password history
- [ ] Export passwords to file
- [ ] Password strength meter with detailed breakdown
- [ ] Dark/Light theme toggle
- [ ] Password patterns (pronounceable, memorable)
- [ ] Multiple password generation at once
- [ ] Password expiration date feature

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Manish G**
- GitHub: [@manishg1808](https://github.com/manishg1808)
- Project Link: [https://github.com/manishg1808/password-Generator](https://github.com/manishg1808/password-Generator)

## 🙏 Acknowledgments

- Google Fonts for beautiful typography
- Fisher-Yates shuffle algorithm for password randomization
- Modern web APIs (Clipboard API) for enhanced functionality

---

⭐ If you found this project helpful, please give it a star on GitHub!

