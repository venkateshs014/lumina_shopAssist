# LuminaShop AI: Your Personal Intelligent Shopping Assistant

<div align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Python-3.11+-blue" alt="Python Version">
  <img src="https://img.shields.io/badge/React-18+-informational" alt="React Version">
  <img src="https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-orange" alt="Chrome Extension">
</div>

##  Project Overview

**LuminaShop AI** is a cutting-edge Personal Shopping Assistant that leverages artificial intelligence to understand visual and text inputs, automating and personalizing the modern e-commerce experience. By analyzing images of apparel, accessories, home decor, gadgets, and more, our system identifies your tastes and suggests highly relevant complementary or similar items. 

Say goodbye to endless scrolling, and say hello to an intelligent co-pilot for your shopping journeys!

### Core Platform Features
LuminaShop AI provides an end-to-end shopping AI solution utilizing:
- **Advanced Computer Vision**: State-of-the-art vision models for understanding diverse product categories.
- **Intelligent Recommendation Engine**: Context-aware suggestions across platforms.
- **Automated Shopping Process**: A unified discovery-to-purchase workflow.
- **Cross-Platform Integration**: Seamless experience through our Web App and Chrome Browser Extension.

##  System Architecture

### **1. Multi-Modal Intelligence Engine (`ai_agent.py`)**
Powered by advanced multi-modal orchestration, LuminaShop processes both images and text natively:
- **Visual Product Analysis**: Extracts styles, specifications, and underlying aesthetics from images.
- **Brand Recognition**: Accurately detects and filters matching brands.
- **Contextual Understanding**: Maintains state and separates fashion items from electronics seamlessly.

### **2. Dynamic Search Tools (`tools.py`)**
Real-time web discovery to find the exact items you need:
- Live e-commerce data fetching to confirm pricing.
- In-stock availability checks.
- Rapid cross-platform price and trend parsing.

### **3. RESTful API Backend (`app.py`)**
A fast, robust Python backend:
- Thread-safe memory management for persistent conversations.
- Base64 encoding for swift image handling.
- Broad cross-origin resource sharing (CORS) built-in.

### **4. Modern React Frontend (`ai_agent_interface/`)**
A rich, polished graphical interface crafted for seamless user interaction:
- Drag-and-drop mechanics for simple product uploads.
- Smooth instant chat interface powered by real-time streams.
- Comprehensive Markdown rendering.
- Fully responsive, mobile-first design.

### **5. Browser Extension (`ai_agent_extension/`)**
Native browser capabilities to shop anywhere on the web:
- **Area Selection Snipping Tool**: Select exactly what caught your eye on any webpage.
- **Automatic State Sync**: Continuous persistence across different tabs.
- **Telescopic Sidebar**: Intelligent injection into the DOM without breaking host website styles.

### **6. Categorical Knowledge Base**
Our backend categorizes input intelligently:
- **Fashion**: Recommends complementary bags, shoes, and jewelry.
- **Home Decor**: Suggests matching lighting, rugs, and thematic furniture styles.
- **Gadgets**: Proposes necessary adapters, accessories, and enhancements.

## Quick Start Guide

### Prerequisites
- **Python 3.11+** 
- **Node.js 18+**
- **Google API Key**
- **Chrome / Chromium Browser** 

### 1. Backend Setup
```bash
# Clone the pristine repository
git clone https://github.com/luminashop-ai/luminashop.git
cd luminashop

# Create and activate virtual environment
python -m venv venv
# Windows: venv\\Scripts\\activate
# Mac/Linux: source venv/bin/activate

# Install requirements
pip install -r requirements.txt

# Configure Environment
echo "GOOGLE_API_KEY=your_genai_api_key_here" > .env

# Initialize backend server
python app.py
```

### 2. Frontend Web App Setup
```bash
cd ai_agent_interface

# Install dependencies
npm install

# Start local dev server
npm run dev

# For production deployment:
npm run build && npm run preview
```

### 3. Chrome Extension Integration
1. Navigate to `chrome://extensions/` in your Chrome browser.
2. Toggle **Developer mode** on in the top right.
3. Click **Load unpacked** and select the `/ai_agent_extension/dist` folder (or source folder depending on build step).
4. Pin the LuminaShop icon to your toolbar for easy access!

## Usage

1. **Web App**: Go to `http://localhost:5173`. Drop an image of a product you like, or describe what you want. The AI returns direct links to matching items.
2. **Extensions**: While browsing a blog or store, click the extension, draw a box around an item, and let LuminaShop recommend it across the web.

## Contributing
LuminaShop AI is open to contributions. Please:
- Ensure you follow PEP 8 standards for Python changes.
- Ensure ESLint passes for all React/JavaScript modifications.
- Create pull requests on dedicated feature branches `feature/description`.

## License
LuminaShop AI is distributed under the MIT License. See `LICENSE` for more information.

---
<div align="center">
  <strong> Elevate Your Shopping Intelligence with LuminaShop AI </strong>
</div>
