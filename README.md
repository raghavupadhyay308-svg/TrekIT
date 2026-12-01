# TrekIT 🏔️

**Capture the climb. Keep the memory. Share the journey.**

TrekIT is an iOS app that helps trekkers plan a trek, record it on the trail (even with no network), and turn it into memories they can proudly share on social media.

Built in **SwiftUI** by **Team D** as Swift student developers at the **iOS Development Center, Graphic Era Deemed University (GEU), Dehradun**.

## 👥 Team

| Name | 
|---|
| Raghav Upadhyay |
| Komal Jhildiyal |
| Abhishek Rawat |
| Lakshay Verma |

---

## 📖 The Story

### 1. We saw the problem
Living in Uttarakhand, treks are part of life around us. Almost every trekker we knew came back with the same thing: a camera roll of hundreds of unorganised photos, and a story that was hard to tell.

### 2. We talked to trekkers
We spoke to trekkers, from first-timers to regulars, and the same issues kept coming up:

- **No network on the trail.** Online maps stop working exactly when you need them.
- **Memories get scattered.** Photos, videos, notes and routes live in different apps and are never connected to *where* they happened.
- **Planning is messy.** Routes, stops, packing and prerequisites sit in chats and screenshots.
- **Group treks are chaotic.** Nobody knows who has what, or where everyone is.
- **Sharing is hard.** Social posts show a few photos but not the real journey: the route, distance, climb and time.

### 3. The idea
> What if one app planned the trek, tracked it offline, collected every photo and note at the exact place it happened, and then turned it all into a beautiful, shareable story?

That became **TrekIT**.

### 4. What we built
- **Trek Prep:** plan treks, pin stops and an end point, pick offline maps by searching a place, share the plan as an image.
- **On The Go:** live GPS tracking, steps, speed, elevation, offline navigation, backtrack, and location-tagged photos, videos and field notes.
- **Memories & Sharing:** end-of-trek summary with route map, plus share cards, memory collages, reels and scrapbook-style exports built for social media.
- **Profile:** your name, bio, past treks and stats.
- **Groups (planned):** shared checklists, group media and shared trek memories.

---

## 🛣️ The Journey: Versions

Each version is a zip in [`/versions`](./versions) so you can see how the app grew.

| Version | File | What it was |
|---|---|---|
| **v1** | `v1_TrekIT.zip` | The first foundation: home, explore and on-the-go screens with seed data. We proved the flow on paper and in code. |
| **v2** | `v2_TrekIT.zip` | Real tracking: GPS, step count (CMPedometer), speed, elevation, and an offline map served from `.mbtiles`. |
| **v3** | `v3_TrekIT.zip` | A full app: Trek Prep planner, spots, field notes, photos, profile, backtrack, place search, vector offline maps, plan sharing. |
| **v4** | `v4_TrekIT.zip` | Memories-first: share cards, memory collages, reels, video share, scrapbook magazine. Includes the Xcode project. |
| **v5+** | *coming soon* | New versions will be added here. |

## 🚀 Running a version
1. Unzip the version you want.
2. Open the `.xcodeproj` (v4) or generate it as the version's own notes describe (v2 uses XcodeGen).
3. Choose your Team under Signing and run on a **real iPhone** (GPS and steps need a device).
4. Add location permission text in Info if prompted: `NSLocationWhenInUseUsageDescription`.
5. Offline maps: drag any `.mbtiles` file into the project (tick "Copy items if needed").

## 🧰 Tech
SwiftUI · CoreLocation · CMPedometer · MapLibre · MBTiles (OpenStreetMap data) · iOS 16+

## 🗺️ Roadmap
- Group trips (GroupSpace)
- 3D map
- Achievements and badges
- Polished App Store release

---
*Built with ❤️ in Dehradun by Team D, iOS Development Center, GEU.*
