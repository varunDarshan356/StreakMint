📒 SreakMint

A modern weekly habit tracking web application built with React, TypeScript, and Vite. It allows users to create multiple habits, track daily progress across a week, and visualize streaks in a clean dark-themed UI.

✨ Features

🧭 Header Section
* App title: StreakMint
* Daily progress tracker:
    * Example: 2 / 2
    * Updates dynamically based on completed habits for the current day

📅 Weekly View
* Displays current week range
* Week structure:
    * Monday → Sunday layout
* Each habit is aligned with the same weekly grid

⬅️➡️ Week Navigation
* Prev button
    * Navigate to previous weeks
* Next button
    * Navigate forward week-by-week
    * ❌ Disabled when reaching the current week (prevents future navigation)

✍️ Add Habit
* Input field:
    * Placeholder: New habit...
* Add Habit button
    * Adds a new habit to the tracker
    * Clears input after submission

🗂 Habit Tracking System

Each habit displays:
* Habit name 
* 🔥 Streak indicator (e.g. 🔥 1, 🔥 2)
* Weekly grid (Mon → Sun)
Each day cell shows:
* Date label
* Completion status
🟣 UI States
* 🟣 Highlighted → completed day
* ⚫ Grey → inactive / not completed
* Current selected/active day emphasized visually

🗑 Delete Habit
* Each habit row has a Delete button
* Removes habit permanently from the list

🧠 Core Logic
* Week is dynamically computed (Monday → Sunday)
* Navigation is restricted to prevent future weeks
* Each habit maintains its own completion state per day
* Progress counter (x / y) reflects:
    * Number of habits completed today / total habits
* Streak system tracks consecutive completions per habit

🔥 Streak System
* Each habit displays a fire icon (🔥)
* Represents consecutive completion count
* Increases when habit is completed on consecutive tracked days
* Resets if a day is missed

🛠 Tech Stack
* ⚛️ React
* 🟦 TypeScript
* ⚡ Vite
* 🎨 Tailwind CSS
  

🚀 Getting Started
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build


🧩 Notes
* Supports multiple habits with independent tracking
* Weekly grid is fully interactive
* Progress is calculated dynamically per day
* Future week navigation is locked to current week boundary
* Designed for fast daily habit logging with minimal friction
