# Technology Stack & Architecture
## Detailed Technical Implementation Guide

---

## 🎯 Technology Decisions

### Frontend Framework: **React 18+ with TypeScript**
**Why:**
- Component-based architecture perfect for reusable circuit elements
- Strong ecosystem for animation libraries
- TypeScript ensures type safety for complex circuit logic
- React 18 concurrent features for smooth animations
- Excellent developer tooling

**Alternatives Considered:**
- Vue 3: Good, but smaller ecosystem for animation
- Svelte: Excellent performance, but less mature for complex apps
- Solid.js: Fastest, but smaller community

---

## 📦 Core Dependencies

### Essential Packages
```json
{
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "typescript": "^5.5.0",

    "framer-motion": "^11.0.0",
    "three": "^0.165.0",
    "@react-three/fiber": "^8.16.0",
    "@react-three/drei": "^9.105.0",
    "gsap": "^3.12.0",

    "zustand": "^4.5.0",
    "immer": "^10.0.0",

    "@monaco-editor/react": "^4.6.0",

    "tailwindcss": "^3.4.0",
    "@headlessui/react": "^2.0.0",
    "clsx": "^2.1.0",
    "tailwind-merge": "^2.3.0",

    "react-router-dom": "^6.23.0",
    "react-hot-toast": "^2.4.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.0",
    "vite": "^5.2.0",
    "vitest": "^1.6.0",
    "@testing-library/react": "^15.0.0",
    "playwright": "^1.44.0",
    "eslint": "^8.57.0",
    "prettier": "^3.2.0"
  }
}
```

---

## 🎨 Animation Stack

### 1. Framer Motion (UI Animations)
```typescript
// Smooth page transitions, UI interactions
import { motion, AnimatePresence } from 'framer-motion';

// Example: Gate fade-in
<motion.div
  initial={{ opacity: 0, scale: 0.8 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ duration: 0.6, ease: [0.43, 0.13, 0.23, 0.96] }}
>
  <Gate type="NAND" />
</motion.div>
```

**Use Cases:**
- Page transitions
- Component mount/unmount
- Interactive hover states
- Layout shifts
- Gesture animations

### 2. GSAP (Complex Timeline Animations)
```typescript
// Scripted teaching animations with precise control
import gsap from 'gsap';

// Example: Signal propagation
gsap.timeline()
  .to('.signal', { x: 100, duration: 0.5 })
  .to('.gate', { fill: '#ffd700', duration: 0.2 }, '-=0.2')
  .to('.output-signal', { opacity: 1, duration: 0.3 });
```

**Use Cases:**
- Teaching animations (scripted lessons)
- Signal propagation through circuits
- Complex multi-element choreography
- Synchronized animations with narration
- Rewind/pause/play controls

### 3. Three.js + React Three Fiber (3D Visualization)
```typescript
// 3D circuit visualization
import { Canvas } from '@react-three/fiber';
import { OrbitControls } from '@react-three/drei';

<Canvas>
  <OrbitControls />
  <Circuit3D />
</Canvas>
```

**Use Cases:**
- Isometric circuit views
- Layered chip visualization
- 3D gate models
- Camera animations for storytelling
- Future: VR mode

### 4. Custom Manim-Inspired Engine
```typescript
// Declarative animation API for math/CS concepts
class Animation {
  scene: Scene;

  async play() {
    await this.fadeIn(truthTable, { duration: 0.5 });
    await this.morph(nandGate, orGate, { duration: 1.5 });
    await this.highlight(outputWire, { color: 'gold' });
  }
}
```

**Use Cases:**
- Boolean algebra transformations
- Truth table animations
- Mathematical notation
- Diagram morphing

---

## 🔌 State Management

### Zustand (Lightweight, Modern)
```typescript
interface CircuitStore {
  gates: Gate[];
  wires: Wire[];
  signals: SignalState;
  addGate: (gate: Gate) => void;
  simulate: () => void;
}

const useCircuitStore = create<CircuitStore>((set) => ({
  gates: [],
  wires: [],
  signals: {},
  addGate: (gate) => set((state) => ({
    gates: [...state.gates, gate]
  })),
  simulate: () => {
    // Run simulation logic
  }
}));
```

