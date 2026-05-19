# Squad Hackathon 3.0 Live Leaderboard

A high-performance, massive-screen optimized live leaderboard built for hackathons. This leaderboard is designed to be displayed on giant screens (e.g., 30m x 30m), featuring autonomous live polling, dynamic layout adjustments, and premium GPU-accelerated CSS animations.

## ✨ Key Features

* **Massive Screen Optimization:** Uses responsive fraction (`fr`) units and viewport-relative scaling to perfectly fill massive displays without pixelation. Text and rows are explicitly scaled for extreme distance legibility.
* **Autonomous Live Polling:** The engine automatically re-fetches the underlying JSON data silently in the background at the end of every pagination cycle. No manual browser refreshes are required.
* **Auto-Pagination:** Seamlessly splits large datasets into columns and pages, automatically rotating through them on a configurable timer. Hovering over the board pauses the rotation.
* **Premium GPU-Accelerated Animations:**
  * **Title Shimmer:** A sleek sweeping light reflection across the gradient title.
  * **Breathing Rows:** A subtle, slow neon glow drop-shadow applied to the Top 3 ranks (Gold, Silver, and Bronze).
  * **Cyber-Grid Background:** A layered, infinitely scrolling tech-grid background that brings the display to life.
* **Cumulative Tournament Logic:** Aggregates scores across multiple elimination rounds (`round1.json`, `round2.json`, etc.) while ensuring only the teams present in the `CURRENT_ROUND` are displayed.

## 🚀 Setup & Usage

Because this application uses the native `fetch` API to pull local JSON files, it **must be run on a local web server**. It will not work by simply double-clicking the `leaderboard.html` file.

1. **Start a Local Server:** 
   We recommend using the **Live Server** extension in VS Code. Simply right-click on `leaderboard.html` and select "Open with Live Server".
2. **Configure Constants:** 
   Open `leaderboard.html` and modify the script configurations as needed:
   ```javascript
   const TOTAL_ROUNDS = 3; 
   const CURRENT_ROUND = 1; // Change this as the hackathon progresses
   const itemsPerPage = 20; // 10 items per column
   const pageDurationMs = 8000; // Time each page is shown (8 seconds)
   ```
3. **Display:** Put the browser into Fullscreen/Kiosk mode on your target display.

## 📂 Data Format

The leaderboard automatically reads from `roundX.json` files in the root directory. The system expects standard HackerEarth or similar JSON exports with the following keys:

```json
[
  {
    "name": "Team Alpha",
    "total_score": 98,
    "total_duration": 922
  }
]
```
*(Note: `total_duration` is expected in seconds and will be automatically formatted to MM:SS).*

## 🎨 Design Aesthetic
The interface features a deep Midnight Blue and Cyan/Purple palette (`#0b1120`, `#38bdf8`, `#a855f7`) designed specifically to prevent "flashlight glare" in dark venue environments, while maintaining incredibly high contrast for readability from the back of the room.
