## 2025-10-03
**Attendance:**  
Youssef Francis 40246559  
Steven Gourgy 40213440  
Mouhamed Kairson Coundoul 40248237  
Somiya Amoroso-Colatosti 40190025  
Sonia Marrocco 40250575  
Aman 40190387  
Philippe Rebeiro 40248291  
Mohamed Gueye 40247476  
Nicolas Puertas 40226395  
Valentin Gornostaev 40211600  
Harun Slahaldin Omar 40250981  

**Absent:** –  
**Note taker:** Youssef Francis  

### Notes
- Team role/setup overview:  
  - Valentin & Steven: DB setup with authentication (backend)  
  - Somiya & Sonia: Frontend signup/login  
  - Harun: Frontend for additional screens  
  - Youssef & Mouhamed: Flow of paths + interaction diagram  
  - Nicolas & Aman: Initialize the database  
- Auth & data:  
  - Link login/sign-up to the DB  
  - Set up DB authentication  
- Basic pages to scaffold:  
  - Profile page (Alexandre)  
  - Main feed page  
  - Login / Sign up  
- Planning:  
  - Signup & login targeted to be fully functional  
  - Define coding plan for the coming week  
  - Identify issues to implement for next sprint  

### Action Items
- [ ] Stand up DB with authentication enabled  
- [ ] Implement signup & login flows end-to-end (frontend ↔ backend ↔ DB)  
- [ ] Create initial screens: Profile, Main Feed, Auth screens  
- [ ] Draft interaction diagram & user flow map  
- [ ] Open and assign GitHub issues for next week’s deliverables  


## 2025-10-08 — Meeting 2 with Jamie
**Attendance:**  
Youssef Francis 40246559  
Steven Gourgy 40213440  
Mouhamed Kairson Coundoul 40248237  
Somiya Amoroso-Colatosti 40190025  
Sonia Marrocco 40250575  
Aman Singh 40190387  
Philippe Rebeiro 40248291  
Mohamed Gueye 40247476  
Valentin Gornostaev 40211600  
Harun Slahaldin Omar 40250981  

**Absent:** –  
**Note taker:** Nicolas Puertas  

### Notes
- Visuals/branding: prefers neutral greens & blues; current yellow is acceptable  
- Scrolling: leaning toward continuous; plan to test continuous vs paginated with users  
- Core: **Categorization of mantras** is most important  
  - Categories: emotions & state of mind  
  - Tags: keywords of the mantra  
  - “What they help with”: emotions, scenarios, activities (e.g., depressed, stressed)  
- Engagement & social:  
  - Liking (keep) → rating system can be removed  
  - Separate **Like** tab from **Bookmark** tab  
  - Send mantras to others; view each other’s likes; richer in-app interaction  
- UI elements:  
  - Icon on mantras to indicate category  
  - Add a **Filter** icon; filters present on continuous page and user library  
  - State can be carried over across views  
- Onboarding/UX:  
  - Landing prompt: “How are you feeling?” to filter mantras; dismissible  
  - Not shown on every app open; user can reopen when mood changes  
  - First-open option to avoid certain subjects (trigger-warning); clarify app is not professional mental health care  
- Search & algorithm:  
  - Search completion and suggestions  
  - Search by emotion and state of mind (e.g., confidence)  
  - Tags and categories feed into the recommendation algorithm; bookmarking/liking used in ranking  

### Action Items
- [ ] Implement category & tag models (emotions, state of mind; keywords)  
- [ ] Add Filter UI (global on continuous feed & in Library)  
- [ ] Replace rating with like system; create separate Like and Bookmark tabs  
- [ ] Add category icons to mantra cards  
- [ ] Build onboarding flow: mood prompt + trigger-warning preferences  
- [ ] Implement search with autocomplete & suggestions (by emotion/state/tag)  
- [ ] Update recommendation logic to use likes, bookmarks, tags, and categories  
- [ ] Plan user test comparing continuous vs paginated scrolling 
