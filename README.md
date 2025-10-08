# Data Masking and Tokenization

## 📘 Overview
This project is a **Java-based data security application** designed to protect sensitive information such as **Personally Identifiable Information (PII)** and **financial data**.  
It applies **data masking** and **tokenization** techniques to safeguard data during analytics, testing, and transfer operations — ensuring compliance with **GDPR** and **ISO** standards.

---

## 🧠 Key Features
- 🔒 **Data Masking:** Conceals sensitive information while maintaining structural format.
- 🧩 **Tokenization:** Replaces original data with reversible, format-preserving tokens.
- 🧾 **Referential Integrity:** Ensures consistency of tokens across related datasets.
- 📊 **Secure Analytics:** Enables analysis and testing without exposing real data.
- ⚙️ **Configurable Rules:** Supports custom masking and tokenization logic per data type.

---

## 🧰 Tech Stack
- **Language:** Java  
- **Concepts Used:** Encryption, Tokenization, Data Security  
- **Tools & IDE:** IntelliJ IDEA / VS Code  
- **Version Control:** Git & GitHub

---

## 🏗️ Implementation Details
1. **Input Parsing:** Reads structured data (CSV/JSON/DB entries).  
2. **Masking Logic:** Applies rule-based masking for fields like names, emails, PAN, or card numbers.  
3. **Token Generation:** Produces unique tokens preserving original data formats.  
4. **Mapping Storage:** Maintains token-to-original data mapping securely (for reversible tokenization).  
5. **Output:** Returns masked or tokenized dataset for further safe usage.

---

## 🧪 Testing & Validation
- Verified correctness using multiple datasets with mixed data types.  
- Ensured **format-preserving** tokenization for compliance.  
- Conducted **unit testing** for all transformation modules.  

---

## 📈 Outcomes
- Reduced risk of data exposure in analytics/test environments.  
- Improved compliance with **GDPR** and **ISO 27001** security standards.  
- Simplified secure sharing and anonymization processes.

---

## 🚀 Future Enhancements
- Integration with relational databases (MySQL/PostgreSQL)
- Support for encryption-based reversible tokenization
- Web-based dashboard for secure configuration and visualization

---

## 👨‍💻 Author
**Shivam Keshav**  
📍 Bhubaneswar, Odisha, India  
📧 [shivamkeshav007@gmail.com](mailto:shivamkeshav007@gmail.com)  
🔗 [LinkedIn](https://linkedin.com/in/kexshavv) | [GitHub](https://github.com/kexshavv)

---

## 📝 License
This project is open-source and available under the **MIT License**.

---
