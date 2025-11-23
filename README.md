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
- [UI Design & Structure](#-ui-design--structure)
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

## 🎨 UI Design & Structure

### UI Component Hierarchy

```mermaid
graph TD
    A[Body - Full Viewport] --> B[Background Image - Fixed]
    A --> C[Container - Centered Flex]
    
    C --> D[H1 - Title with Lock Emoji]
    C --> E[Display Container]
    C --> F[Input Container]
    
    E --> G[Password Display Input]
    E --> H[Copy Button with Tooltip]
    
    F --> I[Length Container]
    F --> J[Range Slider]
    F --> K[Checkbox Group]
    F --> L[Strength Container]
    F --> M[Button Container]
    
    I --> I1[Length Label]
    I --> I2[Length Number Display]
    
    K --> K1[Uppercase Checkbox]
    K --> K2[Lowercase Checkbox]
    K --> K3[Numbers Checkbox]
    K --> K4[Symbols Checkbox]
    
    L --> L1[Strength Label]
    L --> L2[Strength Indicator Circle]
    
    M --> M1[Generate Button]
    M --> M2[Reset Button]
    
    style A fill:#1a0a2e
    style C fill:#17062a
    style E fill:#17062a,stroke:#7c3aed
    style F fill:#17062a,stroke:#7c3aed
```

### CSS Architecture Flow

```mermaid
flowchart LR
    A[Global Reset] --> B[CSS Variables]
    B --> C[Body Styling]
    C --> D[Container Layout]
    D --> E[Component Styling]
    E --> F[Interactive Elements]
    F --> G[Animations & Transitions]
    G --> H[Responsive Media Queries]
    
    B --> B1[Color Palette]
    B --> B2[Typography]
    
    E --> E1[Display Container]
    E --> E2[Input Container]
    E --> E3[Buttons]
    E --> E4[Form Elements]
    
    F --> F1[Hover States]
    F --> F2[Active States]
    F --> F3[Focus States]
    
    G --> G1[Button Transitions]
    G --> G2[Tooltip Animations]
    G --> G3[Slider Animations]
```

### Layout Structure

```mermaid
graph TB
    subgraph "Viewport Layer"
        A[Body: 100vw x 100vh]
        A --> B[Background: Fixed Image Cover]
    end
    
    subgraph "Layout Layer"
        C[Container: 50% width, max 450px]
        C --> D[Flexbox: Column, Center]
    end
    
    subgraph "Content Layer"
        D --> E[Title: H1 with Emoji]
        D --> F[Display Container: Glassmorphism]
        D --> G[Input Container: Glassmorphism]
    end
    
    subgraph "Display Container"
        F --> F1[Input Field: Transparent BG]
        F --> F2[Copy Button: Absolute Positioned]
        F --> F3[Tooltip: Hidden by Default]
    end
    
    subgraph "Input Container"
        G --> G1[Length Section: Flex Row]
        G --> G2[Slider: Range Input]
        G --> G3[Checkboxes: Vertical Stack]
        G --> G4[Strength Section: Flex Row]
        G --> G5[Buttons: Flex Row with Gap]
    end
    
    style A fill:#1a0a2e
    style C fill:#17062a80
    style F fill:#17062a80,stroke:#7c3aed
    style G fill:#17062a80,stroke:#7c3aed
```

### Styling Approach

```mermaid
flowchart TD
    A[Design System] --> B[Color Variables]
    A --> C[Typography]
    A --> D[Spacing]
    A --> E[Effects]
    
    B --> B1[Dark Violet: #17062a]
    B --> B2[Light Violet: #7c3aed]
    B --> B3[Yellow: #fbbf24]
    B --> B4[White: #ffffff]
    
    C --> C1[League Spartan: Body]
    C --> C2[Poppins: Headings]
    
    D --> D1[Rem Units: Scalable]
    D --> D2[Consistent Padding]
    D --> D3[Flexbox Gaps]
    
    E --> E1[Backdrop Filter: Blur]
    E --> E2[Box Shadow: Depth]
    E --> E3[Border Bottom: 3D Effect]
    E --> E4[Transitions: Smooth]
    
    style A fill:#7c3aed
    style B fill:#fbbf24
    style C fill:#fbbf24
    style D fill:#fbbf24
    style E fill:#fbbf24
```

### UI Building Process

```mermaid
sequenceDiagram
    participant Designer
    participant HTML
    participant CSS
    participant JS
    participant Browser
    
    Designer->>HTML: Create Semantic Structure
    HTML->>CSS: Link Stylesheet
    CSS->>CSS: Define CSS Variables
    CSS->>CSS: Global Reset & Base Styles
    CSS->>CSS: Container Layout (Flexbox)
    CSS->>CSS: Component Styling
    CSS->>CSS: Glassmorphism Effects
    CSS->>CSS: Interactive States
    CSS->>CSS: Animations & Transitions
    HTML->>JS: Link Script File
    JS->>Browser: Query DOM Elements
    JS->>Browser: Add Event Listeners
    Browser->>CSS: Apply Dynamic Styles
    Browser->>Browser: Render Final UI
```

### Component Styling Details

#### 1. **Display Container (Glassmorphism)**
```css
- Background: rgba(23, 6, 42, 0.5) - Semi-transparent
- Backdrop Filter: blur(10px) - Glass effect
- Border Radius: 1rem - Rounded corners
- Border Bottom: 0.35rem solid - 3D depth effect
```

#### 2. **Input Container**
```css
- Same glassmorphism as display
- Padding: 2rem - Spacious layout
- Flexbox: Column layout for vertical stacking
```

#### 3. **Buttons**
```css
Generate Button:
- Background: Vibrant violet (#7c3aed)
- Border Bottom: Yellow accent (3D effect)
- Hover: Darker violet transition
- Flex: 1 (takes available space)

Reset Button:
- Background: Light violet
- Fixed width with padding
- Hover: Scale transform
```

#### 4. **Range Slider**
```css
- Custom styling with webkit
- Dynamic background-size based on value
- Smooth thumb design
- Color: Yellow accent
```

#### 5. **Checkboxes**
```css
- Custom styled checkboxes
- Hover effects
- Smooth transitions
- Label spacing and typography
```

#### 6. **Strength Indicator**
```css
- Circular indicator (1.5rem)
- Dynamic background color
- Box shadow with color glow
- Colors: Grey (default), Red (weak), Yellow (medium), Green (strong)
```

### Responsive Design Flow

```mermaid
flowchart TD
    A[Viewport Detection] --> B{Screen Size}
    
    B -->|Desktop > 768px| C[Full Layout]
    B -->|Tablet 481-768px| D[Adjusted Layout]
    B -->|Mobile < 480px| E[Mobile Layout]
    
    C --> C1[Container: 50% width]
    C --> C2[Max-width: 450px]
    C --> C3[Full Feature Set]
    
    D --> D1[Container: 70% width]
    D --> D2[Adjusted Font Sizes]
    D --> D3[Maintained Spacing]
    
    E --> E1[Container: 90% width]
    E --> E2[Reduced Font Sizes]
    E --> E3[Stacked Elements]
    E --> E4[Touch-friendly Buttons]
    
    style A fill:#7c3aed
    style C fill:#10b981
    style D fill:#fbbf24
    style E fill:#ef4444
```

### CSS Variable System

```mermaid
graph LR
    A[CSS Variables] --> B[Colors]
    A --> C[Typography]
    A --> D[Spacing]
    
    B --> B1[Dark Violet: --dk-violet]
    B --> B2[Light Violet: --lt-violet]
    B --> B3[Vibrant Violet: --vb-violet]
    B --> B4[Yellow: --vb-yellow]
    B --> B5[Cyan: --vb-cyan]
    B --> B6[White: --pl-white]
    
    C --> C1[Font Family: League Spartan]
    C --> C2[Font Weights: 100-900]
    
    D --> D1[Rem Units: Scalable]
    D --> D2[Consistent Ratios]
    
    style A fill:#7c3aed
    style B fill:#fbbf24
    style C fill:#10b981
    style D fill:#3b82f6
```

### Visual Effects Implementation

```mermaid
flowchart TD
    A[Visual Effects] --> B[Glassmorphism]
    A --> C[3D Depth]
    A --> D[Animations]
    A --> E[Transitions]
    
    B --> B1[Backdrop Filter: blur]
    B --> B2[Semi-transparent BG]
    B --> B3[Layered Containers]
    
    C --> C1[Border Bottom: Thick]
    C --> C2[Box Shadow: Glow]
    C --> C3[Color Accents]
    
    D --> D1[Tooltip: Fade In/Out]
    D --> D2[Button: Scale on Hover]
    D --> D3[Slider: Smooth Fill]
    
    E --> E1[All: 0.2s ease-in-out]
    E --> E2[Color Transitions]
    E --> E3[Transform Transitions]
    
    style A fill:#7c3aed
    style B fill:#fbbf24
    style C fill:#10b981
    style D fill:#3b82f6
    style E fill:#ef4444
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

