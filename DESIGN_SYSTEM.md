# 🎨 TongHero Design System

## Color Palette

### Primary Colors
| Color | Hex | Usage | RGB |
|-------|-----|-------|-----|
| Primary Blue | #1E88E5 | Logo, Judul, Tombol Utama | rgb(30, 136, 229) |
| Primary Green | #43A047 | Aksen Lingkungan, Tombol Secondary | rgb(67, 160, 71) |
| Dark Blue | #0D47A1 | Header, Footer Background | rgb(13, 71, 161) |
| Light Blue | #42A5F5 | Button Hover, Accent | rgb(66, 165, 245) |
| Light Green | #66BB6A | Hover Effect, Highlight | rgb(102, 187, 106) |
| Accent Green | #2E7D32 | Dark Hover State | rgb(46, 125, 50) |

### Neutral Colors
| Color | Hex | Usage | RGB |
|-------|-----|-------|-----|
| Text Dark | #212121 | Body Text, Judul | rgb(33, 33, 33) |
| Text Light | #666666 | Secondary Text, Caption | rgb(102, 102, 102) |
| Background Light | #F5F5F5 | Section Background | rgb(245, 245, 245) |
| Background White | #FFFFFF | Cards, Main Background | rgb(255, 255, 255) |

### Category Colors (Waste Types)
| Kategori | Hex | Usage | RGB |
|----------|-----|-------|-----|
| Organik | #7CB342 | Organic Waste | rgb(124, 179, 66) |
| Anorganik | #FF9800 | Inorganic Waste | rgb(255, 152, 0) |
| Plastik | #5C6BC0 | Plastic Waste | rgb(92, 107, 192) |
| Kertas | #FFA726 | Paper Waste | rgb(255, 167, 38) |
| B3/Berbahaya | #E53935 | Hazardous Waste | rgb(229, 57, 53) |
| Elektronik | #6A1B9A | Electronic Waste | rgb(106, 27, 154) |

### Gradients

**Blue-Green Gradient (Primary)**
```css
background: linear-gradient(135deg, #1E88E5, #43A047);
```

**Hero Gradient**
```css
background: linear-gradient(135deg, #E3F2FD 0%, #F1F8E9 100%);
```

**Button Gradient (Primary)**
```css
background: linear-gradient(135deg, #1E88E5, #42A5F5);
```

**Button Gradient (Secondary)**
```css
background: linear-gradient(135deg, #43A047, #66BB6A);
```

**Footer Gradient**
```css
background: linear-gradient(135deg, #0D47A1, #1565C0);
```

## Typography

### Font Families
- **Primary Font**: Poppins (Google Fonts)
- **Secondary Font**: Nunito (Google Fonts)
- **Fallback**: sans-serif

### Font Weights Used
- **300**: Light (body text, subtle)
- **400**: Regular (body text)
- **600**: Semibold (subtitles, labels)
- **700**: Bold (section titles, emphasis)
- **800**: Extra Bold (main titles, logos)

### Font Sizes

#### Desktop
```css
h1 (Hero Title):        3.5rem (56px)
h2 (Section Title):     2.5rem (40px)
h3 (Card Title):        1.3rem - 1.4rem (20-22px)
p (Body Text):          1rem - 1.05rem (16-17px)
small (Caption):        0.85rem - 0.95rem (13-15px)
```

#### Tablet
```css
h1 (Hero Title):        2.5rem (40px)
h2 (Section Title):     2rem (32px)
h3 (Card Title):        1.2rem (19px)
p (Body Text):          0.95rem (15px)
```

#### Mobile
```css
h1 (Hero Title):        1.5rem - 2rem (24-32px)
h2 (Section Title):     1.5rem (24px)
h3 (Card Title):        1.1rem (17px)
p (Body Text):          0.9rem - 1rem (14-16px)
```

## Spacing System

### Base Unit: 0.5rem (8px)

```css
xs:     0.25rem (4px)
sm:     0.5rem  (8px)
md:     1rem    (16px)
lg:     1.5rem  (24px)
xl:     2rem    (32px)
2xl:    2.5rem  (40px)
3xl:    3rem    (48px)
4xl:    4rem    (64px)
```

### Common Patterns
- **Padding Cards**: 1.5rem - 2.5rem
- **Gap between items**: 1.5rem - 2rem
- **Section Padding**: 80px top/bottom (desktop), 50px (mobile)
- **Container Margin**: auto with max-width 1200px

## Shadow System

```css
--shadow-light:   0 2px 8px rgba(0, 0, 0, 0.1);
--shadow-medium:  0 4px 16px rgba(0, 0, 0, 0.15);
--shadow-heavy:   0 8px 32px rgba(0, 0, 0, 0.2);
```

### Usage
- **Light Shadow**: Subtle elevation, default card state
- **Medium Shadow**: Hover state, active elements
- **Heavy Shadow**: Modal, emphasized elements

## Border Radius

