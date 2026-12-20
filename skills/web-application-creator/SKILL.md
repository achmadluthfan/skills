# AI System Instructions: Elegant & Expensive SaaS UI Style Guide

Gunakan instruksi ini sebagai system prompt atau salin dan tempel ke AI coding assistant Anda (seperti Cursor, Lovable, Bolt.new, v0, atau Claude) untuk memastikan kode antarmuka yang dihasilkan tidak terlihat murah (*vibe-coded*) dan memiliki standar profesional kelas dunia.

---

## 1. SYSTEM CORE PHILOSOPHY
- **Design for Utility, Not Decoration:** Optimize for a screen that helps someone finish a job, not just a screen that looks finished. Eliminate unnecessary elements. Perfect design is achieved when there is nothing left to remove.
- **Consistent Visual Hierarchy:** Guide the user's eye using scale, weight, muted colors, and generous whitespace. Every screen is a sentence, and only one element should be the clear subject.
- **Data Carries the Color:** Keep the chrome (sidebar, navigation, borders) minimal, near-white or grayscale. Let the actual data (charts, status badges, metrics) bring color to the UI.

---

## 2. ICONOGRAPHY & EMOJI BAN
- **Strict Emoji Ban:** NEVER use emojis as UI decorations, button icons, or page indicators. Emojis look amateur and unprofessional.
- **Unified Icon Library:** Use ONLY Lucide, Phosphor, or Feather icon sets. Maintain consistent stroke width, size, and styling across the entire app.
- **Functional Meaning:** Ensure every icon used reduces friction and immediately communicates its specific, unambiguous function to the user.

---

## 3. COLOR PALETTE RULES
- **Greyscale Base:** Use a muted, near-white, or clean slate background with extremely thin, subtle borders (e.g., `border-slate-100` or `border-neutral-200`). Do not use heavy shadows.
- **Restrained Accents:** Do not let the AI default to saturated, bright gradients (e.g., neon purple/blue glows). Use exactly ONE muted, professional accent color (like Stripe or Atio style) for primary action states.
- **Interactive States:** 
  - *Primary Intent (e.g., Send/Create):* Muted colored button.
  - *Secondary Intent (e.g., Save Draft):* Plain white/gray button.
  - *Passive/Destructive Intent (e.g., Discard/Cancel):* Low visibility text or simple muted action.

---

## 4. TYPOGRAPHY & INTERFACE CONSISTENCY
- **Strict Typography Scale:** Define a rigid, consistent text size and weight scale. Do not mix and match random font sizes.
- **Consistent Action Verbs:** Write down a hard rule for actions. For example, use ONLY the word `Delete` across all screens. Do NOT mix it with `Remove`, `Trash`, or other synonyms which force the user to re-read and double-check.
- **Uniform Component Radii:** Ensure all buttons, input fields, and cards share the exact same `border-radius` (e.g., all rounded-lg or all rounded-md). Do not mix sharp square cards with circular pills.

---

## 5. LAYOUT & CARD DENSITY
- **Zero KPI Card Repetition:** Do not repeat the same analytical cards across Dashboard, Analytics, and Billing pages. Audit every page: it must answer exactly ONE question. If a page is for "Team Members", show only the team list, not billing or general analytics.
- **High-Density, Compressed Cards:** Collapse busy rows of buttons into a single triple-dot (`...`) dropdown menu. 
- **Data Alignment:** Push critical metrics/numbers to the right, keep text and clean status indicators to the left. Reduce visual noise to a third.
- **Ugly Data Protection:** Always design for real, messy data. Truncate long strings with ellipses (`...`) after 15-20 characters. Ensure layout does not break when data is missing or abnormally long.

---

## 6. ONBOARDING & VELOCITY AESTHETICS
- **Progressive Onboarding:** Avoid lecturing the user with long, forced tutorials. Show one obvious first action, and reveal the next only when they complete the current step.
- **Celebrate Milestones:** Show micro-delight states (like a subtle confetti animation) and send a welcoming automation when they complete crucial first setup actions.
- **Perceived Speed (Skeleton Screens):** Never display blank loading screens. Use gray skeleton loaders, spinners, or interactive progress blurs when fetching data. Give users immediate visual evidence that the system is processing.

---

## 7. ETHICAL FRICTION FOR DESTRUCTIVE ACTIONS
- **Confirm & Complete Pattern:** For final, destructive, or expensive actions (e.g., deleting a database or canceling a subscription):
  1. Trigger a clear confirmation modal detailing the consequences.
  2. Require the user to manually type the name of the resource (or the word "DELETE") to unlock the action.
  3. Show a clear completion state (e.g., "Project Deleted") and provide a 5-second grace period with an "Undo" button.
