# Feed & Navigation: Detailed Specs

This page dives deep into **how** users discover and interact with content from the moment they open the app or website. We separate the **Phase 1A (two-week MVP)** scope—focusing on quick access to events/activities—and **Phase 2+** expansions that introduce richer social content (highlights, social posts, advanced filtering).

---

## 1. Overview

**Purpose**:  
- Provide a **clear**, **intuitive** structure so users can find, create, or manage events fast—driving real-world engagement.
- In the **two-week MVP**, keep the UI minimal: possibly a “Home” screen or “Dashboard” as the main tab with upcoming events, plus an “Explore” or “Map” for more searching.
- For **future expansions (Phase 2+)**, we plan advanced feed content (e.g., highlights, user posts, ephemeral stories).

---

## 2. Phase 1A (Two-Week MVP) – Minimal Navigation

### 2.1 Main Tabs (MVP)

We recommend **3–4** tabs for immediate simplicity:

1. **Home** (or “Dashboard”) *(Default Screen)*  
   - Shows the user’s upcoming events or a simple prompt if none.  
   - Possibly also a short list of recommended or local events near them.  
2. **Explore** (Activities/Events)  
   - A basic list or map-based approach for broader discovery.  
   - Minimal searching/filtering (e.g., date, location, interest if time permits).  
3. **Chat** (Optional in 2-week MVP)  
   - If time allows, in-app messaging for event coordination. Otherwise, skip or do a bridging approach to WhatsApp.  
4. **Profile**  
   - Personal settings, upcoming events, maybe a link to advanced preferences (if time permits).

*(Adjust exact tabs as needed for your MVP: if you can’t implement chat now, you can do 3 tabs—Home, Explore, Profile. Or if location-based synergy is critical, consider a “Map” tab instead of “Explore.”)*

### 2.2 Minimal “Feed” Concept for MVP

- **Home** screen is effectively your “feed,” but instead of multi-content cards (events, highlights, user posts), it might just show:

  1. **User’s upcoming events**  
  2. **Small row** of recommended or local events (if user has location or interest data)  
  3. A “Create Event” or “Explore More” button

- **No large social feed** with highlight cards or announcements in the 2-week MVP, to avoid an empty feed problem and keep dev overhead low.

### 2.3 Quick Access to Creation

- **Floating Action Button (FAB)** or a “+” in the bottom nav or top bar:
  - “Create Activity” or “Create Event”  
  - Ensures consistent creation access from the Home or Explore screens.

---

## 3. Phase 2+ – Advanced Feed & Multi-Tab Expansion

### 3.1 Rich Social Feed

When user adoption grows:

1. **Activity Card (Lite)**  
   - Title, short description, date/time snippet.  
   - “View” link leads to detail page.  
2. **Event Card (Lite)**  
   - For multi-session or ticketed events, show small icons or labels.  
3. **Highlight Card**  
   - Photos/videos from completed activities, “like/comment/share.”  
4. **Announcement Card** (community/hub updates)  
   - Display pinned messages or big announcements.

**Sorting & Personalization**:
- **User interests** + location factor = feed ordering
- Future possibility of **sponsored** items at intervals

### 3.2 Optional “Social Posts”

If you want a more standard social network approach, you can let users post text/images referencing an event or location. Keep them visually distinct with a label “User Post.”

### 3.3 Explore & Activities Page (Enhanced)

- **Filters**: date, location radius, interest category.  
- **Sorting**: soonest start time, popularity, or distance.  
- Possibly add advanced toggles (like “Free vs. Paid,” “Beginner vs. Intermediate”).

---

## 4. Detailed Mechanics & Navigation Flows

### 4.1 Infinite Scroll & Pull-to-Refresh (Phase 2+)

- For a heavier feed, implement endless scrolling.  
- Let users pull to refresh new events/highlights.

### 4.2 Card Interaction

- **Tap** a card → detail page for join/rsvp, or highlight detail for photos.  
- For multi-session events, “More Info” leads to sub-event schedules and roles.

### 4.3 Emphasizing MVP vs. Future

**Phase 1A (Two-Week MVP)**:
- **Home** screen = minimal “Upcoming events near you,” “Create event,” or “Explore.”  
- Possibly no highlight or announcement cards to avoid an empty feed.  
- A basic “Explore” tab for listing events or using a map.

**Phase 2+**:
- Introduce ephemeral stories, highlight cards, advanced feed sorting.  
- Let user “like” or “comment” on highlights.  
- Add announcements or user posts for a more social feed.

---

## 5. Branding & UI

**Phase 1A (MVP)**:
- Keep brand color usage in the nav bar or **FAB**.  
- Minimal arcs/waves in the Home screen background if time permits.  
- CTAs (buttons) in brand accent (purple). Less emphasis on social icons (like, comment) until advanced feed is added.

**Phase 2+**:
- Implement more playful wave backgrounds, dynamic feed transitions, micro-interactions on highlight cards, pinned stories row, etc.

---

## 6. Code Generation Examples

For devs using AI-driven IDE prompts:

```plaintext
"Generate a React Native 'HomeScreen' that displays the user’s upcoming events in a flat list. 
If no events, show a 'No upcoming events – create one!' message. 
Add a floating action button for 'create activity' action."