**Why Zustand:**
- No boilerplate (vs Redux)
- React hooks-based
- Excellent TypeScript support
- Can integrate with Immer for immutable updates

**Store Structure:**
```
stores/
├── circuitStore.ts     # Circuit builder state
├── simulatorStore.ts   # Simulation engine state
├── progressStore.ts    # User progress, challenges
├── uiStore.ts          # UI state (modals, panels)
└── animationStore.ts   # Animation playback state
```

---

## 🔧 Circuit Simulation Engine

### Architecture
```
simulation/
├── parser/
│   ├── hdl-lexer.ts           # Tokenize HDL code
│   ├── hdl-parser.ts          # Parse to AST
│   └── hdl-validator.ts       # Semantic analysis
├── evaluator/
│   ├── logic-evaluator.ts     # Boolean logic evaluation
│   ├── signal-propagation.ts  # Event-driven simulation
│   └── clock-manager.ts       # Clock cycles for sequential
├── chips/
│   ├── builtin-chips.ts       # Primitive gates (NAND, DFF)
│   ├── chip-registry.ts       # User-defined chips
│   └── chip-hierarchy.ts      # Dependency resolution
└── testing/
    ├── test-runner.ts         # Run .tst files
    ├── comparator.ts          # Compare output vs expected
    └── test-harness.ts        # Visual test feedback
```

### HDL Parser Implementation
```typescript
// Simple recursive descent parser
interface ChipAST {
  name: string;
  inputs: Pin[];
  outputs: Pin[];
  parts: Part[];
}

class HDLParser {
  parse(code: string): ChipAST {
    const tokens = this.lex(code);
    return this.parseChip(tokens);
  }

  private parseChip(tokens: Token[]): ChipAST {
    // CHIP name { ... }
    // IN inputs;
    // OUT outputs;
    // PARTS: part connections;
  }
}
```

### Signal Propagation
```typescript
// Event-driven simulation (not clock-based initially)
class SignalPropagator {
  private queue: Event[] = [];

  propagate(wire: Wire, value: boolean) {
    // Add to event queue
    this.queue.push({ wire, value, time: this.currentTime });

    // Process queue until stable
    while (this.queue.length > 0) {
      const event = this.queue.shift()!;
      this.processEvent(event);
    }
  }

  private processEvent(event: Event) {
    // Update connected gates
    // Add new events if outputs change
  }
}
```

---

## 🎮 Code Editor Integration

### Monaco Editor (VSCode Engine)
```typescript
import Editor from '@monaco-editor/react';

<Editor
  height="400px"
  defaultLanguage="hdl"
  theme="vs-dark"
  value={code}
  onChange={handleCodeChange}
  options={{
    minimap: { enabled: false },
    fontSize: 14,
    lineNumbers: 'on',
    scrollBeyondLastLine: false,
    automaticLayout: true,
  }}
/>
```

### Custom HDL Language Support
```typescript
// Register custom language
monaco.languages.register({ id: 'hdl' });

monaco.languages.setMonarchTokensProvider('hdl', {
  keywords: ['CHIP', 'IN', 'OUT', 'PARTS', 'BUILTIN', 'CLOCKED'],
  operators: ['=', ',', ';', ':', '(', ')', '[', ']'],
  tokenizer: {
    root: [
      [/[A-Z][a-zA-Z0-9]*/, 'keyword'],
      [/[a-z][a-zA-Z0-9]*/, 'identifier'],
      // ... more rules
    ]
  }
});
```

### Live Error Feedback
```typescript
// Real-time linting
function validateHDL(code: string): Diagnostic[] {
  const errors: Diagnostic[] = [];

  try {
    const ast = parser.parse(code);
    const validationErrors = validator.validate(ast);
    errors.push(...validationErrors);
  } catch (e) {
    errors.push({
      severity: 'error',
      message: e.message,
      range: e.range
    });
  }

  return errors;
}

// Set markers in editor
monaco.editor.setModelMarkers(model, 'hdl', diagnostics);
```

---

## 🎨 Visualization System

