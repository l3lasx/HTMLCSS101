# Step 2: Design - เว็บไซต์ขายพิซซ่า

## Wireframe และ Layout Structure

### 1. หน้าแรก (index.html)
```
┌─────────────────────────────────────┐
│ Header (Logo + Navigation)          │
├─────────────────────────────────────┤
│ Hero Section                        │
│ ┌─────────────┐ ┌─────────────────┐ │
│ │ Pizza Image │ │ Welcome Text    │ │
│ │             │ │ + CTA Button    │ │
│ └─────────────┘ └─────────────────┘ │
├─────────────────────────────────────┤
│ Featured Products (Grid 3 columns)  │
│ ┌─────┐ ┌─────┐ ┌─────┐            │
│ │Pizza│ │Pizza│ │Pizza│            │
│ │ 1   │ │ 2   │ │ 3   │            │
│ └─────┘ └─────┘ └─────┘            │
├─────────────────────────────────────┤
│ About Section                       │
│ ┌─────────────────────────────────┐ │
│ │ About Text + Restaurant Info    │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ Footer (Contact + Social Links)     │
└─────────────────────────────────────┘
```

### 2. หน้าเมนู (menu.html)
```
┌─────────────────────────────────────┐
│ Header (Logo + Navigation)          │
├─────────────────────────────────────┤
│ Page Title: "เมนูพิซซ่า"            │
├─────────────────────────────────────┤
│ Category Filter Buttons             │
│ [ทั้งหมด] [คลาสสิค] [พรีเมียม] [เจ] │
├─────────────────────────────────────┤
│ Menu Grid (4 columns desktop)       │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐    │
│ │Pizza│ │Pizza│ │Pizza│ │Pizza│    │
│ │Card │ │Card │ │Card │ │Card │    │
│ │ 1   │ │ 2   │ │ 3   │ │ 4   │    │
│ └─────┘ └─────┘ └─────┘ └─────┘    │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐    │
│ │Pizza│ │Pizza│ │Pizza│ │Pizza│    │
│ │Card │ │Card │ │Card │ │Card │    │
│ │ 5   │ │ 6   │ │ 7   │ │ 8   │    │
│ └─────┘ └─────┘ └─────┘ └─────┘    │
├─────────────────────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

### 3. หน้าติดต่อ (contact.html)
```
┌─────────────────────────────────────┐
│ Header (Logo + Navigation)          │
├─────────────────────────────────────┤
│ Page Title: "ติดต่อเรา"             │
├─────────────────────────────────────┤
│ Contact Info Section                │
│ ┌─────────────┐ ┌─────────────────┐ │
│ │ Store Info  │ │ Contact Form    │ │
│ │ - Address   │ │ - Name          │ │
│ │ - Phone     │ │ - Email         │ │
│ │ - Hours     │ │ - Message       │ │
│ │             │ │ - Submit Button │ │
│ └─────────────┘ └─────────────────┘ │
├─────────────────────────────────────┤
│ Map Section (Placeholder)           │
│ ┌─────────────────────────────────┐ │
│ │ [แผนที่ร้าน]                   │ │
│ └─────────────────────────────────┘ │
├─────────────────────────────────────┤
│ Footer                              │
└─────────────────────────────────────┘
```

## CSS Architecture

### 1. ไฟล์โครงสร้าง CSS
```css
/* style.css */

/* 1. CSS Reset & Base Styles */
/* 2. CSS Variables (Colors, Fonts, Spacing) */
/* 3. Typography */
/* 4. Layout Components */
/*    - Header */
/*    - Navigation */
/*    - Footer */
/* 5. Page-specific Styles */
/*    - Home Page */
/*    - Menu Page */
/*    - Contact Page */
/* 6. Utility Classes */
/* 7. Responsive Media Queries */
```

### 2. CSS Variables
```css
:root {
  /* Colors */
  --primary-red: #D32F2F;
  --primary-orange: #FF8F00;
  --cream: #FFF8E1;
  --dark-text: #212121;
  --light-text: #757575;
  --white: #FFFFFF;
  --shadow: rgba(0, 0, 0, 0.1);
  
  /* Typography */
  --font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  --font-size-h1: 2.5rem;
  --font-size-h2: 2rem;
  --font-size-h3: 1.5rem;
  --font-size-body: 1rem;
  --font-size-small: 0.875rem;
  
  /* Spacing (8px grid system) */
  --spacing-xs: 0.5rem;   /* 8px */
  --spacing-sm: 1rem;     /* 16px */
  --spacing-md: 1.5rem;   /* 24px */
  --spacing-lg: 2rem;     /* 32px */
  --spacing-xl: 3rem;     /* 48px */
  
  /* Layout */
  --max-width: 1200px;
  --border-radius: 8px;
  --transition: all 0.3s ease;
}
```

### 3. Component Structure
```css
/* Header Component */
.header {
  /* Fixed header with navigation */
}

.nav {
  /* Navigation menu */
}

.nav__item {
  /* Navigation items */
}

/* Hero Section */
.hero {
  /* Main hero section */
}

/* Card Component */
.card {
  /* Reusable card for pizza items */
}

.card__image {
  /* Card image */
}

.card__content {
  /* Card content area */
}

.card__title {
  /* Card title */
}

.card__price {
  /* Card price */
}

/* Button Component */
.btn {
  /* Base button styles */
}

.btn--primary {
  /* Primary button variant */
}

.btn--secondary {
  /* Secondary button variant */
}
```

## Responsive Breakpoints

### Mobile-First Approach
```css
/* Mobile (default): 320px - 767px */
/* Base styles for mobile */

/* Tablet: 768px - 1023px */
@media (min-width: 768px) {
  /* Tablet styles */
}

/* Desktop: 1024px+ */
@media (min-width: 1024px) {
  /* Desktop styles */
}

/* Large Desktop: 1440px+ */
@media (min-width: 1440px) {
  /* Large desktop styles */
}
```

### Grid System
```css
/* Mobile: 1 column */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-md);
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .grid--2-cols {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: 3-4 columns */
@media (min-width: 1024px) {
  .grid--3-cols {
    grid-template-columns: repeat(3, 1fr);
  }
  
  .grid--4-cols {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

## Interactive Elements

### Hover Effects
```css
/* Card hover effect */
.card {
  transition: var(--transition);
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px var(--shadow);
}

/* Button hover effect */
.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px var(--shadow);
}

/* Navigation hover effect */
.nav__item:hover {
  color: var(--primary-orange);
}
```

### Animation Classes
```css
/* Fade in animation */
.fade-in {
  opacity: 0;
  animation: fadeIn 0.6s ease forwards;
}

@keyframes fadeIn {
  to {
    opacity: 1;
  }
}

/* Slide up animation */
.slide-up {
  transform: translateY(20px);
  opacity: 0;
  animation: slideUp 0.6s ease forwards;
}

@keyframes slideUp {
  to {
    transform: translateY(0);
    opacity: 1;
  }
}
```

## สรุป Design

### คุณสมบัติหลัก:
1. **Mobile-First Responsive Design**
2. **CSS Grid และ Flexbox Layout**
3. **Component-Based CSS Architecture**
4. **8px Grid System สำหรับ Spacing**
5. **CSS Variables สำหรับ Consistency**
6. **Smooth Animations และ Transitions**
7. **Accessible Color Contrast**

### ขั้นตอนต่อไป:
พร้อมดำเนินการ **Step 3: Implementation** เมื่อได้รับการอนุมัติ

---

**สถานะ**: รอการอนุมัติ Design เพื่อดำเนินการต่อไป Step 3