# 🎮 Mini Game Modal - Component Documentation

## Overview

A premium, cinematic mobile game modal for displaying quick info quizzes with a countdown timer. Features two modes: **Actor** and **Movie**, with smooth animations, glassmorphism effects, and coin reward animations.

---

## 🎨 Design Features

### Visual Design
- **Dark Cinematic UI**: Navy/dark gradient backgrounds (#1a1d2e → #0f1118)
- **Golden Accents**: #f59f0a (matches game theme)
- **Glassmorphism**: Blurred backdrop with semi-transparent overlays
- **Soft Shadows**: Multi-layer shadows for depth
- **Glow Effects**: Radial gradients and subtle inner shadows

### Layout
- **Centered rounded card** with 3xl border radius
- **Circular countdown timer** at top center
- **4-image grid** (2×2) with rounded corners
- **Optional close button** (X) at top right
- **Coin reward animation** above card
- **iPhone safe area compatible**

---

## 📦 Component Structure

### Main Components

#### 1. `MiniGameModal`
Primary modal component with all game logic and animations.

**Props:**
```typescript
interface MiniGameModalProps {
  isOpen: boolean;              // Controls modal visibility
  mode: 'actor' | 'movie';      // Game mode
  actorData?: ActorData;        // Actor mode data
  movieData?: MovieData;        // Movie mode data
  duration?: number;            // Timer duration (default: 10)
  coinReward?: number;          // Coin reward amount (default: 50)
  onClose: () => void;          // Close callback
  onComplete?: (success: boolean) => void; // Completion callback
}
```

**Actor Data:**
```typescript
interface ActorData {
  age: string;          // e.g., "45 years"
  height: string;       // e.g., "5'11\" (180cm)"
  weight: string;       // e.g., "172 lbs (78kg)"
  eyeColor: string;     // e.g., "Blue"
  images: string[];     // Array of 4 image URLs
}
```

**Movie Data:**
```typescript
interface MovieData {
  plot: string;         // Short plot description
  images: string[];     // Array of 4 image URLs
}
```

#### 2. `CircularTimer`
Animated countdown timer with color transitions.

**Props:**
```typescript
interface CircularTimerProps {
  duration: number;     // Total duration
  timeLeft: number;     // Current time remaining
  size?: number;        // Circle size (default: 80)
  strokeWidth?: number; // Border width (default: 6)
}
```

**Features:**
- Color transitions: Gold → Orange → Red
- Smooth SVG animations
- Glow effect that matches current color
- Animated number flip on each second

---

## 🎬 Animation States

### 1. **Enter** (300ms)
- Modal scales from 0.8 to 1
- Fades in from 0 to 1 opacity
- Background blur increases

### 2. **Active** (10 seconds default)
- Timer counts down
- Images fade in sequentially (0.1s stagger)
- Info cards slide up with fade

### 3. **Reward** (2 seconds)
- Coin badge scales from 0 with spring animation
- Card pulses (scale 1.02)
- Glow effect intensifies

### 4. **Exit** (400ms)
- Modal scales down to 0.9
- Fades out
- Background blur decreases

---

## 🎯 Usage Examples

### Actor Mode

```tsx
import { MiniGameModal } from './components/MiniGameModal';
import { useState } from 'react';

function Game() {
  const [showModal, setShowModal] = useState(false);

  const actorData = {
    age: '45 years',
    height: '5\'11" (180cm)',
    weight: '172 lbs (78kg)',
    eyeColor: 'Blue',
    images: [
      'https://example.com/image1.jpg',
      'https://example.com/image2.jpg',
      'https://example.com/image3.jpg',
      'https://example.com/image4.jpg',
    ],
  };

  return (
    <>
      <button onClick={() => setShowModal(true)}>
        Show Actor Quiz
      </button>

      <MiniGameModal
        isOpen={showModal}
        mode="actor"
        actorData={actorData}
        duration={10}
        coinReward={50}
        onClose={() => setShowModal(false)}
        onComplete={(success) => {
          console.log('Completed:', success);
          // Award coins, update progress, etc.
        }}
      />
    </>
  );
}
```

### Movie Mode

```tsx
function Game() {
  const [showModal, setShowModal] = useState(false);

  const movieData = {
    plot: 'A computer hacker learns from mysterious rebels about the true nature of his reality and his role in the war against its controllers.',
    images: [
      'https://example.com/scene1.jpg',
      'https://example.com/scene2.jpg',
      'https://example.com/scene3.jpg',
      'https://example.com/scene4.jpg',
    ],
  };

  return (
    <MiniGameModal
      isOpen={showModal}
      mode="movie"
      movieData={movieData}
      duration={15}
      coinReward={75}
      onClose={() => setShowModal(false)}
      onComplete={(success) => {
        if (success) {
          // Award coins
        }
      }}
    />
  );
}
```

---

## 🎨 Customization

### Color Scheme
All colors use the game's golden theme (#f59f0a). To customize:

```tsx
// In MiniGameModal.tsx
const primaryColor = '#f59f0a'; // Golden
const bgDark = '#1a1d2e';       // Dark navy
const bgDarker = '#0f1118';     // Darker navy
```

### Timer Colors
Modify in `CircularTimer.tsx`:

```typescript
const getColor = () => {
  if (progress > 0.5) return '#f59f0a';  // 50-100%: Golden
  if (progress > 0.25) return '#fb923c'; // 25-50%: Orange
  return '#ef4444';                       // 0-25%: Red
};
```

### Duration
Adjust default timer duration:

```tsx
<MiniGameModal duration={15} /> // 15 seconds instead of 10
```

---

## 📱 Responsive Design

### Breakpoints
- **Mobile**: 320px - 640px (default)
- **Tablet**: 640px+ (uses `sm:` classes)
- **Desktop**: 768px+ (uses `md:` classes)

### Safe Areas
- Automatically handles iPhone notches and bottom bars
- Padding: `p-4` on container
- Max width: `max-w-sm` (384px)

---

## 🎭 Component Breakdown

### Layout Structure

```
MiniGameModal
├── Blurred Backdrop (glassmorphism)
│   └── onClick: handleClose
├── Modal Card Container
│   ├── Coin Reward Animation (top, absolute)
│   ├── Gradient Background
│   ├── Glow Effects
│   ├── Close Button (X)
│   ├── Circular Timer
│   ├── Title & Description
│   └── Content
│       ├── Actor Mode
│       │   ├── 4-Image Grid (2×2)
│       │   └── Info Cards (Age, Height, Weight, Eyes)
│       └── Movie Mode
│           ├── 4-Image Grid (2×2)
│           └── Plot Card
```

### Actor Mode Layout

```
┌─────────────────────────────┐
│         [TIMER]             │ ← Circular countdown
│                             │
│      Quick Info             │ ← Title
│    10 seconds challenge     │ ← Subtitle
│                             │
│  ┌──────┐  ┌──────┐        │
│  │ Img1 │  │ Img2 │        │ ← 2×2 image grid
│  └──────┘  └──────┘        │
│  ┌──────┐  ┌──────┐        │
│  │ Img3 │  │ Img4 │        │
│  └──────┘  └──────┘        │
│                             │
│  ┌─────┐  ┌─────┐          │
│  │ Age │  │ Ht. │          │ ← Info cards
│  └─────┘  └─────┘          │
│  ┌─────┐  ┌─────┐          │
│  │ Wt. │  │ Eye │          │
│  └─────┘  └─────┘          │
└─────────────────────────────┘
```

### Movie Mode Layout

```
┌─────────────────────────────┐
│         [TIMER]             │ ← Circular countdown
│                             │
│      Quick Info             │ ← Title
│    10 seconds challenge     │ ← Subtitle
│                             │
│  ┌──────┐  ┌──────┐        │
│  │Scene1│  │Scene2│        │ ← 2×2 image grid
│  └──────┘  └──────┘        │
│  ┌──────┐  ┌──────┐        │
│  │Scene3│  │Scene4│        │
│  └──────┘  └──────┘        │
│                             │
│  ┌──────────────────┐      │
│  │ 📖 Plot          │      │ ← Plot description
│  │                  │      │
│  │ [Plot text...]   │      │
│  │                  │      │
│  └──────────────────┘      │
└─────────────────────────────┘
```

---

## 🎮 State Management

### Internal States

```typescript
type MiniGameState = 'enter' | 'active' | 'reward' | 'exit';

const [gameState, setGameState] = useState<MiniGameState>('enter');
const [timeLeft, setTimeLeft] = useState(duration);
const [showReward, setShowReward] = useState(false);
```

### State Flow

```
User Opens Modal
      ↓
   [ENTER] - 300ms entrance animation
      ↓
   [ACTIVE] - Countdown starts
      ↓
Time Reaches 0
      ↓
   [REWARD] - Show coin animation (2s)
      ↓
   [EXIT] - Exit animation (400ms)
      ↓
Modal Closes + onComplete(true)
```

### Early Close Flow

```
User Clicks X or Backdrop
      ↓
   [EXIT] - Exit animation (400ms)
      ↓
Modal Closes + onComplete(false)
```

---

## ✨ Advanced Features

### Coin Reward Animation
- Scales from 0 with spring animation
- Positioned absolutely above card
- Golden gradient background
- Glow effect using box-shadow
- Auto-dismisses after 2 seconds

### Glassmorphism Effect
```tsx
// Backdrop blur
backdrop-blur-md

// Card semi-transparency
bg-gradient-to-br from-[#1a1d2e] to-[#0f1118]

// Inner glow
shadow-[inset_0_0_60px_rgba(245,159,10,0.05)]
```

### Image Loading
- Sequential fade-in with stagger
- Border with golden accent
- Rounded corners (xl)
- Aspect ratio locked to square

---

## 🔧 Technical Details

### Dependencies
- `motion` (framer-motion) - Animations
- `lucide-react` - Icons (X, Coins)
- `react` - Component framework

### Performance
- Uses `AnimatePresence` for mount/unmount animations
- Cleanup timers on unmount
- Optimized re-renders with conditional rendering

### Accessibility
- Close button with hover states
- Backdrop click to close
- High contrast text
- Clear visual hierarchy

---

## 🚀 Integration with Game

### Trigger from HintBar

```tsx
import { useState } from 'react';
import { MiniGameModal } from './components/MiniGameModal';

function Game() {
  const [showMiniGame, setShowMiniGame] = useState(false);

  return (
    <>
      <HintBar
        onMiniQuiz={() => setShowMiniGame(true)}
        // ... other props
      />

      <MiniGameModal
        isOpen={showMiniGame}
        mode="actor"
        actorData={currentActorData}
        onClose={() => setShowMiniGame(false)}
        onComplete={(success) => {
          if (success) {
            setGold(prev => prev + 50);
          }
        }}
      />
    </>
  );
}
```

---

## 📸 Demo

To test the modal, use the demo component:

```tsx
import { MiniGameDemo } from './components/MiniGameDemo';

function App() {
  return <MiniGameDemo />;
}
```

This provides:
- Actor mode button
- Movie mode button
- Feature showcase
- Full interaction demo

---

## 🎯 Best Practices

1. **Always provide 4 images** for the grid
2. **Keep plot text concise** (2-3 sentences max)
3. **Use high-quality images** for better UX
4. **Set appropriate duration** based on content complexity
5. **Handle completion callback** to award coins/progress
6. **Test on multiple screen sizes** (320px to 768px+)

---

## 🐛 Troubleshooting

### Modal doesn't appear
- Check `isOpen` prop is `true`
- Verify data props match the selected mode
- Ensure z-index isn't conflicting

### Animations are choppy
- Check device performance
- Reduce animation complexity if needed
- Ensure no heavy re-renders during animation

### Images not loading
- Verify image URLs are valid
- Check CORS settings for external images
- Use Unsplash or similar reliable sources

---

## 📝 License

Part of the Actor Guessing Game project. All rights reserved.

---

**Created with ❤️ for premium mobile gaming experiences**
