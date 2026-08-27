# ⚡ Muktai Power Solutions — Automated BOQ Generator

An AI-powered **Bill of Quantities (BOQ) Generator** designed for electrical, civil, solar, substation, industrial wiring, and combined construction projects.

The application allows users to enter project details and generate a structured, itemized BOQ with quantities, unit rates, category-wise costs, contingency, GST, and a grand total using an AI model through **OpenRouter**.

---

## ✨ Features

### 🤖 AI-Powered BOQ Generation

Generate detailed BOQs based on project-specific information such as:

- Project name
- Client name
- Project type
- Building usage
- Work location
- Total area
- Number of floors
- Work scope
- Estimated start date
- Special requirements

The AI is instructed to return structured JSON containing itemized BOQ data and project cost summaries. 
### 🏗️ Multiple Project Types

Supported project categories include:

- Electrical Installation
- Civil Construction
- Substation Work
- Solar Installation
- Industrial Wiring
- Combined Electrical + Civil

### 📋 Detailed BOQ Output

Generated BOQs contain:

| Field | Description |
|---|---|
| Sl. No. | Item sequence number |
| Description | Description of work |
| Unit | Measurement unit |
| Quantity | Required quantity |
| Rate | Rate per unit in INR |
| Amount | Calculated item amount |
| Category | Civil / Electrical / Safety |

The application also calculates:

- Civil Works Total
- Electrical Works Total
- Subtotal
- 5% Contingency
- 18% GST
- Grand Total



### 📝 BOQ Editing

After generation, users can:

- Edit work descriptions
- Modify units
- Change quantities
- Change rates
- Recalculate amounts
- Change item categories
- Delete rows
- Add new BOQ rows

Changes are synchronized back into the BOQ data and category totals are recalculated.

### 📄 PDF Export

Generated BOQs use a professional letterhead-style layout and can be printed/downloaded as PDF directly from the browser.

The generated document includes:

- Company information
- Client information
- BOQ reference number
- Project details
- Itemized BOQ
- Cost summary
- Scope of work
- Special requirements
- Terms & conditions
- Signature section



### 💾 Save BOQs Locally

Generated BOQs can be saved and accessed later through the **Saved BOQs** section.

The application uses browser `localStorage` for storing saved BOQs and API settings, so no database is required for the current version.

### 📑 Quick Start Templates

The application includes ready-to-use templates for common projects:

- Residential Wiring
- Commercial Substation
- Industrial Wiring
- Solar Rooftop
- Civil + Electrical Combo
- Site Security Package

Templates automatically prefill relevant project parameters and work scopes.

---

## 🛠️ Technology Stack

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**
- **OpenRouter API**
- **AI language models**
- **Browser LocalStorage**
- **Tabler Icons**
- **Google Fonts — Inter**

No frontend framework or build system is required.

---

## 📁 Project Structure

The current project is intentionally lightweight:

```text
automated-boq-generator/
│
├── Automated BOQ generator.html
└── README.md
```

The application is contained in a single HTML file with its CSS and JavaScript included directly in the document.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/automated-boq-generator.git
```

### 2. Open the application

Open:

```text
Automated BOQ generator.html
```

in a modern web browser.

No Node.js, npm, or build process is required.

---

## 🔑 API Configuration

The application uses the **OpenRouter API** to communicate with AI models.

1. Create an OpenRouter account.
2. Generate an API key.
3. Open the application.
4. Go to **Settings → API Key**.
5. Enter your OpenRouter API key.
6. Select an available model.
7. Save the settings.

The API key is stored locally in the browser using `localStorage`.

> **Security note:** Because this is a client-side application, the API key is used directly from the browser. Do not use this architecture for production applications where API credentials must remain private. A backend proxy/server-side API integration is recommended for production.

---

## 🔄 How It Works

```text
┌──────────────────────┐
│   Enter Project Data │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Select Work Scope    │
│ / Use Template       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Build AI Prompt      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ OpenRouter API       │
│ AI Model             │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Structured JSON BOQ  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Review / Edit BOQ    │
└──────────┬───────────┘
           │
      ┌────┴─────┐
      ▼          ▼
   Save BOQ    PDF Export
```

---

## 💰 Cost Calculation

The AI-generated BOQ follows a structured cost model:

```text
Civil Works
     +
Electrical / Safety Works
     ↓
   Subtotal
     ↓
+ 5% Contingency
     ↓
+ 18% GST
     ↓
Grand Total
```

Individual BOQ amounts are calculated using:

```text
Amount = Quantity × Rate per Unit
```

The application also recalculates totals when users edit the BOQ. 
---

## 🎯 Use Cases

This tool can be useful for:

- Electrical contractors
- Civil contractors
- Quantity surveyors
- Estimation engineers
- Construction companies
- Solar installation companies
- Industrial project teams
- Electrical consultants
- Preliminary project estimation
- Client quotation preparation

---

## ⚠️ Important Disclaimer

AI-generated BOQs are intended to assist with **preliminary estimation and planning**.

Quantities, rates, taxes, specifications, and project requirements should be reviewed and validated by a qualified engineer, quantity surveyor, estimator, or project professional before being used for:

- Final quotations
- Purchase orders
- Contracts
- Tender submissions
- Construction execution
- Statutory submissions

Market prices can change, and actual quantities depend on drawings, specifications, site conditions, and final scope.

---

## 🔐 Privacy

The current application does not require a separate database.

Saved BOQs and API configuration are stored locally in the user's browser using `localStorage`.

---

## 🌱 Future Improvements

Potential improvements for future versions include:

- [ ] Backend API integration
- [ ] Secure server-side API key handling
- [ ] User authentication
- [ ] Cloud BOQ storage
- [ ] Excel export
- [ ] CSV export
- [ ] BOQ import
- [ ] Custom company branding
- [ ] Custom GST configuration
- [ ] Custom contingency percentage
- [ ] Rate database management
- [ ] Material database
- [ ] Vendor/supplier management
- [ ] Multiple quotation formats
- [ ] Project dashboard
- [ ] BOQ version history
- [ ] Multi-user collaboration
- [ ] Advanced quantity calculation from drawings
- [ ] Regional/local market rate databases

---

## 👨‍💻 Development

This project is currently implemented as a standalone HTML application.

To modify the UI or functionality, edit:

```text
Automated BOQ generator.html
```

The main JavaScript sections include:

```text
Settings
Form Collection
AI Prompt Generation
OpenRouter API Call
BOQ Generation
BOQ Rendering
BOQ Editing
Save / Load
Templates
```

---

## 📜 License

Add your preferred license before publishing this repository.

For example:

```text
MIT License
```

If this project is proprietary to Muktai Power Solutions, consider using a proprietary license instead.

---

## 🏢 About

**Muktai Power Solutions**

Electrical & Civil Engineering Contractors  
Amravati, Maharashtra, India

This project was developed to simplify BOQ preparation and provide a faster starting point for project estimation.

---

⭐ If you find this project useful, consider giving the repository a star.