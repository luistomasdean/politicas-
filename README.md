# Privacy Policy for 3D PrintCost & Spool Manager

**Effective Date:** November 27, 2026  
**Last Updated:** November 27, 2026  

**3D PrintCost & Spool Manager** ("the Application", "we", "us", or "our"), identified by package name `ai.naluca.printcost3d`, respects the privacy of its users ("user" or "you"). This Privacy Policy explains how we collect, use, disclose, and safeguard your information when you use our mobile application.

Please read this privacy policy carefully. If you do not agree with the terms of this privacy policy, please do not access the Application.

---

## 1. Information Collection and Storage

### A. Local Data Storage (100% On-Device)
The Application is designed with privacy at its core. All data created or entered into the Application—including:
- Project calculations, material costs, electricity rates, and retail prices
- Filament spool inventory records
- Studio/Company profile details (Business name, studio logo)
- Client invoice records and history

**is stored strictly locally on your device** using Android's secure internal database (`Room`) and private app storage (`SharedPreferences` & local files). We do not operate external cloud servers, nor do we harvest, sell, or track your personal printing calculations or business data.

### B. Device Permissions & Photo Picker
When you choose to customize your client invoices with a studio logo, the Application utilizes Android’s System Photo Picker to let you select an image file locally. 
- Selected images are copied exclusively into the Application’s private internal storage on your device.
- We do not transmit or upload your photos or gallery files to external servers.

---

## 2. Invoicing & PDF Exporting

The Application allows you to generate and share 3D printing invoices and quotes in PDF or text format. PDF generation is performed entirely on your device using Android's native drawing API (`PdfDocument`) and shared via Android's native `FileProvider`. You retain full ownership and control over all exported invoice files.

---

## 3. Third-Party Services & Google Play Services

The Application may interact with official Google Play services:
- **Google Play Billing API:** Handles secure processing of optional in-app purchases or digital licenses. Financial and payment details are processed directly and securely by Google Play. We do not store or have access to your credit card numbers or banking information.

---

## 4. Children's Privacy

The Application does not knowingly collect or solicit personal information from children under the age of 13.

---

## 5. Security of Your Information

Because all your printing, inventory, and invoice data remains stored inside your device's private app container, the security of your data relies on your device's security controls (screen lock, encryption). 

---

## 6. Contact Us

If you have questions, comments, or concerns about this Privacy Policy, please contact us at:

**Developer Email:** `luistomasdean@gmail.com`  
**Application ID:** `ai.naluca.printcost3d`
