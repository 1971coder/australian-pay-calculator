# Australian Pay Calculator - Claude Code Handover

## Project Overview
A modern, responsive Australian pay calculator web application built with vanilla HTML, CSS, and JavaScript. Calculates take-home pay using 2024-25 Australian tax brackets and Medicare levy.

## Current Stack
- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Modern CSS with gradients, grid layout, responsive design
- **Dependencies**: None (vanilla implementation)
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)

## Project Structure
```
australian-pay-calculator/
├── index.html              # Main application file
├── README.md              # Project documentation
├── .gitignore            # Git ignore rules
├── package.json          # Node.js metadata (optional)
└── assets/               # Future assets folder
    ├── css/              # CSS files (for future refactoring)
    ├── js/               # JavaScript files (for future refactoring)
    └── images/           # Images and icons
```

## Setup Instructions

### 1. Initial Project Setup
```bash
# Create project directory
mkdir australian-pay-calculator
cd australian-pay-calculator

# Initialize git repository
git init

# Create initial files
touch README.md .gitignore

# Copy the HTML content into index.html
# (Use the artifact provided earlier)
```

### 2. GitHub Repository Setup
```bash
# Create repository on GitHub first, then:
git remote add origin https://github.com/[YOUR_USERNAME]/australian-pay-calculator.git

# Initial commit
git add .
git commit -m "Initial commit: Australian pay calculator MVP"
git push -u origin main
```

### 3. VS Code Setup
```bash
# Open in VS Code
code .

# Recommended VS Code extensions:
# - Live Server (for local development)
# - Prettier (code formatting)
# - HTML CSS Support
# - JavaScript (ES6) code snippets
```

## Claude Code Integration

### Getting Started with Claude Code
```bash
# Install Claude Code (if not already installed)
# Check https://docs.anthropic.com/en/docs/claude-code for latest instructions

# Navigate to project directory
cd australian-pay-calculator

# Start Claude Code session
claude-code

# Common Claude Code commands:
# @files - Show current files
# @git - Git operations
# @web - Web development tasks
# @test - Testing operations
```

### Recommended Claude Code Workflows

#### 1. Feature Development
```
Ask Claude Code to:
- "Add superannuation calculations to the pay calculator"
- "Implement state-based payroll taxes for each Australian state"
- "Add HECS-HELP debt calculations"
- "Create a salary comparison feature"
```

#### 2. Code Quality Improvements
```
Ask Claude Code to:
- "Refactor the JavaScript into separate modules"
- "Add comprehensive error handling and validation"
- "Implement accessibility improvements (ARIA labels, keyboard navigation)"
- "Add unit tests using Jest"
```

#### 3. Deployment Preparation
```
Ask Claude Code to:
- "Set up automated deployment to Netlify/Vercel"
- "Add a build process with minification"
- "Create a PWA with service worker"
- "Add SEO meta tags and Open Graph tags"
```

## Development Roadmap

### Phase 1: Core Enhancements
- [ ] Superannuation calculation (9.5% employer contribution)
- [ ] HECS-HELP debt repayment calculations
- [ ] State-based payroll taxes
- [ ] Salary sacrifice options (pre-tax deductions)

### Phase 2: Advanced Features
- [ ] Tax offset calculations (LITO, LMITO)
- [ ] Family Tax Benefit estimations
- [ ] Centrelink payment impact calculations
- [ ] Historical tax year comparisons

### Phase 3: Technical Improvements
- [ ] TypeScript conversion
- [ ] Component-based architecture (Web Components or React)
- [ ] API integration for real-time tax rates
- [ ] Progressive Web App (PWA) features
- [ ] Dark mode toggle

### Phase 4: User Experience
- [ ] Salary progression calculator
- [ ] Export results to PDF
- [ ] Save/load calculation profiles
- [ ] Multi-language support

## File Templates

### .gitignore
```
# Dependencies
node_modules/
npm-debug.log*

# Build outputs
dist/
build/

# Environment files
.env
.env.local
.env.production

# IDE files
.vscode/settings.json
.idea/

# OS files
.DS_Store
Thumbs.db

# Logs
*.log
```

### package.json (Optional)
```json
{
  "name": "australian-pay-calculator", 
  "version": "1.0.0",
  "description": "Modern Australian pay calculator for 2024-25 tax year",
  "main": "index.html",
  "scripts": {
    "start": "python3 -m http.server 8000",
    "dev": "live-server",
    "build": "echo 'No build process needed for vanilla HTML'",
    "deploy": "surge dist"
  },
  "keywords": ["australia", "tax", "calculator", "payroll", "salary"],
  "author": "Your Name",
  "license": "MIT",
  "devDependencies": {
    "live-server": "^1.2.2"
  }
}
```

### README.md Template
```markdown
# Australian Pay Calculator

A modern, responsive web application for calculating Australian take-home pay using current tax brackets and Medicare levy.

## Features
- 2024-25 Australian tax brackets
- Medicare levy calculation
- Multiple pay frequencies
- Responsive design
- Real-time calculations

## Quick Start
1. Clone the repository
2. Open `index.html` in your browser
3. Or serve locally: `python3 -m http.server 8000`

## Live Demo
[Deploy URL will go here]

## Contributing
[Contributing guidelines]

## License
MIT
```

## Deployment Options

### 1. Netlify (Recommended)
```bash
# Option 1: Drag and drop to netlify.com/drop
# Option 2: Connect GitHub repo in Netlify dashboard
# Option 3: Netlify CLI
npm install -g netlify-cli
netlify deploy --prod --dir .
```

### 2. Vercel
```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel --prod
```

### 3. GitHub Pages
```bash
# In GitHub repo settings, enable Pages from main branch
# Access at: https://[username].github.io/australian-pay-calculator
```

## Testing Strategy

### Manual Testing Checklist
- [ ] Tax calculations for various salary ranges
- [ ] All pay frequency calculations
- [ ] Responsive design on mobile/tablet/desktop
- [ ] Cross-browser compatibility
- [ ] Accessibility with screen readers

### Future Automated Testing
```bash
# When ready to add tests:
npm install --save-dev jest jsdom
# Ask Claude Code to set up test suite
```

## Performance Considerations
- Single HTML file keeps it simple for now
- CSS and JS are inline for zero dependencies
- Future: Consider code splitting when adding features
- Future: Add service worker for offline functionality

## Security Notes
- No server-side processing required
- All calculations happen client-side
- No sensitive data storage
- Future: Add CSP headers when served from a web server

## Next Steps with Claude Code
1. Set up the GitHub repository
2. Ask Claude Code to implement the first enhancement (superannuation)
3. Use Claude Code to refactor into separate files when the project grows
4. Let Claude Code handle the testing setup when ready

## Support and Resources
- Australian Tax Office: https://www.ato.gov.au/
- Tax brackets: https://www.ato.gov.au/rates/individual-income-tax-rates/
- Medicare levy: https://www.ato.gov.au/individuals/medicare-and-private-health-insurance/medicare-levy/

---

**Ready for Claude Code!** 🚀

This project is set up to work seamlessly with Claude Code. The codebase is clean, well-structured, and ready for collaborative development. Claude Code can help you rapidly add features, improve code quality, and handle deployment tasks.