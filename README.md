# AI-Powered College Support Assistant

An intelligent customer support automation workflow built using n8n, OpenAI, WhatsApp API, Google Sheets, and Telegram.

This system acts as a smart college support assistant that automatically responds to student queries related to admissions, fees, hostel, scholarships, placements, complaints, refunds, and general inquiries.

---

## 🚀 Features

- AI-powered student support assistant
  
- WhatsApp automated replies
  
- Human-like conversational responses
  
- Conversation memory support
  
- Complaint and refund escalation alerts
  
- Google Sheets conversation logging
  
- Telegram notifications for important issues
  
- No-code/low-code workflow automation

---

## 🛠️ Tech Stack

- n8n
  
- OpenAI API
  
- WhatsApp API
  
- Google Sheets API
  
- Telegram Bot API

---

## 🔄 Workflow

```text
Student Message (WhatsApp)
            ↓
        Webhook Trigger
            ↓
        AI Agent (OpenAI)
            ↓
    Generate Smart Reply
            ↓
 ┌───────────────────────┐
 ↓                       ↓
WhatsApp Reply      Save in Google Sheets
                            ↓
                  Check Complaint/Refund
                            ↓
                     IF Condition
                            ↓
                Telegram Escalation Alert
```

---

## 📌 Workflow Overview

1. Receive student messages through WhatsApp webhook
   
2. Process queries using OpenAI AI Agent
   
3. Generate natural human-like responses

4. Send automated WhatsApp replies
   
5. Store conversations in Google Sheets
    
6. Detect complaint/refund-related messages
    
7. Send escalation alerts through Telegram
    
8. Maintain conversation memory for better responses

---

## ⚙️ Workflow Components

### Webhook
Receives incoming student messages from WhatsApp.

### AI Agent
Processes student queries and generates short, professional, and friendly responses using OpenAI.

### Simple Memory
Maintains previous conversation context for better interaction quality.

### WhatsApp Node
Sends automated replies directly to students.

### Google Sheets Integration
Stores student questions and AI responses for tracking and analysis.

### IF Condition
Detects complaint or refund-related messages.

### Telegram Notification
Sends escalation alerts for complaints and refund issues.

---

## 📧 Example Use Cases

- Admission inquiries
  
- Fee-related questions
  
- Hostel support
  
- Scholarship information
  
- Placement support
  
- Complaint handling
  
- Refund tracking
  
- General college inquiries

---

## 📈 Learning Outcomes

Through this project, I gained hands-on experience in:

- AI-powered workflow automation
  
- Conversational AI systems
  
- API integrations
  
- WhatsApp automation
  
- Real-time notifications
  
- Memory-based chatbot systems
  
- Business process automation using n8n

---

## 🔮 Future Improvements

- Multi-language support
  
- Student dashboard integration
  
- Voice message support
  
- Sentiment analysis
  
- CRM integration
  
- Admin analytics dashboard


---
