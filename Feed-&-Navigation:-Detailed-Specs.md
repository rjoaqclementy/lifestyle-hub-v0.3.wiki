Feed & Navigation: Detailed Specs

This page dives deep into our **Feed** and **Navigation** system. It builds on the high-level approach described in our [Activity & Event Systems](Activity-&-Event-Systems) and [Onboarding & User Flows](Onboarding-&-User-Flows) pages, specifying how users discover and interact with content from the moment they open the app or website.

---

## 1. Feed Overview

### 1.1 Purpose
- **Engagement Driver**: The feed is the first screen users see and should encourage them to stay, scroll, and explore activities/events.
- **High-Level vs. Detailed Views**: The feed provides a *teaser* for events and highlights. For deeper interaction (like joining or seeing schedules), users tap through to an event/activity detail page.

### 1.2 Content Types
1. **Activity Card (Lite)**:  
   - Title, short description, time/date snippet, a small image or icon, and a "View" link.
   - No large "Join" button (to avoid clutter in the feed).
2. **Event Card (Lite)**:  
   - Similar to Activity Card but includes "Multi-Session" or "Ticketed" indicators if applicable.
   - A "View Schedule" or "More Info" link leads to the Event Details.
3. **Highlight Card**:  
   - Photos/videos from completed activities/events, with user mentions, short captions, “like/comment/share” actions.
4. **Announcement Card** (Community/Hubs):  
   - Brief text update from an admin or a pinned message about something happening in a Hub.

### 1.3 Sorting & Personalization
- **Default Sort**: Time-based + user interest. Activities/events coming soon are surfaced higher.  
- **Location Factor**: If the user has location enabled, local items appear more prominently.  
- **Sponsored** (if any): Mark them clearly, placed at intervals in the feed.

---

## 2. Navigation Structure

### 2.1 Main Tabs
We recommend a bottom bar with 4-5 tabs:

1. **Feed** (default screen)
2. **Explore/Activities** (for list-based searching & filtering)
3. **Chat** (direct access to in-app messaging)
4. **Hubs** (optional, if you want a direct link to user’s joined Hubs)
5. **Profile** (personal dashboard, settings, stats)

*(Adjust the exact tabs to your MVP scope.)*

### 2.2 Quick Access to Creation
- **Floating Action Button (FAB)** or **“+”** in the top bar:
  - Tapping opens a short menu for “Create Activity” or “Create Event.”
  - This ensures consistent access from anywhere in the app.

---

## 3. Detailed Feed Mechanics

### 3.1 Feed Infinite Scroll
- **Endless Scrolling**: Auto-loads older items as the user scrolls.
- **Pull-to-Refresh**: Updates to check new highlights, events.

### 3.2 Card Interaction
1. **Tap** on the card to view full details:
   - If an **Activity Card**, open the Activity Detail page with all join/rsvp options.
   - If an **Event Card**, open the Event Detail page with sub-session info, ticketing, volunteer roles, etc.
   - If a **Highlight Card**, open a media viewer or post detail with comments, likes, etc.
2. **Activity Join Flow**:
   - If the user attempts to join from the Detail page, handle payment or capacity checks.

### 3.3 Optional “Social Posts”
*(Only if you want a more social feed—otherwise keep it simple.)*
- If you allow standard user posts (like Instagram/X style text/images), keep them visually distinct from activities and highlights, possibly labeled “User Post.”

---

## 4. Explore & Activities Page (List Format)

### 4.1 Rationale
- Some users prefer direct searching/filtering, especially for events/activities they might join.
- A dedicated page with list/grid views, plus filtering by date, location, interest.

### 4.2 Components
- **Filters**: By date range, location radius, or interest category.
- **Sorting**: By soonest start time, popularity, or distance.
- **Result Cards**: Each row includes a small “Join Now” or “View Details” button for quick access.

### 4.3 Integration with Feed
- Cross-link from feed items: “See More in Explore” if the user wants a broader list beyond the short feed snippet.

---

## 5. Examples of Code Generation Prompts

For devs using AI-driven IDEs:

1. **Feed Screen & Card Layout**  
   ```plaintext
   "Generate a React Native screen named 'FeedScreen' with an infinite scrolling FlatList. 
   Each item can be 'ActivityCardLite', 'EventCardLite', 'HighlightCard', or 'AnnouncementCard'. 
   OnPress of any card, navigate to 'DetailScreen' with the corresponding item data."