```css
sm:     8px     (for small elements, buttons, inputs)
md:     15px    (for cards, containers)
lg:     20px    (for cards, larger containers)
xl:     25px    (for large CTAs, special elements)
round:  50%     (for circles, avatars)
```

## Transitions & Animations

### Standard Transition
```css
transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
```

### Common Animation Durations
- **Quick**: 0.3s (hover effects, small elements)
- **Medium**: 0.6s (card animations, scroll reveal)
- **Slow**: 2s - 8s (floating, parallax effects)

### Animation Types Used
1. **Float** - Gentle up/down motion
2. **Bounce** - Elastic bounce effect
3. **Fade-in** - Opacity transition on scroll
4. **Parallax** - Background movement on scroll
5. **Ripple** - Button click effect
6. **Arrow-bounce** - Step arrow animation

## Button Styles

### Primary Button
- **Color**: White text on blue gradient
- **Background**: Linear-gradient(135deg, #1E88E5, #42A5F5)
- **Padding**: 0.8rem 2rem (default), 1rem 2.5rem (large)
- **Border-radius**: 30px
- **Hover**: Box-shadow medium + translateY(-3px)
- **Active**: Darker gradient

### Secondary Button
- **Color**: White text on green gradient
- **Background**: Linear-gradient(135deg, #43A047, #66BB6A)
- **Padding**: 0.8rem 2rem (default), 1rem 2.5rem (large)
- **Border-radius**: 30px
- **Hover**: Box-shadow medium + translateY(-3px)
- **Active**: Darker gradient

## Card Styles

### Basic Card
- **Background**: White (#FFFFFF)
- **Border-radius**: 15px - 20px
- **Box-shadow**: --shadow-light
- **Padding**: 1.5rem - 2.5rem
- **Hover**: --shadow-medium + translateY(-8px)
- **Border**: Optional colored left/top border

### Waste Card
- **Border-top/left**: 2px - 5px colored
- **Color-coded**: Each waste type has unique color
- **Hover**: Border color becomes more prominent

## Icons & Emoji

The design uses emoji for quick visual representation:
- **Hero**: 🦸 🗑️ 🌍
- **Organic**: 🍎 🍌 🌿
- **Inorganic**: 🥫 🔩 🪨
- **Plastic**: 🧴 🛢️ 💧
- **Paper**: 📄 📰 📃
- **Hazardous**: ⚠️ 🔋 💡
- **Electronic**: 🖥️ 📱 💾

## Responsive Breakpoints

```css
Desktop:        1024px and above (full layout)
Tablet:         768px to 1024px  (2 column)
Mobile:         480px to 768px   (1 column, hamburger)
Small Mobile:   below 480px      (optimized layout)
```

## Design Principles Used

1. **Color Coding**
   - Blue = Action, primary
   - Green = Nature, secondary
   - Each waste type = unique color

2. **Hierarchy**
   - Large, bold typography for main titles
   - Smaller, lighter for supporting text
   - Color gradient for emphasis

3. **Whitespace**
   - Generous spacing between sections
   - Comfortable padding in cards
   - Clear visual separation

4. **Animation**
   - Subtle, not distracting
   - Meaningful (hover = feedback)
   - Performance optimized

5. **Accessibility**
   - Good contrast ratios
   - Clear CTA buttons
   - Readable font sizes
   - Mobile-friendly touch targets

## CSS Custom Properties

All main values are stored as CSS variables for easy maintenance:

```css
:root {
    /* Colors */
    --primary-blue: #1E88E5;
    --primary-green: #43A047;
    --dark-blue: #0D47A1;
    /* ... more colors ... */
    
    /* Shadows */
    --shadow-light: 0 2px 8px rgba(0, 0, 0, 0.1);
    /* ... more shadows ... */
    
    /* Transitions */
    --transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}
```

## Color Combinations

### Recommended
✅ Blue + Green (primary combination)
✅ Blue + Light Blue (monochromatic)
✅ Green + Light Green (monochromatic)
✅ Dark Blue + Light Blue (gradient)

### For Text
✅ Dark text (#212121) on light backgrounds
✅ White text on blue/green backgrounds
✅ Color-coded text for emphasis

### Avoid
❌ Multiple competing bright colors
❌ Low contrast combinations
❌ More than 3 colors in one element

## Export Colors for Other Tools

### Figma
```
Blue: rgb(30, 136, 229)
Green: rgb(67, 160, 71)
Dark Blue: rgb(13, 71, 161)
```

### Hex Format
```
#1E88E5, #43A047, #0D47A1, #42A5F5, #66BB6A
```

### RGB Format
```
rgb(30, 136, 229), rgb(67, 160, 71), rgb(13, 71, 161)
```

### HSL Format
```
hsl(209, 79%, 51%)  - Blue
hsl(109, 37%, 51%)  - Green
hsl(217, 92%, 34%)  - Dark Blue
```

---

**TongHero Design System v1.0**
Konsisten, modern, dan ramah anak-anak namun profesional untuk semua umur.
