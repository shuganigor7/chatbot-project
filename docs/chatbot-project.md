# AI Website Chatbot — Project Documentation

## 1. What is this project

An AI chatbot embedded on any website as a widget (popup window in the corner).
A visitor types a question → the bot answers automatically using AI.

**Project goal:** portfolio for Upwork, demonstrating n8n + AI integration skills.

---

## 2. Target clients (on Upwork)

- Small businesses in Europe and USA (restaurants, salons, lawyers, clinics, agencies)
- Who needs it: answer client questions 24/7 without a live operator
- Problem we solve: the owner wastes time answering the same questions → the bot answers instead

---

## 3. Tech stack

| Tool | Role |
|---|---|
| **n8n** | Automation brain — receives messages, processes, responds |
| **Typebot** | Chat widget on the website — beautiful interface, one line of code to embed |
| **Google Gemini 1.5 Flash** | AI model — generates answers (free tier, most generous limits) |
| **Google Sheets** | Stores contact form submissions |
| **Netlify** | Hosting for the demo page with the widget |

---

## 4. Architecture — how everything connects

```
Website visitor
      ↓
  Typebot widget (on the website)
      ↓
  n8n Webhook (receives the message)
      ↓
  Google Gemini 1.5 Flash (generates the answer using system prompt + FAQ)
      ↓
  n8n sends the answer back
      ↓
  Typebot shows the answer to the visitor

  If bot doesn't know the answer:
      ↓
  Typebot shows contact form (name, email, message)
      ↓
  n8n saves submission to Google Sheets
      ↓
  Visitor sees: "Thank you, we'll be in touch!"
```

---

## 5. User scenario (how it looks)

1. Visitor opens the website, sees a chat icon in the bottom-right corner
2. Clicks → chat window opens
3. Bot greets: *"Hi! How can I help you today?"*
4. Visitor types a question (e.g. *"What are your opening hours?"*)
5. Bot responds within 2-3 seconds
6. If the bot doesn't know → offers to fill in a contact form

---

## 6. Bot behaviour rules

- Responds **in English only**
- Answers questions **exclusively based on the provided FAQ text** — does not invent or guess
- If the question is outside the FAQ → responds: *"I'm not sure about that. Please fill out our contact form and we'll get back to you shortly."* and shows the contact form
- Maintains conversation context (remembers what was written earlier in the chat)

---

## 7. Functionality

- [x] Answers FAQ questions about the business
- [x] Understands natural language (visitor doesn't need to type exactly)
- [x] Keeps conversation context
- [x] If unknown question → offers contact form
- [x] Saves contact details (name, email, message) to Google Sheets
- [ ] Notifies the owner when a contact is submitted *(optional, later)*

---

## 8. Demo scenario

We build the demo for a **fictional business**.

**Option A:** Law firm (popular in USA/Europe)
- FAQ: services, pricing, how to book a consultation, working hours

**Option B:** Dental clinic / medical clinic
- FAQ: services, appointment booking, insurance

**Option C:** Digital agency (close to our niche)
- FAQ: services, pricing, timelines, how to get started

> ❓ Choose demo scenario with Igor

---

## 9. How the demo page looks

- Simple one-page website (HTML + CSS) hosted on Netlify
- Name and logo of the fictional business
- A few text blocks (about the company, services)
- Typebot chat widget in the bottom-right corner
- Everything in English

---

## 10. How to deliver to a client

**Option A — Build at the client's place:**
- Client gives access to their n8n
- We build the workflow there
- Client pastes the widget on their website (one line of code)

**Option B — Export:**
- Export n8n workflow as JSON
- Client imports it into their n8n
- We plug in their API keys

---

## 11. Accounts needed before starting

- [ ] **Typebot** — register free account at typebot.io
- [ ] **Google AI Studio** — get free Gemini 1.5 Flash API key at aistudio.google.com
- [ ] **Google Sheets** — create a sheet for contact form submissions (Google account needed)
- [x] **Netlify** — already have from BudgetHero project

---

## 12. System prompt structure

The system prompt lives inside n8n and is sent to Gemini with every message.

```
You are a helpful assistant for [COMPANY NAME].
You only answer questions based on the information provided below.
If the question is not covered, respond with:
"I'm not sure about that. Please fill out our contact form and we'll get back to you shortly."

--- COMPANY FAQ ---
[FAQ TEXT GOES HERE]
--- END FAQ ---

Always respond in English. Be friendly and professional.
```

---

## 13. Development steps

- [ ] 1. Create fictional company (name, industry, story, services)
- [ ] 2. Write FAQ for that company (10-15 questions and answers)
- [ ] 3. Write system prompt using company info + FAQ
- [ ] 4. Register Typebot account
- [ ] 5. Get Gemini 1.5 Flash API key (aistudio.google.com)
- [ ] 6. Create Google Sheet for contact form submissions
- [ ] 7. Create the chat widget + contact form in Typebot
- [ ] 8. Create n8n workflow (webhook → Gemini → response / contact form → Google Sheets)
- [ ] 9. Connect Typebot to n8n
- [ ] 10. Build demo page on Netlify
- [ ] 11. Test everything end-to-end
- [ ] 12. Record demo video for portfolio
