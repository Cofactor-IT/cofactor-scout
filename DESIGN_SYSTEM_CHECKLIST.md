# Design System Visual Checklist

Use this checklist when creating new components or pages to ensure design system compliance.

---

## 🎨 Colors

### Primary Colors
- [ ] Navy (`#1B2A4A`) for primary text
- [ ] Teal (`#0D7377`) for primary actions
- [ ] Teal Dark (`#0a5a5d`) for hover states
- [ ] Off-white (`#FAFBFC`) for page backgrounds
- [ ] White (`#FFFFFF`) for card backgrounds
- [ ] Cool Gray (`#6B7280`) for secondary text
- [ ] Light Gray (`#E5E7EB`) for borders

### Status Colors
- [ ] Blue (`#3B82F6`) for Student badges
- [ ] Purple (`#8B5CF6`) for Trusted badges
- [ ] Green (`#10B981`) for Staff badges
- [ ] Amber (`#F59E0B`) for Pending badges
- [ ] Red (`#EF4444`) for Admin badges

### Usage Examples
```tsx
// ✅ Correct
<h1 className="text-navy">Heading</h1>
<button className="bg-teal hover:bg-teal-dark">Action</button>
<p className="text-cool-gray">Secondary text</p>

// ❌ Incorrect
<h1 className="text-gray-900">Heading</h1>
<button className="bg-blue-500">Action</button>
```

---

## 📝 Typography

### Font Families
- [ ] Rethink Sans (`font-sans`) for headings, labels, buttons
- [ ] Merriweather (`font-serif`) for body text, inputs

### Font Sizes
- [ ] `text-4xl` (36px) for h1
- [ ] `text-2xl` (24px) for h2
- [ ] `text-xl` (20px) for h3
- [ ] `text-lg` (18px) for h4
- [ ] `text-base` (16px) for body

### Font Weights
- [ ] `font-bold` (700) for h1
- [ ] `font-semibold` (600) for h2-h4
- [ ] `font-medium` (500) for labels
- [ ] `font-normal` (400) for body

### Special Styling
- [ ] `tracking-[-0.005em]` for h1 elements
- [ ] `leading-[1.6]` for body text
- [ ] `uppercase` for badges and table headers

### Usage Examples
```tsx
// ✅ Correct
<h1 className="text-4xl font-bold font-sans text-navy tracking-[-0.005em]">
  Page Title
</h1>
<p className="text-base font-serif text-navy leading-[1.6]">
  Body text content
</p>

// ❌ Incorrect
<h1 className="text-3xl font-medium">Page Title</h1>
<p className="text-sm">Body text</p>
```

---

## 📦 Components

### Buttons
- [ ] Use `rounded-pill` for border radius
- [ ] Default: `bg-teal text-white`
- [ ] Hover: `hover:bg-teal-dark hover:-translate-y-0.5`
- [ ] Padding: `px-6 py-3` (default), `px-4 py-2` (sm), `px-8 py-4` (lg)
- [ ] Font: `font-sans font-medium`

```tsx
// ✅ Correct
<Button className="bg-teal text-white rounded-pill">
  Click Me
</Button>

// Use component
import { Button } from '@/components/ui/button'
<Button>Click Me</Button>
```

### Cards
- [ ] Use `rounded-sharp` (4px) for border radius
- [ ] Background: `bg-white`
- [ ] Shadow: `shadow-sm`
- [ ] Padding: `p-12` (48px) for header/content

```tsx
// ✅ Correct
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### Inputs & Textareas
- [ ] Border: `border-2 border-light-gray`
- [ ] Border radius: `rounded-sharp`
- [ ] Padding: `px-4 py-3`
- [ ] Font: `font-serif`
- [ ] Focus: `focus-visible:border-teal`
- [ ] Placeholder: `placeholder:text-cool-gray`

```tsx
// ✅ Correct
<Input 
  className="border-2 border-light-gray rounded-sharp"
  placeholder="Enter text"
/>

// Use component
import { Input } from '@/components/ui/input'
<Input placeholder="Enter text" />
```

### Badges
- [ ] Border radius: `rounded-pill`
- [ ] Font: `font-sans text-[11px] font-bold uppercase`
- [ ] Letter spacing: `tracking-[0.005em]`
- [ ] Padding: `px-3 py-1`

```tsx
// ✅ Correct
<Badge variant="student">Student</Badge>
<Badge variant="staff">Staff</Badge>
```

### Tables
- [ ] Header: `bg-off-white`
- [ ] Header border: `border-b-2 border-light-gray`
- [ ] Row border: `border-b border-light-gray`
- [ ] Hover: `hover:bg-off-white`
- [ ] Cell padding: `px-4 py-4`
- [ ] Header font: `font-sans text-xs uppercase`

```tsx
// ✅ Correct
<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Name</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell>Value</TableCell>
    </TableRow>
  </TableBody>
</Table>
```

---

## 📐 Layout

### Container
- [ ] Max width: `1440px`
- [ ] Padding: `px-[120px]`
- [ ] Center: `mx-auto`

```tsx
// ✅ Correct
<div className="container mx-auto py-10">
  {/* Content */}
</div>
```

### Navbar
- [ ] Height: `h-20` (80px)
- [ ] Background: `bg-white`
- [ ] Border: `border-b border-light-gray`
- [ ] Padding: `px-[120px]`

```tsx
// ✅ Correct
<nav className="h-20 bg-white border-b border-light-gray">
  <div className="container px-[120px]">
    {/* Nav content */}
  </div>
