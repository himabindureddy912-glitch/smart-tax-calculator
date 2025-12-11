# smart-tax-calculator
It is used for tax calculation purpose . Helps the user to calculate the yearly income tax
**1. User Authentication (Firebase Auth)**
Secure Login & Register system  
Password validation and error handling  
Personalized welcome message after login  

 **2. Multilingual Support (7 Languages)**
The entire UI dynamically switches between:
English  
Hindi  
Telugu  
Tamil  
Kannada  
Malayalam  
Konkani      

**3. Smart Tax Calculations**
Supports different business types:
- **Goods / Retail → GST 12%**  
- **Services → GST 18%**  
- **Small Trader → GST 5%**

Calculates:
- GST  
- Income Tax (10% on taxable income)  
- Total Tax Payable  
- Profitability check  

**4. Tax History (Firestore Database)**
- Stores calculations per user  
- Displays the last 10 records in a side-panel  
- Delete full history  
- Export history as PDF  

**5. PDF Exporting**
Uses:
- **html2canvas**  
- **jsPDF**

Exports:
- Tax summary report  
- Full tax history report

Technologies Used

**Frontend**
- HTML5
- CSS3 (responsive design, animations)
- JavaScript (dynamic UI & calculations)

**Backend & Database**
- Firebase Authentication
- Firebase Firestore Database

**PDF Libraries**
- html2canvas
- jsPDF