### SVG Circuit Renderer
```typescript
// Declarative SVG generation
interface CircuitLayoutEngine {
  layout(chip: Chip): LayoutResult;
}

// Force-directed graph layout for automatic positioning
class ForceLayoutEngine implements CircuitLayoutEngine {
  layout(chip: Chip): LayoutResult {
    // D3-style force simulation
    const simulation = this.createSimulation(chip);
    simulation.run(iterations: 100);
    return simulation.getPositions();
  }
}

// Render with React
function CircuitSVG({ chip, layout }: Props) {
  return (
    <svg viewBox="0 0 800 600">
      {chip.gates.map(gate => (
        <Gate key={gate.id} position={layout[gate.id]} />
      ))}
      {chip.wires.map(wire => (
        <Wire key={wire.id} path={layout.wirePaths[wire.id]} />
      ))}
    </svg>
  );
}
```

### Animated Signal Flow
```typescript
// Particle system for signal visualization
class SignalParticle {
  position: Vec2;
  velocity: Vec2;
  color: string;

  update(dt: number) {
    this.position.add(this.velocity.scale(dt));
  }

  render(ctx: CanvasRenderingContext2D) {
    ctx.fillStyle = this.color;
    ctx.beginPath();
    ctx.arc(this.position.x, this.position.y, 3, 0, Math.PI * 2);
    ctx.fill();
  }
}

// Spawn particles on wire activation
function onWireActivated(wire: Wire) {
  const particle = new SignalParticle({
    position: wire.start,
    velocity: wire.direction,
    color: wire.value ? '#ffd700' : '#4a9eff'
  });
  particleSystem.add(particle);
}
```

### 3D Circuit Visualization
```typescript
// Three.js components
function Gate3D({ type, position }: Props) {
  return (
    <group position={position}>
      <Box args={[1, 1, 0.2]}>
        <meshStandardMaterial color="#3a4a5a" />
      </Box>
      <Text position={[0, 0, 0.11]} fontSize={0.2}>
        {type}
      </Text>
    </group>
  );
}

function Circuit3D({ chip }: Props) {
  return (
    <group>
      {chip.gates.map((gate, i) => (
        <Gate3D key={i} type={gate.type} position={[i * 2, 0, 0]} />
      ))}
    </group>
  );
}
```

---

## 🏗️ Project Structure

