# Australian Pay Calculator

A modern, responsive web application for calculating Australian take-home pay using current 2024-25 tax brackets and Medicare levy.

![Australian Pay Calculator](https://via.placeholder.com/800x400/667eea/ffffff?text=Australian+Pay+Calculator)

## 🚀 Features

- **2024-25 Australian Tax Brackets** - Uses the latest tax rates
- **Medicare Levy Calculation** - Includes 2% Medicare levy for applicable income levels
- **Multiple Pay Frequencies** - Calculate weekly, fortnightly, monthly, or annual pay
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Real-time Calculations** - Results update as you type
- **Clean, Modern UI** - Beautiful gradient design with smooth animations
- **No Dependencies** - Pure HTML, CSS, and JavaScript implementation

## 💰 Tax Information

### 2024-25 Tax Brackets
- **$0 - $18,200:** Tax-free threshold
- **$18,201 - $45,000:** 19% tax rate
- **$45,001 - $120,000:** 32.5% tax rate
- **$120,001 - $180,000:** 37% tax rate
- **$180,001+:** 45% tax rate

### Medicare Levy
- **2% of taxable income** for residents earning above $29,207

## 🛠️ Quick Start

### Option 1: Open Directly
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start calculating your take-home pay!

### Option 2: Local Server
```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js (if you have live-server installed)
npm install -g live-server
live-server

# Using PHP
php -S localhost:8000
```

Then open http://localhost:8000 in your browser.

## 📱 Usage

1. **Enter Your Annual Salary** - Input your gross annual salary in Australian dollars
2. **Select Pay Frequency** - Choose how often you get paid (weekly, fortnightly, monthly, or annually)
3. **View Results** - Your take-home pay breakdown will appear automatically

The calculator shows:
- Gross pay per period
- Income tax deductions
- Medicare levy
- Total deductions
- **Take-home pay** (highlighted)

## 🎯 What's Included

- Income tax calculations based on 2024-25 brackets
- Medicare levy (2% for eligible income levels)
- Responsive design for all devices
- Input validation and error handling
- Auto-calculation as you type

## 🚫 What's Not Included

This calculator provides estimates only and does not include:
- HECS-HELP debt repayments
- Superannuation contributions
- State-based payroll taxes
- Tax offsets (LITO, LMITO)
- Private health insurance rebates
- Salary sacrifice arrangements

## 🔧 Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with flexbox/grid, gradients, and animations
- **Vanilla JavaScript** - ES6+ features, no frameworks required
- **Responsive Design** - Mobile-first approach

## 📂 Project Structure

```
australian-pay-calculator/
├── index.html          # Main application file
├── README.md          # This file
├── .gitignore         # Git ignore rules
└── CLAUDE.md          # Development guide for Claude Code
```

## 🌐 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📋 Development Roadmap

### Phase 1: Core Enhancements
- [ ] Superannuation calculation (11% employer contribution)
- [ ] HECS-HELP debt repayment calculations
- [ ] State-based payroll taxes
- [ ] Salary sacrifice options

### Phase 2: Advanced Features
- [ ] Tax offset calculations (LITO, LMITO)
- [ ] Family Tax Benefit estimations
- [ ] Historical tax year comparisons
- [ ] Export results to PDF

### Phase 3: Technical Improvements
- [ ] TypeScript conversion
- [ ] PWA with offline functionality
- [ ] Dark mode toggle
- [ ] Unit testing with Jest

## ⚖️ Disclaimer

This calculator provides estimates only and should not be used for official tax calculations. Tax laws can be complex and individual circumstances vary. For accurate tax advice, please consult:

- [Australian Tax Office (ATO)](https://www.ato.gov.au/)
- A qualified tax professional or accountant

## 📞 Resources

- **Tax Rates**: [ATO Individual Income Tax Rates](https://www.ato.gov.au/rates/individual-income-tax-rates/)
- **Medicare Levy**: [ATO Medicare Levy](https://www.ato.gov.au/individuals/medicare-and-private-health-insurance/medicare-levy/)
- **Tax Calculator**: [ATO Official Calculator](https://www.ato.gov.au/calculators-and-tools/simple-tax-calculator/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Australian Tax Office for providing official tax rates and information
- Modern web standards for enabling this pure HTML/CSS/JS implementation

---

**Made with ❤️ for Australian workers**

*Last updated: August 2025 for 2024-25 tax year*