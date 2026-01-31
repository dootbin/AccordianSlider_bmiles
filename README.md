# Accordion Slider - 1870 The War

A jQuery accordion menu plugin featuring smooth animations and visual effects, demonstrated through a historical website about the Franco-Prussian War of 1870.

## Description

This project implements a custom jQuery accordion menu plugin (`jquery.accordianMenu_bmiles.js`) that provides an interactive sliding panel navigation system. The plugin is showcased through a themed historical website exploring the Franco-Prussian War, featuring animated text effects and a visually rich interface.

## Features

- **Custom jQuery Accordion Plugin**: Smooth sliding panel animations with configurable options
- **Animated Text Effects**: Dynamic text scaling and dust puff visual effects on page load
- **Client Login Panel**: Slide-down login form with member and newsletter authentication
- **Responsive Menu System**: Five-panel accordion navigation with image previews
- **CSS Transitions**: Easing effects using jQuery easing library
- **Transform Animations**: 2D CSS transform animations via jQuery transform2d plugin

## Tech Stack

- **HTML5** - Semantic markup structure
- **CSS3** - Custom styling with multiple stylesheets
- **JavaScript/jQuery** - Core interactivity and animations
- **jQuery Easing** - Enhanced animation easing functions
- **jQuery Transform2d** - CSS transform animation support
- **Google Fonts** - Rock Salt font family

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/AccordianSlider_bmiles.git
   ```

2. Open `theWar.html` in your web browser.

No build process or dependencies installation required - the project uses CDN-hosted jQuery.

## Usage

### Basic Plugin Usage

```javascript
$(function() {
    $('#subMenu').accordianMenu();
});
```

### Plugin Options

```javascript
$('#subMenu').accordianMenu({
    speed: 250,           // Animation speed in milliseconds
    easing: 'ease',       // Easing function
    defaultItem: 0,       // Index of initially open item
    menuWidth: '415px',   // Width when panel is expanded
    sliceWidth: '90px'    // Width when panel is collapsed
});
```

## Project Structure

```
AccordianSlider_bmiles/
├── theWar.html                      # Main HTML page
├── README.md                        # Project documentation
├── .gitignore                       # Git ignore rules
├── css/
│   ├── 1870primary.css              # Primary stylesheet
│   └── 1870Level2.css               # Secondary/level 2 styles
├── images/                          # Image assets
│   ├── PrussianGuns.jpg
│   ├── logo.png
│   └── Diary01_with_tapedPic.png
└── js/
    ├── jquery.accordianMenu_bmiles.js   # Main accordion plugin
    ├── warTextEffect_bmiles.js          # Text animation effects
    ├── clientLogin.js                   # Login panel functionality
    ├── jquery.easing.1.3.js             # jQuery easing library
    └── jquery.transform2d.js            # 2D transform support
```

## Menu Sections

The accordion menu provides navigation to five main content areas:

1. **Road to War** - Pre-war Europe and mobilization
2. **The Armies** - French and German military forces
3. **The Leaders** - Political and military leadership
4. **The Timeline** - Chronological events
5. **The Battles** - Battle narratives and campaigns

## License

This project is available for educational purposes.

---

*Created by Benjamin Miles*