```
nand-to-tetris-interactive/
├── public/
│   ├── assets/
│   │   ├── images/
│   │   ├── fonts/
│   │   └── audio/           # Optional: sound effects
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── animation/
│   │   │   ├── Scene.tsx
│   │   │   ├── AnimatedGate.tsx
│   │   │   ├── AnimatedWire.tsx
│   │   │   ├── Timeline.tsx
│   │   │   └── AnimationControls.tsx
│   │   ├── circuit/
│   │   │   ├── CircuitCanvas.tsx
│   │   │   ├── Gate.tsx
│   │   │   ├── Wire.tsx
│   │   │   ├── Pin.tsx
│   │   │   ├── TruthTable.tsx
│   │   │   └── CircuitBuilder.tsx
│   │   ├── editor/
│   │   │   ├── HDLEditor.tsx
│   │   │   ├── OutputPanel.tsx
│   │   │   ├── ErrorDisplay.tsx
│   │   │   └── TestRunner.tsx
│   │   ├── lessons/
│   │   │   ├── LessonLayout.tsx
│   │   │   ├── AnimationTheater.tsx
│   │   │   ├── InteractiveDemo.tsx
│   │   │   └── ChallengeCard.tsx
│   │   ├── ui/
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Modal.tsx
│   │   │   ├── Tooltip.tsx
│   │   │   └── ProgressBar.tsx
│   │   └── layout/
│   │       ├── Header.tsx
│   │       ├── Sidebar.tsx
│   │       ├── ChapterNav.tsx
│   │       └── Footer.tsx
│   ├── engines/
│   │   ├── animation/
│   │   │   ├── core.ts
│   │   │   ├── primitives.ts
│   │   │   ├── easing.ts
│   │   │   ├── timeline.ts
│   │   │   └── camera.ts
│   │   ├── simulation/
│   │   │   ├── parser/
│   │   │   │   ├── lexer.ts
│   │   │   │   ├── parser.ts
│   │   │   │   └── validator.ts
│   │   │   ├── evaluator/
│   │   │   │   ├── logic.ts
│   │   │   │   ├── signals.ts
│   │   │   │   └── clock.ts
│   │   │   ├── chips/
│   │   │   │   ├── builtin.ts
│   │   │   │   ├── registry.ts
│   │   │   │   └── hierarchy.ts
│   │   │   └── testing/
│   │   │       ├── test-runner.ts
│   │   │       └── comparator.ts
│   │   └── renderer/
│   │       ├── svg-renderer.ts
│   │       ├── canvas-renderer.ts
│   │       ├── layout-engine.ts
│   │       └── particle-system.ts
│   ├── content/
│   │   ├── chapters/
│   │   │   ├── ch01-boolean-logic/
│   │   │   │   ├── index.tsx
│   │   │   │   ├── lessons/
│   │   │   │   │   ├── 01-nand-gate.tsx
│   │   │   │   │   ├── 02-basic-gates.tsx
│   │   │   │   │   └── 03-multiplexers.tsx
│   │   │   │   ├── challenges/
│   │   │   │   │   ├── not-gate.ts
│   │   │   │   │   ├── and-gate.ts
│   │   │   │   │   └── or-gate.ts
│   │   │   │   └── animations/
│   │   │   │       ├── nand-universality.ts
│   │   │   │       └── gate-composition.ts
│   │   │   ├── ch02-boolean-arithmetic/
│   │   │   └── ... (ch03-ch12)
│   │   └── metadata.ts
│   ├── stores/
│   │   ├── circuitStore.ts
│   │   ├── simulatorStore.ts
│   │   ├── progressStore.ts
│   │   ├── uiStore.ts
│   │   └── animationStore.ts
│   ├── hooks/
│   │   ├── useCircuitSimulation.ts
│   │   ├── useAnimation.ts
│   │   ├── useProgress.ts
│   │   └── useKeyboard.ts
│   ├── utils/
│   │   ├── hdl-types.ts
│   │   ├── circuit-utils.ts
│   │   ├── math-utils.ts
│   │   └── color-utils.ts
│   ├── styles/
│   │   ├── globals.css
│   │   └── animations.css
│   ├── types/
│   │   ├── circuit.ts
│   │   ├── animation.ts
│   │   └── content.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── router.tsx
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── API.md
│   ├── CONTRIBUTING.md
│   └── HDL_SPEC.md
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── .eslintrc.js
├── .prettierrc
└── README.md
```

---

## 🔐 Type Definitions

### Circuit Types
```typescript
// types/circuit.ts

type LogicValue = boolean | null; // null = uninitialized

interface Pin {
  id: string;
  name: string;
  width: number; // 1 for single bit, 16 for bus
}

interface Gate {
  id: string;
  type: 'NAND' | 'NOT' | 'AND' | 'OR' | 'XOR' | 'MUX' | 'DMUX' | 'DFF' | string;
  inputs: Record<string, Wire>;
  outputs: Record<string, Wire>;
  position?: Vec2;
}

interface Wire {
  id: string;
  from: { gateId: string; pinName: string };
  to: { gateId: string; pinName: string };
  value: LogicValue | LogicValue[]; // Array for buses
  width: number;
}

interface Chip {
  name: string;
  inputs: Pin[];
  outputs: Pin[];
  gates: Gate[];
  wires: Wire[];
}

interface Circuit {
  chips: Map<string, Chip>;
  rootChip: string;
}
```

### Animation Types
```typescript
// types/animation.ts

interface AnimationConfig {
  duration: number;
  easing: EasingFunction;
  delay?: number;
}

type EasingFunction = (t: number) => number;

interface Transform {
  x?: number;
  y?: number;
  scale?: number;
  rotation?: number;
  opacity?: number;
}

interface AnimationStep {
  target: string | Element;
  from: Transform;
  to: Transform;
  config: AnimationConfig;
}

interface Timeline {
  steps: AnimationStep[];
  currentTime: number;
  duration: number;
  isPlaying: boolean;
}
```

---

## 🚀 Performance Optimization

