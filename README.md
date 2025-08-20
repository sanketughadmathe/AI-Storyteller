# AI Storyteller for Kids - REVISED Mobile PRD
**📱 Mobile App for Shipaton 2025**

---

## 📌 **Product Requirements Document (PRD)**
**Deadline:** 30 Sept 2025
**Owner:** Sanket Ughadmathe
**Target:** iOS App Store + Google Play Store
**Tech Stack:** React Native Expo, FastAPI backend, OpenAI GPT, Supabase, RevenueCat Mobile SDK

---

## 🎯 **1. Goal**
Build a **mobile-first AI storytelling app** where parents can generate personalized bedtime stories for kids (ages 3-10) in seconds. Stories feature the child as the hero, with age-appropriate themes and the ability to download as PDFs for offline reading.

**Core Value Proposition:** Transform any moment into story time with personalized tales that make every child the hero of their own adventure.

**Shipaton Requirements:**
- ✅ Published mobile app on iOS App Store (required)
- ✅ Google Play Store (stretch goal)
- ✅ RevenueCat SDK integration for in-app purchases
- ✅ Released between August 1-September 30, 2025

---

## 👦 **2. Target Audience**
- **Primary Users:** Parents (25–40 years old) of kids aged 3–10
- **Secondary Users:** Teachers, caregivers, grandparents
- **Device Focus:** Mobile-first (iPhone/Android), tablet-optimized

---

## 🔑 **3. Core Features (Mobile MVP)**

### **Must-Have Features (Phase 1 – by Sept 30)**

#### **3.1 Story Generation Engine**
- **Input:** Child's name, age (3-10), theme selection
- **Themes:** Animals, Space, Princess, Adventure, Dinosaurs, Ocean, Forest, Superhero
- **Output:** 300-500 word age-appropriate story featuring the child
- **Performance:** Sub-10 second generation time

#### **3.2 Mobile-Native Experience**
- **Onboarding:** Smooth mobile app introduction flow
- **Story Display:** Beautiful typography optimized for mobile reading
- **Touch Interactions:** Swipe, tap, pull-to-refresh
- **Offline Mode:** Previously generated stories available offline

#### **3.3 RevenueCat Monetization**
- **Free Tier:** 3 stories per day, 8 basic themes, 300-word limit
- **Premium Subscription ($2.99/month):**
  - Unlimited story generation
  - Premium themes (Educational, Fantasy+, Adventure+, STEM)
  - Longer stories (up to 800 words)
  - Advanced personalization options
  - Priority generation (faster responses)

#### **3.4 PDF Export & Sharing**
- **PDF Generation:** Beautiful, kid-friendly formatted stories
- **Download to Device:** Save to Photos/Files app
- **Sharing:** Email, AirDrop, social media sharing
- **Print-Friendly:** High-resolution formatting

#### **3.5 User Management**
- **Authentication:** Apple Sign-In, Google Sign-In
- **Multi-Child Support:** Profiles for different children
- **Story Library:** "My Stories" dashboard with search/filter
- **Cloud Sync:** Stories sync across devices

### **Nice-to-Have Features (Phase 2 – Post-Launch)**
- **Audio Narration:** Text-to-speech bedtime mode
- **Story Illustrations:** AI-generated images via DALL-E
- **Story Continuation:** "Tell me more about..." feature
- **Parent Dashboard:** Reading analytics and insights
- **Story Collections:** Themed story series

---

## 🛠 **4. Technical Architecture**

### **4.1 Mobile Frontend**
- **Framework:** React Native Expo (managed workflow)
- **Navigation:** React Navigation v6
- **State Management:** React Context + AsyncStorage
- **UI Components:** NativeBase or React Native Elements
- **Styling:** NativeWind (Tailwind for React Native)
- **Authentication:** Expo AuthSession + Supabase Auth

### **4.2 Backend Services**
- **API:** FastAPI (Python) hosted on Railway/Render
- **Database:** Supabase (PostgreSQL + real-time subscriptions)
- **AI Generation:** OpenAI GPT-4 via API
- **PDF Generation:** WeasyPrint (server-side)
- **File Storage:** Supabase Storage for PDFs

### **4.3 Third-Party Integrations**
- **Payments:** RevenueCat React Native SDK
- **Analytics:** Expo Analytics + RevenueCat analytics
- **Crash Reporting:** Expo crash reporting
- **Push Notifications:** Expo Notifications (future feature)

