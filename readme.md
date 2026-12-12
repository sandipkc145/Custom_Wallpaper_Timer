# 💻 Motivation Overlay — Live Laptop Wallpaper

A personal motivational desktop wallpaper built using **HTML, CSS, and JavaScript**, designed exclusively for laptop screens and powered by [Lively Wallpaper](https://github.com/rocksdanister/lively).

This project turns your laptop desktop into a personal motivation and productivity dashboard. Instead of displaying an ordinary wallpaper, it reminds you of your goals, tracks your time, and keeps your daily priorities visible.

## ✨ Features

- **Personal Profile Picture:** Keep your goals and identity in front of you.
- **Countdown Timer:** Count down to January 1, 2028.
- **Random Motivational Quotes:** Automatically display different motivational messages.
- **Daily Task Reminder:** Show tasks according to the current day and time.
- **Weekly Schedule:** Organize your study, development, cybersecurity, and personal activities.
- **Rest Day:** Saturday is reserved for rest.
- **Live Updates:** Countdown, quotes, and tasks update automatically.

## 📁 Project Structure

Keep your project files organized like this:

```text
Motivation-Overlay/
│
├── index.html
└── sandip.jpeg
```

**Important:** Keep `sandip.jpeg` in the same folder as `index.html`. Otherwise, your profile picture will not appear.

## 🖥️ Laptop Screen Compatibility

This wallpaper is designed for **laptop displays**, not mobile phones or tablets.

It uses CSS positioning to place the profile picture, countdown, motivational quote, and daily task on your desktop.

### Recommended display settings

For the best experience:

- Use your laptop's native display resolution.
- Keep Windows display scaling at your preferred comfortable setting.
- Use a landscape screen orientation.
- Make sure the wallpaper fits your entire desktop.

The layout can be adjusted for different laptop screen sizes and resolutions.

| Laptop display | Suggested adjustment |
|---|---|
| 1366 × 768 | Reduce image size and vertical spacing. |
| 1920 × 1080 | Use a balanced layout with moderate spacing. |
| 1920 × 1200 | Use the additional vertical space for a balanced composition. |
| 2560 × 1600 | Increase spacing and adjust text sizing if necessary. |

*These are example resolutions, not mandatory settings. Your laptop's native resolution is the best starting point.*

## 🚀 How to Set It as Your Laptop Wallpaper

### Step 1: Install Lively Wallpaper

1. Open the Microsoft Store on Windows.
2. Search for **Lively Wallpaper**.
3. Install and launch the application.

Alternatively, download it from the official GitHub repository:

[Download Lively Wallpaper](https://github.com/rocksdanister/lively)

### Step 2: Prepare Your Wallpaper

1. Download or copy the project files to your laptop.
2. Create a folder named `Motivation-Overlay`.
3. Put `index.html` and `sandip.jpeg` inside the folder.
4. Check that the image filename matches the one used in your HTML code.

### Step 3: Import into Lively Wallpaper

1. Open Lively Wallpaper.
2. Click the **Add Wallpaper (+)** button.
3. Select **Browse**.
4. Navigate to your `Motivation-Overlay` folder.
5. Select `index.html`.
6. Confirm the selection if prompted.

### Step 4: Apply Your Wallpaper

1. Find Motivation Overlay in your Lively Wallpaper library.
2. Click the wallpaper preview.
3. Lively will apply it to your laptop desktop.

**Congratulations!** Your personal motivational wallpaper is now running on your laptop.

## ⚙️ Customization Guide

You can customize the wallpaper using Visual Studio Code or any text editor.

### 1. Change the Countdown Date

Find this line:

```javascript
const targetDate = new Date("2028-01-01T00:00:00");
```

Change the date to your preferred target.

### 2. Add or Change Motivational Quotes

Find the `quotes` array:

```javascript
const quotes = [
    "Pain is temporary, greatness is forever.",
    "The hustle never stops. Neither should you."
];
```

Add your own motivational messages inside the array.

### 3. Customize Your Daily Schedule

Find the `schedule` object:

```javascript
const schedule = {
    Sunday: [
        "Full Stack (Study)",
        "Project Work / Assignment",
        "Java Practice",
        "Design & Editing / Research",
        "Personal Time"
    ]
};
```

Modify the tasks according to your routine and priorities.

### 4. Change Your Profile Picture

Replace `sandip.jpeg` with your preferred picture.

If you use a different filename, update this line:

```html
<img src="sandip.jpeg" alt="Me" id="profile-pic" />
```

### 5. Adjust the Layout for Your Laptop Screen

If the wallpaper does not fit your display properly, adjust the CSS inside the `<style>` section.

For example:

```css
#profile-pic {
    width: 300px;
    height: 300px;
    object-fit: cover;
}
```

You can adjust the width and height to make the profile picture smaller or larger.

You can also use CSS media queries to adapt the layout to different laptop resolutions.

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| Profile picture is missing | Check that `sandip.jpeg` is in the same folder as `index.html`. |
| Countdown is not working | Check the `targetDate` value in JavaScript. |
| Wallpaper is not loading | Open `index.html` in your browser first and check for errors. |
| Changes are not appearing | Save your changes and refresh or re-add the wallpaper in Lively. |
| Text is positioned incorrectly | Adjust the CSS positioning and spacing. |
| Wallpaper does not fit the screen | Check your display resolution and adjust the CSS layout. |

## 🎯 Purpose

This project is more than just a laptop customization.

It is a small reminder of what I am working towards, what I need to accomplish, and how I want to spend my time.

Every time I open my laptop, I want to remember my goals and stay committed to them.

**Stay focused. Stay consistent. Keep building.**

---

**Built with:** HTML5, CSS3, and JavaScript  
**Wallpaper Engine:** Lively Wallpaper  
**Platform:** Windows Laptop  
**Project Type:** Personal Productivity & Motivation