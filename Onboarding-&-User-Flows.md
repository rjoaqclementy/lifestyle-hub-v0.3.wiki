# Onboarding & User Flows

This section details the **streamlined yet stylish onboarding process** for Lifestyle Hub. We aim to collect minimal, crucial data—**username** and **email**—while guiding new users through a short **profile setup wizard**, brand-aligned visuals, and interest selection. By integrating **multi-step cards** and **friendly micro-copy**, we keep friction low and user engagement high.

---

## 1. Overview

**Goal**: Deliver a **fast**, **engaging** onboarding that reflects our brand’s emphasis on:
- **Authenticity** (genuine user data, real personal details),
- **Local empowerment** (city-based suggestions),
- **Holistic well-being** (connect them to relevant Hubs).

**Key Objectives**:
1. **Minimal Sign-Up**: Limit required fields to username + email (plus password or social login).  
2. **Short Post-Sign-Up Wizard**: Force essential data like name, city, but keep additional details optional.  
3. **Interest Selection**: Show relevant Hubs (Soccer, Volleyball, Tennis, Surf, Running) for immediate personalization.  
4. **Visually Appealing**: Leverage our brand color (purple), friendly micro-copy, and multi-step card design for clarity and style.

---

## 2. Multi-Step Wizard Flow

### 2.1 Step 1: Basic Account Creation

1. **Welcome Screen**  
   - Brand tagline (e.g., “Connect & Live Better”), plus the vibrant purple logo.  
   - A single **CTA**: “Create Account” or “Sign Up.”

2. **Sign-Up Fields** *(1–2 screens)*  
   - **Username** (required): Short, unique handle.  
   - **Email** (required): For account security, possibly password reset.  
   - **Password** or Social Login  
     - If social login is used, skip password. If you want phone for verification, mention “Add phone” as optional later.  
   - **Inline Validation**: Red note if username is taken or email is invalid.  
   - **Progress Bar**: Indicate “Step 1 of X,” so user knows how many steps remain.

3. **(Optional) Email Verification**  
   - If crucial for security, prompt them to verify immediately; otherwise, let them proceed to next step.

**Rationale**: Keep it under 1 minute, letting them quickly secure an account.

---

### 2.2 Step 2: Quick Profile Setup

After sign-up, display a **“Set Up Your Profile”** card-based wizard. This ensures essential personal info is gathered without burying it in the initial sign-up.

1. **Name (Required)**  
   - e.g., “We’d love to greet you by name. Please enter your first and last name.”  
2. **City/Location (Required)**  
   - “Help us show local events. If you skip OS-level location, please type your city.”  
3. **Profile Picture & Bio (Optional)**  
   - “Add a photo so friends can recognize you,” “Tell others a bit about yourself.”  
   - Skip button if user is in a hurry.

4. **Optional Fields** (Gender, Birthdate, Phone, etc.)  
   - If these are not MVP-critical, place them under a collapsible “Add more details?” sub-step.  
   - Micro-copy: “Completing extra fields can enhance your event suggestions.”

5. **Confirmation**  
   - “Profile setup complete! Next, pick your interests.”

**Design Tips**:
- Use **card-based** slides, each with 1–2 fields max.  
- Keep brand visuals: purple accent for headings, subtle arc or wave pattern in the background.

---

### 2.3 Step 3: Interest (Hub) Selection

1. **Hubs Overview**  
   - Show 4–5 main Hubs in a tile or card layout: Soccer, Volleyball, Tennis, Surf, Running.  
   - Quick brand arc or wave design frames each tile.

2. **User Choice**  
   - Toggle up to 5 Hubs or “None / Skip.”  
   - If user picks “Surf” and “Running,” you can tailor their feed to those.

3. **Short Explanation**  
   - “Choosing Hubs personalizes your feed; you can add/change later in Profile & Settings.”

---

### 2.4 Step 4: Optional Onboarding Tour

1. **Final “Great, You’re In!” Screen**  
   - Summarize user’s chosen city and selected Hubs.  
   - Offer a **short tutorial**: “Want a quick tour on how to create an event or join a group?”  
   - Or **Skip** to the feed if they prefer.

2. **Lightweight Tour** (if user opts in)  
   - Modal pop-ups or short animations highlighting:  
     - **Feed**: “Discover events here.”  
     - **Profile**: “Update advanced details anytime.”  
     - **Chat**: “Coordinate with friends, no friction.”

---

### 2.5 Landing in Home/Feed

- Show the user a **dynamic feed** with local events from the chosen Hubs.  
- Prompt them with a **nudge**: “Create or join your first activity!”  
- If not set a photo, remind them via a “Complete Profile” bar or small card at the top.

---

## 3. Design & Brand Alignment

1. **Color & Typography**  
   - Use the **vibrant purple** for CTA buttons, progress bars, or headings.  
   - Headings in a bold, friendly sans-serif (e.g., Poppins), body text in a clean fallback (Open Sans).

2. **Visual Motifs**  
   - Subtle arc or wave patterns referencing the logo’s arcs can appear behind form cards or as a header shape.  
   - Keep the background mostly white or light gray for clarity, with purple accents to highlight key steps.

3. **Animations & Micro-Interactions**  
   - On next-step transitions, a slight horizontal **slide** or fade.  
   - Button press: a small ripple in purple.  
   - If user sets location manually, show a micro pin drop animation.

4. **Friendly Copy**  
   - “Hey [username]! Let’s set up your profile so we can introduce you to awesome local events.”  
   - “Add a quick photo, or skip if you’d rather do it later!”

---

## 4. Edge Cases & Flow Details

1. **Skipping City**  
   - If user refuses OS location and won’t pick a city, show a fallback feed with broader or random events.  
   - They can update city later in [User Profile & Settings](User-Profile-&-Settings).

2. **Email Verification**  
   - If you do require a verification link, keep the user in a waiting state or let them proceed but limit certain features until verified.

3. **Returning Users Who Didn’t Finish**  
   - If sign-up was done but user closed the app before the Profile Wizard, store partial data and resume them on the next launch.

4. **No Hubs Chosen**  
   - Default feed might show a variety of events or a prompt: “Add an interest in [Profile & Settings] or explore a recommended Hub!”

---

## 5. Metrics & Success Indicators

- **Onboarding Completion Rate**: Aim for 70–80% completing the wizard.  
- **Time to Complete**: Under 2–3 minutes for everything if user doesn’t skip.  
- **Profile Photo Adoption**: Track how many upload a photo at onboarding vs. later.  
- **Abandonment Points**: Identify if user drop-off occurs at “Profile Setup” or “Interest Selection,” then refine design or micro-copy.

---

## 6. Next Steps & References

- **User Profile & Settings**: For advanced fields, parental controls, or skill levels, see [User Profile & Settings](User-Profile-&-Settings).  
- **Lifestyle Dashboard & Personal Tools**: If included in MVP, see how new user data flows into personal goals or schedules.  
- **Brand Identity & Guidelines**: For color usage, typography, arc motifs, etc.

---

## 7. Conclusion

This **updated Onboarding & User Flows** doc ensures your sign-up process is **short and sweet**—username + email to get started—then a **forced quick wizard** for name, city, and optional photo. **Interest selection** tailors their feed from day one, while a **mini tour** or skip option respects user time. Combined with a **vibrant** brand color (purple), **friendly copy**, and **smooth card-based transitions**, you deliver a user experience that’s both **modern** and **personable**—fully aligned with Lifestyle Hub’s mission to help people **live, connect, and thrive** in real-world communities.