### **4.4 Deployment**
- **Mobile App:**
  - iOS: App Store via EAS Build
  - Android: Google Play via EAS Build
- **Backend:** Railway/Render with auto-deploy from GitHub
- **Database:** Supabase cloud hosting

---

## 🚀 **5. Development Timeline (6 Weeks)**

### **Week 1 (Aug 21–27): Mobile Foundation**
- **Day 1-2:** Expo setup, basic navigation, story generation API
- **Day 3-4:** Mobile UI components, story display screen
- **Day 5-6:** Authentication, user profiles, basic data persistence
- **Day 7:** Integration testing, staging deployment

### **Week 2 (Aug 28 – Sept 3): Monetization**
- **Day 8-9:** RevenueCat React Native SDK integration
- **Day 10-11:** Freemium gates, subscription flow, premium features
- **Day 12-13:** PDF generation, sharing, download functionality
- **Day 14:** Payment testing, conversion optimization

### **Week 3 (Sept 4-10): Polish & Features**
- **Day 15-16:** UI/UX polish, animations, loading states
- **Day 17-18:** Story library, search, advanced personalization
- **Day 19-20:** Performance optimization, offline support
- **Day 21:** Content expansion, theme variety

### **Week 4 (Sept 11-17): App Store Preparation**
- **Day 22-23:** App Store Connect setup, app metadata
- **Day 24-25:** App icons, screenshots, store descriptions
- **Day 26-27:** App Store submission, TestFlight beta
- **Day 28:** Google Play Console setup and submission

### **Week 5 (Sept 18-24): Launch & Optimization**
- **Day 29-30:** App store review response, resubmission if needed
- **Day 31-32:** Marketing campaigns, user acquisition
- **Day 33-34:** Beta feedback implementation, bug fixes
- **Day 35:** Performance monitoring, conversion optimization

### **Week 6 (Sept 25-30): Shipaton Submission**
- **Day 36-37:** Demo video creation, submission materials
- **Day 38-39:** Award category optimization, growth documentation
- **Day 40-41:** Final submission, social media announcement

---

## 📊 **6. Success Metrics**

### **6.1 App Store Metrics**
- **Downloads:** 1,000+ in first month
- **App Store Rating:** 4.5+ stars
- **App Store Ranking:** Top 20 in Education/Family categories
- **Conversion Rate:** 25%+ from store page visits

### **6.2 Engagement Metrics**
- **Stories Generated:** 100+ daily by end of month 1
- **Premium Conversion:** 5%+ free-to-paid conversion
- **Retention:**
  - Day 1: 60%+
  - Day 7: 30%+
  - Day 30: 15%+
- **PDF Downloads:** 70%+ of stories downloaded

### **6.3 Shipaton Metrics**
- **Award Categories:** Submit to 4+ categories
- **Social Media:** 500+ #BuildInPublic interactions
- **Demo Video:** 1,000+ YouTube views

---

## 📱 **7. App Store Strategy**

### **7.1 App Store Optimization (ASO)**
- **App Name:** "AI Bedtime Stories for Kids"
- **Keywords:** bedtime stories, kids stories, AI stories, personalized tales, children's books
- **Screenshots:** Show story generation, child personalization, PDF sharing
- **App Preview Video:** 30-second story creation demonstration

### **7.2 App Store Submission Timeline**
- **September 22:** iOS App Store submission
- **September 23:** Google Play Store submission
- **September 24-26:** Review response period
- **September 27:** Final approvals and go-live

### **7.3 Store Assets Required**
- **App Icons:** 1024x1024 high resolution
- **Screenshots:**
  - iPhone: 1290x2796 (iPhone 14 Pro Max)
  - Android: 1080x1920 minimum
- **App Preview Videos:** 15-30 seconds showcasing core features
- **App Description:** ASO-optimized with keywords

---

## 🎯 **8. Shipaton Award Strategy**

### **8.1 Primary Target: HAMM Award**
**"Help Apps Make Money" - Most Creative Monetization**
- **Freemium Innovation:** Story limits + theme gating + length restrictions
- **Family Value:** Multiple child profiles encourage family subscriptions
- **PDF Monetization:** Physical keepsakes drive premium subscriptions
- **Retention Strategy:** Daily story limits create habitual usage