### Code Splitting
```typescript
// Lazy load chapters
const Chapter1 = lazy(() => import('./content/chapters/ch01-boolean-logic'));
const Chapter2 = lazy(() => import('./content/chapters/ch02-boolean-arithmetic'));

// Route-based splitting
<Suspense fallback={<LoadingSpinner />}>
  <Routes>
    <Route path="/ch1" element={<Chapter1 />} />
    <Route path="/ch2" element={<Chapter2 />} />
  </Routes>
</Suspense>
```

### Canvas Optimization
```typescript
// Use OffscreenCanvas for background rendering
const offscreen = new OffscreenCanvas(800, 600);
const ctx = offscreen.getContext('2d')!;

// Render in worker
worker.postMessage({ canvas: offscreen }, [offscreen]);
```

### Memoization
```typescript
// Memo expensive circuit layouts
const CircuitDiagram = memo(({ chip }: Props) => {
  const layout = useMemo(() => layoutEngine.layout(chip), [chip]);
  return <CircuitSVG layout={layout} />;
});

// Memo simulation results
const SimulationOutput = memo(({ inputs }: Props) => {
  const outputs = useMemo(() => simulator.run(inputs), [inputs]);
  return <OutputPanel outputs={outputs} />;
});
```

---

## 🧪 Testing Strategy

### Unit Tests (Vitest)
```typescript
// Test HDL parser
describe('HDLParser', () => {
  it('parses NAND chip correctly', () => {
    const code = `CHIP Nand { IN a, b; OUT out; PARTS: ... }`;
    const ast = parser.parse(code);
    expect(ast.name).toBe('Nand');
    expect(ast.inputs).toHaveLength(2);
  });
});

// Test logic evaluator
describe('LogicEvaluator', () => {
  it('NAND gate truth table', () => {
    expect(evaluator.nand(false, false)).toBe(true);
    expect(evaluator.nand(true, true)).toBe(false);
  });
});
```

### Integration Tests
```typescript
// Test full circuit simulation
describe('Circuit Simulation', () => {
  it('simulates NOT gate correctly', () => {
    const circuit = buildCircuit('Not');
    expect(simulate(circuit, { in: false })).toEqual({ out: true });
    expect(simulate(circuit, { in: true })).toEqual({ out: false });
  });
});
```

### E2E Tests (Playwright)
```typescript
// Test user workflow
test('complete Chapter 1 challenge', async ({ page }) => {
  await page.goto('/ch1/challenge/not-gate');
  await page.fill('.hdl-editor', 'CHIP Not { ... }');
  await page.click('button:has-text("Run Tests")');
  await expect(page.locator('.test-results')).toContainText('All tests passed');
});
```

---

## 📊 Build Configuration

### Vite Config
```typescript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  build: {
    target: 'esnext',
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom', 'react-router-dom'],
          'animation-vendor': ['framer-motion', 'gsap'],
          '3d-vendor': ['three', '@react-three/fiber', '@react-three/drei'],
          'editor-vendor': ['@monaco-editor/react'],
        }
      }
    }
  },
  optimizeDeps: {
    include: ['three', 'gsap']
  }
});
```

---

## 🌐 Deployment

### Recommended Platforms
1. **Vercel** - Zero config, great DX, edge functions
2. **Netlify** - Similar to Vercel, excellent CI/CD
3. **GitHub Pages** - Free, simple static hosting
4. **Cloudflare Pages** - Fast global CDN

### Build Commands
```bash
# Development
npm run dev

# Production build
npm run build

# Preview production build
npm run preview

# Run tests
npm run test

# E2E tests
npm run test:e2e
```

---

## 📈 Monitoring & Analytics

### Performance Monitoring
```typescript
// Web Vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send to your analytics service
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

### User Analytics
```typescript
// Track learning progress
analytics.track('chapter_completed', {
  chapter: 1,
  time_spent: 1800,
  challenges_completed: 5
});

// Track engagement
analytics.track('animation_watched', {
  animation: 'nand-universality',
  completion_rate: 0.95
});
```

---

This tech stack provides a solid foundation for building a world-class interactive learning platform. The key is starting simple with the MVP and progressively enhancing based on user feedback.
