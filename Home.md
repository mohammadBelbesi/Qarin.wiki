# Welcome to the Karen wiki!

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

# **Requirements**

## **Functional Requirements**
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

## **Non-Functional Requirements**
1. The system is available 24/7 to ensure uninterrupted service.
2. The platform supports three languages: Arabic, Hebrew, and English.
3. The platform supports dark mode for user accessibility.
4. The platform is optimized for mobile devices and is user-friendly.
5. The system enforces strict data security, including OTP-based authentication.
6. The platform targets users aged 18 and above.

## System Design Specifications (SDS)
### [Use case diagram - Page 1 (1).pdf](https://github.com/user-attachments/files/18067478/Use.case.diagram.-.Page.1.1.pdf)
![Use case diagram - Page 1 (1)](https://github.com/user-attachments/assets/ed142f6d-191c-43b9-8a5a-635ec0c4f967)

# Use Case Templates

## **Login with OTP**

| **Name**             | Login with OTP                      |
|-----------------------|----------------------------------------|
| **Brief Description**| The actor logs in using a one-time password (OTP) sent to their phone. |
| **Actors**           | Client, Trader                        |
| **Preconditions**    | The actor is registered in the system with a valid phone number. |
| **Basic Flow**       | *1.* The actor opens the application.<br>*2.* The actor enters their phone number.<br>*3.* The system sends an OTP to the actor's phone.<br>*4.* The actor enters the OTP.<br>*5.* The system validates the OTP and grants access. |
| **Exception Flow**   | *3a.* If the phone number is invalid, the system displays an error message.<br>*4a.* If the OTP is incorrect or expired, the system prompts the actor to retry. |
| **Postcondition**    | The actor gains access to the application. |

---

## **Search for a Product**

| **Name**             | Search for a Product                  |
|-----------------------|----------------------------------------|
| **Brief Description**| The client searches for a product using various methods. |
| **Actors**           | Client                                |
| **Preconditions**    | The client is logged into the system. |
| **Basic Flow**       | *1.* The client opens the search page.<br>*2.* The client searches for a product using one of the following methods:<br>&nbsp;&nbsp;&nbsp;&nbsp;- Scanning a barcode.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Entering a product link.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Selecting an image from the gallery or taking a photo.<br>&nbsp;&nbsp;&nbsp;&nbsp;- Searching manually by category.<br>*3.* The system retrieves matching results or identifies the product. |
| **Exception Flow**   | *2a.* If no results are found, the system performs an automated product identification process.<br>*3a.* If a technical error occurs, the system notifies the client and suggests a retry. |
| **Postcondition**    | The client views the search results or a confirmation of the identified product. |

---

## **Notify Traders**

| **Name**             | Notify Traders                        |
|-----------------------|----------------------------------------|
| **Brief Description**| The system sends WhatsApp messages to traders when a client expresses interest in a product. |
| **Actors**           | System, Trader                        |
| **Preconditions**    | The product is identified, and traders are available in the system. |
| **Basic Flow**       | *1.* The client searches for a product.<br>*2.* If the product exists, the system sends a WhatsApp notification to relevant traders.<br>*3.* If the product does not exist, the system identifies the product and notifies traders accordingly. |
| **Exception Flow**   | *2a.* If no traders are found for the product, the system informs the client and logs the request for future follow-up. |
| **Postcondition**    | Relevant traders receive notifications about the product inquiry. |

---

## **Trader Product Entry**

| **Name**             | Trader Product Entry                  |
|-----------------------|----------------------------------------|
| **Brief Description**| Traders add products to the database by entering the product barcode and other details. |
| **Actors**           | Trader                                |
| **Preconditions**    | The trader is logged into the system. |
| **Basic Flow**       | *1.* The trader navigates to the product entry section.<br>*2.* The trader enters the product barcode and additional details.<br>*3.* The system validates the product information.<br>*4.* The product is added to the database. |
| **Exception Flow**   | *3a.* If the product information is invalid, the system prompts the trader to correct it. |
| **Postcondition**    | The product is successfully added to the database. |

---

## **Identify False Products**

| **Name**             | Identify False Products               |
|-----------------------|----------------------------------------|
| **Brief Description**| The system identifies false product entries and notifies the trader to correct them. |
| **Actors**           | System, Trader                        |
| **Preconditions**    | A product has been entered into the system. |
| **Basic Flow**       | *1.* The system validates the product entry against known data.<br>*2.* If the product is identified as false, the system sends a notification to the trader.<br>*3.* The trader corrects the product details. |
| **Exception Flow**   | *2a.* The system escalates the issue if the trader fails to correct the product. |
| **Postcondition**    | The product information in the database is accurate. |

---

## **View Profiles (Phase 2)**

| **Name**             | View Trader Profiles                  |
|-----------------------|----------------------------------------|
| **Brief Description**| Clients can view trader profiles to learn more about them and their products. |
| **Actors**           | Client, Trader                        |
| **Preconditions**    | The client is logged into the system. |
| **Basic Flow**       | *1.* The client navigates to the trader's profile.<br>*2.* The system displays the trader's profile, including bio, products, and reviews. |
| **Exception Flow**   | *1a.* If the client is not logged in, prompt them to log in before accessing profiles. |
| **Postcondition**    | The client successfully views the trader's profile. |

---

# Risk Assessments

| # | Risk Type          | Risk                                | Severity (1-3) | Probability (1-3) | Response / Prevention Program                          |
|---|--------------------|-------------------------------------|----------------|--------------------|-------------------------------------------------------|
| 1 | Technical          | OTP delivery issues                | 3              | 2                  | Use reliable SMS gateways with fallback mechanisms.  |
| 2 | Security           | Unauthorized access                | 3              | 2                  | Implement secure OTP and authentication protocols.   |
| 3 | Operational        | False product entries              | 3              | 2                  | Automated product validation and trader notifications.|
| 4 | User               | Low engagement from traders        | 2              | 3                  | Provide incentives for traders to actively participate. |
| 5 | System Compatibility | Incompatibility with devices       | 3              | 2                  | Ensure cross-platform compatibility through testing.  |
| 6 | Financial          | High SMS/WhatsApp costs            | 2              | 3                  | Optimize message frequency and explore cost-effective solutions. |