### **8.2 Secondary Targets:**
- **Design Award:** Kid-friendly mobile UI with delightful animations
- **#BuildInPublic Award:** Daily development journey on social media
- **Build & Grow Award:** Document post-launch growth tactics
- **RevenueCat Peace Prize:** Educational themes promote learning

### **8.3 Award Submission Materials:**
- **Demo Video:** Professional 3-minute mobile app demonstration
- **Growth Story:** Document user acquisition and retention strategies
- **Technical Innovation:** Highlight mobile-first AI story generation
- **Social Impact:** Emphasize family bonding and child development

---

## ⚠️ **9. Risk Mitigation**

### **9.1 App Store Review Risks**
- **Risk:** 1-7 day review process could delay submission
- **Mitigation:** Submit by September 22 (8-day buffer)
- **Backup:** Have both iOS and Android versions ready
- **Contingency:** Web app version as fallback demonstration

### **9.2 Technical Risks**
- **Risk:** React Native complexity for solo developer
- **Mitigation:** Use Expo managed workflow, pre-built components
- **Risk:** RevenueCat mobile integration issues
- **Mitigation:** Implement basic in-app purchases first, enhance later
- **Risk:** AI API rate limits or costs
- **Mitigation:** Implement caching, set daily usage limits

### **9.3 Timeline Risks**
- **Risk:** Behind on mobile development
- **Mitigation:** Use Expo templates, focus on MVP features only
- **Risk:** App store rejection
- **Mitigation:** Follow guidelines strictly, test on TestFlight first

---

## 🎨 **10. Design Principles**

### **10.1 Mobile-First Design**
- **Touch-Friendly:** Minimum 44px touch targets
- **Readable:** Large fonts optimized for mobile screens
- **Intuitive:** Native mobile navigation patterns
- **Performant:** Optimized images and smooth animations

### **10.2 Kid-Friendly Aesthetics**
- **Colors:** Soft pastels, gender-neutral palette
- **Typography:** Rounded, friendly fonts (Comic Sans alternative)
- **Animations:** Delightful micro-interactions and celebrations
- **Accessibility:** High contrast mode, large text options

### **10.3 Parent-Focused UX**
- **Quick Setup:** Onboarding in under 2 minutes
- **Easy Navigation:** Clear information architecture
- **Trust Signals:** Privacy policy, secure payments, parental controls
- **Value Communication:** Clear premium benefits

---

## 📝 **11. Content Strategy**

### **11.1 Story Quality Assurance**
- **Age Appropriateness:** Strict content filtering by age group
- **Educational Value:** STEM themes, social skills, problem-solving
- **Cultural Sensitivity:** Inclusive characters and themes
- **Safety First:** No scary content, positive messaging only

### **11.2 Theme Development**
- **Launch Themes:** 8 basic themes tested for engagement
- **Premium Themes:** Educational focus (STEM, History, Geography)
- **Seasonal Content:** Halloween, Christmas, Summer vacation themes
- **Community Requests:** User-suggested themes for updates

---

## 📞 **12. Support & Compliance**

### **12.1 Customer Support**
- **In-App Help:** FAQ section and contact form
- **Email Support:** Response within 24 hours
- **App Store Support:** Respond to reviews professionally

### **12.2 Privacy & Safety**
- **COPPA Compliance:** Children's privacy protection
- **Data Minimization:** Collect only essential user data
- **Parental Controls:** Parents control all account settings
- **Secure Storage:** All data encrypted at rest and in transit

---

## 🎉 **13. Launch Strategy**

### **13.1 Soft Launch (Week 5)**
- **Beta Testing:** 50 families test via TestFlight
- **Feedback Integration:** Critical issues addressed quickly
- **Influencer Seeding:** Parenting bloggers get early access

### **13.2 Public Launch (Week 6)**
- **Product Hunt:** Launch day coordination
- **Social Media:** Cross-platform announcement campaign
- **Press Outreach:** Parenting publications and tech blogs
- **Community Engagement:** Parenting forums and groups

### **13.3 Post-Launch Growth**
- **App Store Features:** Apply for editorial features
- **User-Generated Content:** Encourage story sharing
- **Referral Program:** Parents invite other parents
- **Content Updates:** Weekly new themes and improvements

---

**🚀 Ready to build the future of personalized children's storytelling on mobile!**
