# Onboarding & User Flows

This section details the **streamlined yet stylish onboarding process** for Lifestyle Hub. We differentiate **Phase 1A (two-week MVP)**—our ultra-lean launch approach—from **future expansions**. We aim to collect minimal, crucial data—**username** and **email**—and guide new users through a short **profile setup**, brand-aligned visuals, and optional interest selection. By integrating a **multi-step wizard** and **friendly micro-copy**, we keep friction low, user engagement high, and allow quick real-world event participation.

---

## 1. Overview

**Goal**: Deliver a **fast**, **engaging** onboarding that reflects our brand’s emphasis on:
- **Authenticity** (genuine user data, real personal details),
- **Local empowerment** (city-based suggestions),
- **Holistic well-being** (connect them to relevant Hubs if they choose).

### 1.1 Phase 1A (Two-Week MVP)
- Minimal sign-up (username + email or social login).
- Quick post-sign-up wizard collecting name and city.
- **Optional**: interest selection (Soccer, Volleyball, Tennis, Surf, Running) if time allows, or skip to reduce friction.
- Users land on a **Home** screen with minimal upcoming events or “Explore” link.

### 1.2 Future Phases (Phase 2+)
- Richer onboarding flows (gender, birthdate, advanced skill levels).
- Additional or multi-step interest selection, philanthropic or family flows.
- Potential ephemeral “stories” or advanced welcome tutorial with AR/AI suggestions.

---

## 2. Multi-Step Wizard Flow

### 2.1 Step 1: Basic Account Creation

**(Phase 1A MVP)**

1. **Welcome Screen**  
   - Brand tagline (e.g., “Connect & Live Better”), plus the vibrant purple logo.  
   - A single **CTA**: “Create Account” or “Sign Up.”

2. **Sign-Up Fields** (1–2 screens)  
   - **Username** (required): short, unique handle.  
   - **Email** (required): used for account security or password recovery.  
   - **Password** or **Social Login**  
     - If social login is implemented, skip password.  
   - **Inline Validation**: Quick feedback if username is taken or email invalid.

3. **(Optional) Email Verification**  
   - If crucial, prompt user to verify. Otherwise, they can proceed but possibly with limited features until verified.

**Rationale**: Keep total sign-up under 1 minute, letting them quickly secure an account.

---

### 2.2 Step 2: Quick Profile Setup

**(Phase 1A MVP)**

After sign-up, show a short “Set Up Your Profile” wizard to get essential user data:

1. **Name (Required)**  
   - e.g., “We’d love to greet you by name! Please enter first & last name.”  
2. **City/Location (Required)**  
   - “Help us show local events. If not using device location, type your city.”  
3. **Profile Picture & Bio (Optional)**  
   - “Add a photo so friends can recognize you, or skip.”

4. **(Optional) Extra Fields** (Phase 2+)  
   - Gender, birthdate, phone, philanthropic interests, etc.  
   - For MVP, label them “Future expansion: not in 2-week build.”

5. **Confirmation**  
   - “Profile setup complete. Next, pick your interests (if you want) or jump right in!”

**Design Tips**:
- Use **card-based** slides, each with 1–2 fields max.
- Keep brand visuals: purple accent in headings, subtle wave background if time allows.

---

### 2.3 Step 3: Interest Selection

**(Phase 1A MVP)**: This can be **optional** if time is tight. Otherwise, a short tile selection:

1. **Hubs Overview**  
   - 4–5 main sports (Soccer, Volleyball, Tennis, Surf, Running).  
2. **User Choice**  
   - Let user pick or skip. 
3. **Short Explanation**  
   - “Choosing Hubs personalizes your experience.”

**(Phase 2+)**:  
- Expand to new Hubs (Yoga, Cooking, etc.), skill-level selection, or philanthropic domains.

---

### 2.4 Step 4: Optional Onboarding Tour

**(Phase 1A MVP)**  
- If time allows, show a **“Great, You’re In!”** final screen.  
- Offer a mini skip-able tour: “Here’s how to create or find events,” “Here’s your Home screen.”

**(Phase 2+)**  
- A more robust tutorial or ephemeral story-like guide if advanced brand features exist.

---

### 2.5 Landing in “Home” Screen

**(Phase 1A MVP)**  
- Show minimal upcoming events near user city or a short “No events yet, create one!” prompt.  
- Possibly a small “Explore” button for a simple list or map of events.

**(Phase 2+)**  
- Larger feed approach, social posts, ephemeral stories, advanced local highlights, etc.

---

## 3. Design & Brand Alignment

1. **Colors & Typography**  
   - Use the brand’s purple accent for main CTAs and progress bars.  
   - Headings in bold, friendly sans-serif; body text in a clean fallback.

2. **Visual Motifs**  
   - Arc or wave shapes referencing the brand’s logo.  
   - Subtle usage in wizard backgrounds or section dividers.

3. **Friendly Micro-Copy**  
   - e.g., “Hey [username]! Let’s finish setting up your account to discover local events in seconds.”

---

## 4. Edge Cases & Flow Details

1. **Skipping City**  
   - Show broad events or user must “Add city” in profile.  
2. **No Hubs Chosen**  
   - Might default to a broad feed or a “Start exploring” CTA.  
3. **Email Verification**  
   - If implemented, let them proceed but restrict certain event creation actions until verified.

---

## 5. MVP vs. Future Features

**Phase 1A (2-Week MVP)**:
- Minimal sign-up: username, email, password or social login.
- Required fields: Name, City (for local event display).
- Optional picture or bio, skip interest selection if short on dev time.
- Land on a small **Home** screen with upcoming events or “Create event” CTA.

**Phase 2+**:
- Full interest selection and skill levels, ephemeral stories in onboarding, philanthropic or advanced user data.  
- Deeper brand animations, multi-step advanced interest-based flows, family & youth flows, etc.

---

## 6. Metrics & Success Indicators

- **Onboarding Completion**: Track how many complete name/city wizard.  
- **Time to Complete**: Under ~2 minutes in MVP.  
- **Photo Adoption**: % uploading a picture.  
- **Abandon Points**: Identify steps where users drop off if any.

---

## 7. Next Steps & References

- **User Profile & Settings**: For optional fields or advanced skill data in Phase 2.  
- **Home & Navigation**: MVP: minimal “Home” tab. See [Feed & Navigation](Feed-&-Navigation) doc for further expansions.  
- **Brand Identity & Guidelines**: Ensure consistent color usage and wave patterns.

---

## 8. Conclusion

By **minimizing required fields** (username, email, city) and offering a short post-sign-up wizard, **Phase 1A** (our 2-week MVP) ensures frictionless onboarding. Users can jump into creating or joining events with minimal overhead, while **friendly brand visuals** and micro-copy keep it engaging. Future phases add deeper interest selection, ephemeral stories, philanthropic expansions, or advanced skill data—allowing Lifestyle Hub’s onboarding to evolve as the user base and platform capabilities grow.
