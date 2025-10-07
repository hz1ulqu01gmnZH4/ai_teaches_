# Quick Start Guide
## Get Building in 5 Minutes

---

## 🎯 What to Build First: The MVP

Start with a single, polished lesson: **Chapter 1, Lesson 1: The NAND Gate**

This will establish:
- ✅ Animation system working
- ✅ Interactive simulation
- ✅ Visual style locked in
- ✅ Content template for future lessons

---

## ⚡ Fastest Path to First Demo

### Step 1: Initialize Project (2 minutes)

```bash
# Create React + TypeScript project
npm create vite@latest nand-to-tetris-interactive -- --template react-ts
cd nand-to-tetris-interactive

# Install core dependencies
npm install framer-motion zustand

# Install Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Start dev server
npm run dev
```

### Step 2: Configure Tailwind (1 minute)

Edit `tailwind.config.js`:
```js
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        'bg-dark': '#0a0e27',
        'bg-light': '#1a1f3a',
        'accent-blue': '#58a6ff',
        'accent-orange': '#f0883e',
        'signal-high': '#ffd700',
        'signal-low': '#4a9eff',
      }
    },
  },
  plugins: [],
}
```

Edit `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  @apply bg-bg-dark text-gray-100;
  font-family: 'Inter', system-ui, sans-serif;
}
```

### Step 3: Create First Animation (10 minutes)

Create `src/components/NandGateDemo.tsx`:

```typescript
import { motion } from 'framer-motion';
import { useState } from 'react';

export function NandGateDemo() {
  const [inputA, setInputA] = useState(false);
  const [inputB, setInputB] = useState(false);

  const output = !(inputA && inputB);

  return (
    <div className="flex flex-col items-center justify-center min-h-screen gap-8">
      <motion.h1
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="text-4xl font-bold"
      >
        The NAND Gate
      </motion.h1>

      <motion.div
        initial={{ scale: 0.8, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        transition={{ delay: 0.3 }}
        className="relative"
      >
        {/* Gate body */}
        <svg width="200" height="150" viewBox="0 0 200 150">
          <path
            d="M 20 30 L 20 120 L 120 120 Q 160 120 160 75 Q 160 30 120 30 Z"
            fill="#1a1f3a"
            stroke="#58a6ff"
            strokeWidth="2"
          />
          <circle
            cx="170"
            cy="75"
            r="8"
            fill="#1a1f3a"
            stroke="#58a6ff"
            strokeWidth="2"
          />

          {/* Input A */}
          <line
            x1="0"
            y1="50"
            x2="20"
            y2="50"
            stroke={inputA ? '#ffd700' : '#4a9eff'}
            strokeWidth="3"
          />
          <text x="5" y="45" fill="#fff" fontSize="14">A</text>

          {/* Input B */}
          <line
            x1="0"
            y1="100"
            x2="20"
            y2="100"
            stroke={inputB ? '#ffd700' : '#4a9eff'}
            strokeWidth="3"
          />
          <text x="5" y="115" fill="#fff" fontSize="14">B</text>

          {/* Output */}
          <line
            x1="178"
            y1="75"
            x2="200"
            y2="75"
            stroke={output ? '#ffd700' : '#4a9eff'}
            strokeWidth="3"
          />
          <text x="185" y="70" fill="#fff" fontSize="14">out</text>

          {/* NAND label */}
          <text
            x="70"
            y="80"
            fill="#58a6ff"
            fontSize="20"
            fontWeight="bold"
          >
            NAND
          </text>
        </svg>
      </motion.div>

      {/* Controls */}
      <div className="flex gap-6">
        <button
          onClick={() => setInputA(!inputA)}
          className={`px-6 py-3 rounded-lg font-semibold transition-colors ${
            inputA
              ? 'bg-signal-high text-black'
              : 'bg-signal-low text-white'
          }`}
        >
          Input A: {inputA ? '1' : '0'}
        </button>
        <button
          onClick={() => setInputB(!inputB)}
          className={`px-6 py-3 rounded-lg font-semibold transition-colors ${
            inputB
              ? 'bg-signal-high text-black'
              : 'bg-signal-low text-white'
          }`}
        >
          Input B: {inputB ? '1' : '0'}
        </button>
      </div>

      {/* Output display */}
      <motion.div
        key={String(output)}
        initial={{ scale: 1.2 }}
        animate={{ scale: 1 }}
        className={`text-2xl font-bold px-8 py-4 rounded-lg ${
          output
            ? 'bg-signal-high text-black'
            : 'bg-signal-low text-white'
        }`}
      >
        Output: {output ? '1' : '0'}
      </motion.div>

      {/* Truth table */}
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        transition={{ delay: 0.6 }}
        className="mt-8"
      >
        <h3 className="text-xl font-semibold mb-4">Truth Table</h3>
        <table className="border-collapse border border-accent-blue">
          <thead>
            <tr>
              <th className="border border-accent-blue px-4 py-2">A</th>
              <th className="border border-accent-blue px-4 py-2">B</th>
              <th className="border border-accent-blue px-4 py-2">out</th>
            </tr>
          </thead>
          <tbody>
            {[
              [false, false, true],
              [false, true, true],
              [true, false, true],
              [true, true, false],
            ].map(([a, b, out], i) => (
              <tr
                key={i}
                className={
                  inputA === a && inputB === b
                    ? 'bg-accent-blue bg-opacity-20'
                    : ''
                }
              >
                <td className="border border-accent-blue px-4 py-2 text-center">
                  {a ? '1' : '0'}
                </td>
                <td className="border border-accent-blue px-4 py-2 text-center">
                  {b ? '1' : '0'}
                </td>
                <td className="border border-accent-blue px-4 py-2 text-center">
                  {out ? '1' : '0'}
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </motion.div>
    </div>
  );
}
```

