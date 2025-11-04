```bash
/project
├─ public/                  # публичные файлы (favicon, index.html)
├─ src/
│  ├─ assets/               # spritesheets, sounds, tiled/level json
│  ├─ engine/               # обёртки для Excalibur, core systems
│  │  ├─ renderer/
│  │  ├─ ecs/               # минимальные ECS-компоненты/системы (гибрид)
│  │  └─ input/
│  ├─ scenes/               # сцены/уровни
│  ├─ entities/             # Player, Enemy, Projectile, Pickup ...
│  ├─ ui/                   # HUD, меню, настройки
│  ├─ levels/               # уровни в JSON/TS
│  ├─ services/             # save, audio, asset-loader
│  ├─ constants/            # константы: physics, config
│  ├─ index.ts              # инициализация игры (Excalibur init)
│  └─ main.css
├─ build/                   # output
├─ package.json
├─ tsconfig.json
├─ vite.config.ts
├─ .eslintrc.js
├─ .prettierrc
└─ README.md
```