# Home & Navigation: Detailed Specs

In our two-week MVP, we replace the idea of a standalone “feed” with a **Home (Lifestyle Hub Dashboard)** screen—focusing on each user’s **personal** overview: joined Hubs, upcoming events, and quick lifestyle actions. We’ll introduce a more robust social feed (e.g., highlights, user posts) in **future phases** once the user base can sustain daily content.

---

## 1. Overview

**Purpose**  
- Provide a **Home** screen (Lifestyle Hub Dashboard) for immediate lifestyle control: see joined Hubs, upcoming events, quick actions, etc.  
- Keep navigation **simple** for the MVP, ensuring users can find or create events easily without facing an empty feed.  
- Plan for future expansions that add a full social feed, ephemeral stories, or advanced highlight reels once user adoption grows.

### 1.1 Phase 1A (Two-Week MVP)

- **Home (Lifestyle Hub Dashboard)** as the main tab, showing:
  1. Hubs the user joined, with minimal stats (e.g., upcoming events count).  
  2. Upcoming events or a zero-state prompt if none.  
  3. Quick create/“Explore” shortcuts.

- **Explore** tab for event browsing (list or map).  
- **Optional** Chat tab if dev time allows, or skip for now.  
- **Profile** tab or top avatar for user settings, advanced fields.

### 1.2 Phase 2+ (Future)

- Dedicated **social feed** tab for multi-content cards: highlights, ephemeral stories, user announcements.  
- Advanced ephemeral content, “like/comment” features, or pinned announcements in the “Home” screen once enough user content exists daily.

---

## 2. Home (Lifestyle Hub Dashboard)

### 2.1 MVP Layout

1. **Greeting & Basic User Info**  
   - “Hey [Name]! Let’s shape your lifestyle today.”  
   - Possibly show user’s location or city if relevant.

2. **Joined Hubs**  
   - A horizontal row or small list of each Hub (Soccer, Volleyball, etc.) with minimal stats: “2 events upcoming,” “3 new members,” etc.  
   - If user joined no hubs, show a “Join a Hub” CTA.

3. **Upcoming Events**  
   - List the user’s next 1–3 events. Tapping an event → detail page.  
   - If none, “No upcoming events—create or explore now!” button.

4. **Quick Actions**  
   - “+” button or simple CTA: “Create Activity” or “Explore.”  
   - Possibly a “Manage Hubs” link if user wants to add or remove interests.

**Branding**:  
- Minimal wave or arc shape in the top banner, brand purple accent for headings or highlight texts.  
- Keep text approachable, “You have 2 events this week!” or “Hurry, 1 day left to join Sunday’s run!”

### 2.2 Future Enhancements on Home

1. **Lifestyle Metrics**  
   - e.g., “Goal: 3 running sessions this week,” or “You’ve attended 2 events in Soccer Hub.”  
2. **Highlight Reels**  
   - A short row of recent user-generated highlights from their Hubs, if ephemeral or social feed is introduced.  
3. **Pinned Stories**  
   - If ephemeral content is added, top row for short daily user or Hub stories.

---

## 3. Navigation Tabs

### 3.1 MVP Tab Layout

1. **Home (Lifestyle Hub Dashboard)**  
   - Default screen with user’s Hubs + upcoming events.  
2. **Explore**  
   - Basic event listing or map to find local events.  
3. **(Optional) Chat**  
   - If dev resources allow, let users coordinate in-app. Otherwise skip to Phase 2.  
4. **Profile**  
   - Minimal user info, advanced settings, or “Manage Hubs.”

*(If you want to keep it at 3 tabs, put Profile behind a top avatar or in a side menu. Adjust for dev simplicity.)*

### 3.2 Future “Feed” Tab (Phase 2+)

- **Social Feed** with cards for event highlights, user posts, ephemeral stories.  
- Possibly integrated ephemeral stories on top if you prefer an Instagram-like approach or a separate tab for big “video feed” expansions.

---

## 4. Explore/Activities

### 4.1 MVP Approach

1. **List or Map**  
   - Show upcoming events near user’s city, sorted soonest. Possibly a date or interest filter if time allows.  
2. **Tap → Event Detail**  
   - Title, date/time, location, capacity, fee if any, “Join” or “RSVP.”  
3. **Minimal Branding**  
   - Keep brand color for highlight text, wave backgrounds in the header if you can.  
4. **Optional**: If location-based synergy is crucial, consider a map with event pins.

### 4.2 Future

- Rich filtering (skill levels, cost range, free vs. paid, distance).  
- Sponsor events pinned at top, trending events.  
- Possibly ephemeral story integration for events.

---

## 5. Detailed Mechanics

### 5.1 Home Mechanics

- **Scrolling**: If user has many events or hubs, let them scroll.  
- **Zero-States**: 
  - No hubs? “Join a Hub.”  
  - No upcoming events? “Create or see what’s happening.”

### 5.2 Explore Mechanics

- **Simple Filter**: If time, let user pick date range or interest. Otherwise, purely chronological.  
- **Tapping an Event**: Detailed page with “Join” or “Pay,” if transaction flow is integrated.

### 5.3 Future Social/Feed Mechanics (Phase 2+)

- Infinite scrolling feed with highlight cards, ephemeral story row, pinned announcements.  
- Likes, comments, advanced chat threads.  
- Possibly sponsor placements or promotional banners.

---

## 6. MVP vs. Future Features

### 6.1 Phase 1A (2-Week MVP)

- **Home** = user’s Hubs + upcoming events + quick CTA.  
- **Explore** for discovering public events.  
- (Optional) Chat & minimal Profile.  
- **No** large social feed or ephemeral stories to avoid empty content.

### 6.2 Phase 2+ (Future)

- **Dedicated “Feed”** tab with highlight reels, user posts, ephemeral stories, pinned announcements.  
- More advanced “Lifestyle Metrics,” skill progression, philanthropic expansions.  
- Multi-layered location filters and sponsor placements in Explore.

---

## 7. Brand Identity & Style

### 7.1 MVP

- Keep it **clean**: brand arcs or waves at top of Home.  
- Purple accent for headings, CTA buttons. 
- Friendly text: “Design your lifestyle,” “2 upcoming events,” etc.

### 7.2 Future

- Deeper animations, ephemeral story transitions, micro-interactions, sponsor banners.

---

## 8. Conclusion

**By calling the default screen “Home” (Lifestyle Hub Dashboard)** and populating it with **Hubs** the user is in plus a short list of upcoming events, you **fulfill** the name “Lifestyle Hub” from day one—helping users “design their lifestyle” through quick oversight of their community involvement and next activities. The **Explore** tab addresses broader event discovery. A full feed with social content (user highlights, ephemeral stories) can be **introduced** in Phase 2+ once your community grows and you have enough user-driven content for it to feel vibrant. This ensures your MVP remains **focused**, **actionable**, and consistent with the “Lifestyle Hub” brand vision.