Update `src/App.tsx`:
```typescript
import { NandGateDemo } from './components/NandGateDemo';

function App() {
  return <NandGateDemo />;
}

export default App;
```

### Step 4: Run and Test

```bash
npm run dev
# Open http://localhost:5173
```

You should see:
- ✅ Animated NAND gate
- ✅ Interactive input toggles
- ✅ Real-time output updates
- ✅ Highlighted truth table row
- ✅ Smooth animations

---

## 🎨 Next Steps

### Immediate (Day 1)
1. Add signal flow animation (particles along wires)
2. Create animated introduction sequence
3. Add narration text boxes

### Short-term (Week 1)
1. Build HDL parser for NAND chip
2. Add code editor component
3. Create first challenge: "Build a NOT gate"

### Medium-term (Month 1)
1. Complete all Chapter 1 lessons
2. Build circuit builder sandbox
3. Add test harness for challenges

---

## 📚 Key Files to Create

### Core Components
```
src/
├── components/
│   ├── gates/
│   │   ├── NandGate.tsx
│   │   ├── Gate.tsx (generic)
│   │   └── Wire.tsx
│   ├── animation/
│   │   ├── Scene.tsx
│   │   └── AnimatedText.tsx
│   ├── controls/
│   │   ├── InputToggle.tsx
│   │   └── AnimationControls.tsx
│   └── display/
│       ├── TruthTable.tsx
│       └── OutputDisplay.tsx
```

### Simulation Engine
```
src/
├── engines/
│   ├── simulation/
│   │   ├── gates.ts        # Logic functions
│   │   └── evaluate.ts     # Circuit evaluator
```

### Example `gates.ts`:
```typescript
export const NAND = (a: boolean, b: boolean): boolean => {
  return !(a && b);
};

export const NOT = (a: boolean): boolean => {
  return NAND(a, a);
};

export const AND = (a: boolean, b: boolean): boolean => {
  return NOT(NAND(a, b));
};

export const OR = (a: boolean, b: boolean): boolean => {
  return NAND(NOT(a), NOT(b));
};
```

---

## 🚀 Development Tips

### Hot Reload
Vite provides instant hot reload - changes appear immediately.

### TypeScript
Use strict mode for better type safety:
```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### Component Organization
- One component per file
- Co-locate styles with components
- Use named exports for better tree-shaking

### Animation Performance
- Use `transform` and `opacity` for animations (GPU accelerated)
- Avoid animating `width`, `height`, `top`, `left`
- Use `will-change` sparingly

### State Management
Start simple with `useState`, add Zustand when you need:
- Global state
- State shared across routes
- Complex derived state

---

## 🎯 Success Criteria for MVP

Your first demo is ready when you have:

- ✅ One complete, polished lesson
- ✅ Smooth animations that explain the concept
- ✅ Interactive simulation with real-time feedback
- ✅ Clean, beautiful visual design
- ✅ Mobile responsive (works on tablets)
- ✅ No bugs or glitches

**Time estimate**: 1-2 weeks for a solo developer

---

## 🔥 Pro Tips

1. **Start Visual**: Make it look beautiful first, functionality later
2. **Animate Early**: Get the animation system working ASAP
3. **Test on Real Devices**: Don't just use desktop browser
4. **Show Early, Show Often**: Share demos for feedback
5. **Keep It Simple**: MVP means minimum - resist feature creep

---

## 📦 Additional Libraries (Install as Needed)

### For Circuit Rendering
```bash
npm install d3-force          # Force-directed layout
npm install dagre              # Graph layout
```

### For Code Editor
```bash
npm install @monaco-editor/react
```

### For 3D (Phase 2)
```bash
npm install three @react-three/fiber @react-three/drei
```

### For Animations (Phase 2)
```bash
npm install gsap
```

---

## 🐛 Common Issues

### Vite + Framer Motion
If animations don't work, check that you're importing from the correct package:
```typescript
import { motion } from 'framer-motion'; // ✅
import { motion } from 'framer-motion/dist/framer-motion'; // ❌
```

### TypeScript Errors
If you get type errors with SVG:
```typescript
declare module '*.svg' {
  const content: string;
  export default content;
}
```

### Hot Reload Issues
Clear Vite cache if things get stuck:
```bash
rm -rf node_modules/.vite
npm run dev
```

---

## 📊 Checklist: First Week

- [ ] Project initialized with Vite
- [ ] Tailwind CSS configured
- [ ] Framer Motion working
- [ ] NAND gate component created
- [ ] Interactive inputs working
- [ ] Truth table displays correctly
- [ ] Animations smooth at 60fps
- [ ] Responsive on mobile
- [ ] Git repository created
- [ ] README updated with screenshots

---

## 🎉 You're Ready!

You now have everything you need to start building. Remember:

> **"Make one thing perfect, then build the next."**

Start with the NAND gate demo, make it beautiful, then expand from there.

Good luck! 🚀
