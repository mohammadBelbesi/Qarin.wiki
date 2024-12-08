Welcome to the Karen wiki!

## **Introduction to our Project**

### **A Brief Description of the Problem**
Efficient communication and product identification between traders, clients, and shipping companies is often challenging, leading to missed opportunities, delays, and inefficiencies. With no unified platform to streamline this process, traders struggle to showcase products effectively, and clients face difficulty finding reliable offers and accurate product information.

### **The Purpose of the Project**
Our project addresses these challenges by creating a digital platform that connects traders, clients, and shipping companies seamlessly. The platform will:

- Provide a user-friendly interface for traders and clients.
- Enable efficient product search and identification through various methods (barcode, links, images, manual selection).
- Automate notifications to traders via WhatsApp when a client shows interest in a product.
- Ensure accurate product listings and prevent false or misleading offers.
- Facilitate location-based offers to enhance the user experience.
- Incorporate onboarding wizards to provide guidance for new users.
- Introduce profiles for traders to build trust and transparency.
- Reward clients and traders for participation to encourage engagement.

The platform will roll out in **two phases**:
1. **Phase 1**: Focus on connecting traders, clients, and shipping companies and building a robust product identification system.
2. **Phase 2**: Expand functionalities to include detailed trader profiles, product specifications, and advanced filters for enhanced user experience.

---

## **Requirements**

### **Functional Requirements**
1. The user can create an account via OTP authentication.
2. The user can log into the system using a phone number and OTP.
3. The client can search for products using one of the following methods:
   - Scanning a barcode.
   - Entering a product link.
   - Selecting an image from the gallery or taking a photo.
   - Browsing categories manually.
4. The system automatically notifies traders about client interest in products via WhatsApp.
5. If a product is not in the database, the system identifies it and notifies traders.
6. Traders can add products to the database by entering product barcodes and details.
7. The system detects false product offers and notifies traders to correct them.
8. The system provides location-based offers.
9. Users can view and interact with trader profiles.
10. Users can view offers and product details.
11. Traders can maintain and update their profiles.

### **Non-Functional Requirements**
1. The system is available 24/7 to ensure uninterrupted service.
2. The platform supports three languages: Arabic, Hebrew, and English.
3. The platform supports dark mode for user accessibility.
4. The platform is optimized for mobile devices and is user-friendly.
5. The system enforces strict data security, including OTP-based authentication.
6. The platform targets users aged 18 and above.


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is an updated version of your GitHub wiki content tailored to your new project description:</p>
<hr>
<h2>Use Case Templates</h2>
<h3><strong>Use Case: Login with OTP</strong></h3>

Name | Login with OTP
-- | --
Brief Description | The actor logs in using a one-time password (OTP) sent to their phone.
Actors | Client, Trader
Preconditions | The actor is registered in the system with a valid phone number.
Basic Flow | 1. The actor opens the application.2. The actor enters their phone number.3. The system sends an OTP to the actor's phone.4. The actor enters the OTP.5. The system validates the OTP and grants access.
Exception Flow | 3a. If the phone number is invalid, the system displays an error message.4a. If the OTP is incorrect or expired, the system prompts the actor to retry.
Postcondition | The actor gains access to the application.


<p>This updated wiki structure fits the scope of your new project.</p></body></html><!--EndFragment-->
</body>
</html>


