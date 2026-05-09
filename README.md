# 🏎️ NITRO RUSH — Car Racing Game

A fast-paced browser car racing game. No dependencies, no build step — pure HTML/CSS/JS. Deploy anywhere in seconds.

## 🎮 Features

- 4 difficulty levels — Easy, Medium, Hard, Insane
- Nitro boost system with fuel bar
- Combo multiplier — dodge 3 cars in a row to increase combo
- Power-ups — Nitro refill ⚡, Shield 🛡️, 2x Score ✨
- Local leaderboard — top 5 scores saved in browser
- Crash particles and screen flash effects
- Mobile touch controls
- Speed lines and neon visual effects

## 🕹️ Controls

| Key | Action |
|-----|--------|
| ← / A | Move left |
| → / D | Move right |
| ↑ / W | Accelerate (hold) |
| SPACE | NITRO BOOST |
| P | Pause |
| ESC | Back to menu |

## 🚀 Deploy

### GitHub Pages (free, instant)
1. Push to GitHub
2. Go to repo Settings → Pages → Source: main branch → `/` root
3. Live at `https://yourusername.github.io/carracer`

### Vercel (free)
```bash
npx vercel --prod
```

### Netlify (free drag & drop)
- Go to netlify.com → drag the `carracer` folder → done

### Any static host
Just upload `index.html` — that's the entire game.

## 📁 Structure

```
carracer/
└── index.html    ← Entire game in one file
```

No node_modules. No build step. No dependencies.
