# 💸 SplitEase — Group Expense Splitter

A fully interactive single-page React-style app for splitting group expenses and calculating minimum settlements.

## 🚀 Features
- Add/remove group members with color-coded avatars
- Log expenses with category, payer, and custom split selection
- Real-time balance calculation per member (net: paid vs owed)
- Minimum settlements algorithm — calculates fewest transactions to settle all debts
- Mark settlements as paid
- Persistent storage with localStorage
- Demo data preloaded (Kalish, Jai, Priya trip scenario)
- Fully responsive, tab-based navigation

## 🛠️ Tech Stack
- Vanilla JavaScript (ES6 Classes — OOP pattern)
- HTML5 + CSS3
- localStorage for persistence
- Zero dependencies — open index.html directly

## 📦 Run Locally
Just open `index.html` in any browser. No build step needed.

## 🧠 Key Algorithms
- **Balance calculation**: O(n×m) — tracks paid vs owed per member across all expenses
- **Minimum settlements**: Greedy creditor-debtor matching algorithm to minimize transaction count

## 💡 Relevance
Demonstrates: OOP JavaScript, stateful UI management, algorithmic thinking, and real-world React-adjacent component patterns.
