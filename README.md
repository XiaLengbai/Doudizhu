# 🃏 斗地主 (Dou Di Zhu) - Fight the Landlord

A complete browser-based **斗地主** (Dou Di Zhu / Fight the Landlord) card game built with pure HTML, CSS, and JavaScript. Play against two AI opponents with full game rules.

## 🎮 How to Play

Open `index.html` in any modern web browser to start playing immediately.

### Game Rules

**斗地主** is the most popular card game in China, played with a 54-card deck (standard 52 + 2 jokers).

- **3 Players**: 1 Landlord (地主) vs 2 Farmers (农民)
- **Deal**: Each player gets 17 cards, 3 cards are set aside
- **Bidding**: Players bid to become the Landlord (1-3 points). The highest bidder becomes the Landlord and gets the 3 extra cards.
- **Goal**: The Landlord must be the first to empty their hand. Farmers win if either farmer goes out first.

### Card Combinations (from low to high)

| Type | Description | Example |
|------|-------------|---------|
| Single (单张) | One card | 3 |
| Pair (对子) | Two of the same rank | 5-5 |
| Triple (三张) | Three of the same rank | K-K-K |
| Triple + 1 (三带一) | Triple with a single kicker | 8-8-8-4 |
| Triple + Pair (三带二) | Triple with a pair kicker | J-J-J-6-6 |
| Straight (顺子) | 5+ consecutive singles | 3-4-5-6-7 |
| Straight Pairs (连对) | 3+ consecutive pairs | 4-4-5-5-6-6 |
| Airplane (飞机) | 2+ consecutive triples | 7-7-7-8-8-8 |
| Bomb (炸弹) | Four of a kind | Q-Q-Q-Q |
| Rocket (火箭) | Both jokers | 🃏-👑 |

**Bombs** can beat any regular combination. **Rocket** is the highest play and beats everything.

## 🎯 Features

- 🧠 **AI Opponents** with hand evaluation and strategic play
- 🎨 **Smooth Animations** for card selection and play
- 📱 **Responsive Design** - works on desktop and mobile
- 💡 **Hint System** - get suggestions for valid plays
- 🏆 **Scoring System** with persistent score tracking
- 🔄 **Restart** anytime

## 🖥️ Screenshot

```
┌─────────────────────────────────────────┐
│  🃏 斗地主          第1局  积分: 0  🔄  │
├─────────────────────────────────────────┤
│    🤖电脑A              🤖电脑B         │
│    农民                  农民           │
│                                         │
│         🎴 [地主牌-3张]                 │
│                                         │
│           👤 你 (地主)                  │
│   🂡 🂱 🃁 🂡 🂱 🃁 🂡 🂱 🃁 ...       │
│   [不出]  [💡提示]  [出牌]              │
└─────────────────────────────────────────┘
```

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/doudizhu.git

# Open in browser
open index.html
```

Or simply download `index.html` and open it in your browser — no dependencies required!

## 🛠️ Tech Stack

- **Vanilla HTML/CSS/JS** — Zero dependencies
- **CSS Animations** — Smooth card interactions
- **Pure Game Logic** — Complete Dou Di Zhu rule implementation

## 📄 License

MIT License — feel free to use, modify, and share!