</nav>
```

### Page Background
- [ ] Use `bg-off-white` for page backgrounds
- [ ] Use `bg-white` for card/content backgrounds

```tsx
// ✅ Correct
<div className="min-h-screen bg-off-white">
  <Card className="bg-white">
    {/* Content */}
  </Card>
</div>
```

---

## 📏 Spacing

### Base Unit: 8px

Use Tailwind spacing scale based on 8px:
- [ ] `p-1` = 4px (0.5 × 8)
- [ ] `p-2` = 8px (1 × 8)
- [ ] `p-3` = 12px (1.5 × 8)
- [ ] `p-4` = 16px (2 × 8)
- [ ] `p-6` = 24px (3 × 8)
- [ ] `p-8` = 32px (4 × 8)
- [ ] `p-12` = 48px (6 × 8)

### Common Patterns
```tsx
// Card padding
<CardHeader className="p-12">...</CardHeader>

// Button padding
<Button className="px-6 py-3">...</Button>

// Input padding
<Input className="px-4 py-3" />

// Section spacing
<div className="space-y-8">...</div>
```

---

## 🔲 Border Radius

### Sharp (4px)
Use for: Cards, Inputs, Textareas, Containers
```tsx
<Card className="rounded-sharp">...</Card>
<Input className="rounded-sharp" />
```

### Pill (9999px)
Use for: Buttons, Badges, Status indicators
```tsx
<Button className="rounded-pill">...</Button>
<Badge className="rounded-pill">...</Badge>
```

---

## 🌑 Shadows

### Small (`shadow-sm`)
Use for: Cards, subtle elevation
```tsx
<Card className="shadow-sm">...</Card>
```

### Medium (`shadow-md`)
Use for: Dropdowns, popovers
```tsx
<div className="shadow-md">...</div>
```

### Large (`shadow-lg`)
Use for: Modals, overlays
```tsx
<div className="modal-content shadow-lg">...</div>
```

---

## 🎯 Interactive States

### Hover States
- [ ] Buttons: `hover:bg-teal-dark hover:-translate-y-0.5`
- [ ] Links: `hover:text-teal-dark`
- [ ] Cards: `hover:bg-off-white` (optional)
- [ ] Table rows: `hover:bg-off-white`

### Focus States
- [ ] Inputs: `focus-visible:border-teal`
- [ ] Buttons: `focus-visible:outline-none`

### Disabled States
- [ ] Background: `disabled:bg-light-gray`
- [ ] Cursor: `disabled:cursor-not-allowed`
- [ ] Opacity: `disabled:opacity-50`

```tsx
// ✅ Correct
<Button 
  className="hover:bg-teal-dark hover:-translate-y-0.5"
  disabled={isLoading}
>
  Submit
</Button>

<Input 
  className="focus-visible:border-teal"
  disabled={isLocked}
/>
```

---

## ✅ Pre-Flight Checklist

Before committing new components or pages:

### Colors
- [ ] Used CSS variables (navy, teal, off-white, etc.)
- [ ] No hardcoded hex colors
- [ ] Proper status colors for badges

### Typography
- [ ] Headings use `font-sans`
- [ ] Body text uses `font-serif`
- [ ] Correct font sizes (h1: text-4xl, etc.)
- [ ] H1 has `tracking-[-0.005em]`

### Components
- [ ] Buttons use `rounded-pill`
- [ ] Cards use `rounded-sharp`
- [ ] Inputs have proper border and focus states
- [ ] Badges use correct variants

### Layout
- [ ] Container has `px-[120px]`
- [ ] Page background is `bg-off-white`
- [ ] Proper spacing (8px base unit)

### Interactive
- [ ] Hover states implemented
- [ ] Focus states visible
- [ ] Disabled states styled

---

## 🚫 Common Mistakes to Avoid

### ❌ Don't Do This
```tsx
// Hardcoded colors
<div className="bg-blue-500">...</div>

// Wrong font family
<h1 className="font-serif">Heading</h1>

// Wrong border radius
<Button className="rounded-md">Click</Button>

// Missing hover state
<button className="bg-teal">Click</button>

// Wrong spacing
<Card className="p-4">...</Card>
```

### ✅ Do This Instead
```tsx
// Use CSS variables
<div className="bg-teal">...</div>

// Correct font family
<h1 className="font-sans">Heading</h1>

// Correct border radius
<Button className="rounded-pill">Click</Button>

// Include hover state
<Button className="bg-teal hover:bg-teal-dark">Click</Button>

// Correct spacing
<Card className="p-12">...</Card>
```

---

## 📚 Quick Reference

### Import Statements
```tsx
// UI Components
import { Button } from '@/components/ui/button'
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Textarea } from '@/components/ui/textarea'
import { Badge } from '@/components/ui/badge'
import { Table, TableHeader, TableBody, TableRow, TableHead, TableCell } from '@/components/ui/table'
import { Label } from '@/components/ui/label'
```

### CSS Variables
```css
/* Available in globals.css */
var(--navy)
var(--teal)
var(--teal-dark)
var(--off-white)
var(--white)
var(--cool-gray)
var(--light-gray)
var(--purple)
var(--gold)
var(--green)
var(--red)
var(--amber)
```

---

**Last Updated:** February 2025  
**Version:** 1.0  
**Maintained by:** Cofactor Team
