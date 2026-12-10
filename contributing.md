
# 🔥 Best Zapret Russia

<div align="center">

<!-- Надежный баннер (Shields.io) -->
<img src="https://img.shields.io/badge/Best_Zapret_Russia-Обход_блокировок_и_стабильный_доступ-1A0B0B?style=for-the-badge&logoColor=FFFFFF&labelColor=E63946" width="100%" height="60" />

<br><br>

<!-- Рабочие кнопки навигации -->
<a href="#about" style="text-decoration: none;"><img src="https://img.shields.io/badge/О_ПРОЕКТЕ-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>
<a href="#features" style="text-decoration: none;"><img src="https://img.shields.io/badge/ВОЗМОЖНОСТИ-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>
<a href="#architecture" style="text-decoration: none;"><img src="https://img.shields.io/badge/АРХИТЕКТУРА-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>
<a href="#tech-stack" style="text-decoration: none;"><img src="https://img.shields.io/badge/ТЕХНОЛОГИИ-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>
<a href="#screenshots" style="text-decoration: none;"><img src="https://img.shields.io/badge/СКРИНШОТ-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>
<a href="#contributing" style="text-decoration: none;"><img src="https://img.shields.io/badge/УЧАСТИЕ-E63946?style=for-the-badge&labelColor=1A0B0B" /></a>

<br><br>

<img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" />
<img src="https://img.shields.io/badge/Статус-Стабильно-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/Лицензия-MIT-2196F3?style=flat-square" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" />

</div>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ ABOUT -->
<a id="about"></a>

## 🎧 О проекте

**Best Zapret Russia** — это легковесное, открытое десктопное приложение для обхода блокировок и обеспечения стабильного доступа к ресурсам. Программа использует современные методы фрагментации пакетов и маскировки трафика, чтобы обходить DPI-фильтрацию без потери скорости.

Утилита создана для пользователей, которым нужен **надежный и простой инструмент** для обхода ограничений без сложной настройки. Запустил — и всё работает. Никаких скрытых процессов, телеметрии или платных подписок.

Всё работает локально на вашем компьютере. Программа не собирает данные, не требует прав администратора для базовых функций и автоматически подбирает оптимальные настройки под вашего интернет-провайдера.

<br>

<div align="center">
<a href="https://y.gy/7X9R" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/⬇_СКАЧАТЬ_ПОСЛЕДНЮЮ_ВЕРСИЮ-E63946?style=for-the-badge&logo=github&logoColor=white&labelColor=1A0B0B" height="45" />
</a>
</div>

<br>

> **Now Loading:** `Статус: Подключено` · `Скорость: 100 Mbps` · `Обход DPI: Вкл` · `Пинг: 12 ms`

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ FEATURES -->
<a id="features"></a>

## ✨ Возможности

<table>
<tr>
<td align="center" width="25%">

### 🚀
**Обход DPI**

Современные методы фрагментации пакетов и маскировки трафика для обхода блокировок на уровне провайдера.

</td>
<td align="center" width="25%">

### ⚡
**Высокая скорость**

Не снижает скорость соединения. Работает на уровне сетевых пакетов, не создавая узких мест.

</td>
<td align="center" width="25%">

### 🛡️
**Безопасность**

Не собирает данные, не содержит телеметрии и не требует прав администратора для базовых функций.

</td>
<td align="center" width="25%">

### 🔧
**Автонастройка**

Автоматически подбирает оптимальные параметры под вашего интернет-провайдера и тип соединения.

</td>
</tr>
<tr>
<td align="center" width="25%">

### 💻
**Windows**

Полная поддержка Windows 7, 8, 10 и 11. Работает как с проводным, так и с беспроводным соединением.

</td>
<td align="center" width="25%">

### 📊
**Мониторинг**

Отслеживание статуса соединения, скорости и эффективности обхода в реальном времени.

</td>
<td align="center" width="25%">

### 🌐
**Универсальность**

Подходит для обхода блокировок любых ресурсов: мессенджеры, соцсети, стриминговые сервисы.

</td>
<td align="center" width="25%">

### 🚀
**Открытый код**

MIT лицензия. Аудит кода, сборка из исходников и возможность внести свой вклад.

</td>
</tr>
</table>

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ ARCHITECTURE -->
<a id="architecture"></a>

## 📂 Архитектура

```bash
best-zapret-russia/
│
├── 📱  src/                  → Интерфейс (React + TypeScript)
│   ├── components/          → Dashboard, Settings, Logs
│   ├── pages/               → Main, Advanced, Status
│   └── hooks/               → Network, Config, Health
│
├── 🦀  src-tauri/            → Ядро (Rust + Tauri)
│   ├── network/             → Пакетная фрагментация, DPI-обход
│   ├── config/              → Автоподбор параметров
│   └── utils/               → Логирование, обновления
│
├── 🧪  tests/                → Юнит и интеграционные тесты
├── 📦  assets/               → Иконки, логотипы, установщики
├── ⚙️  .github/workflows/    → CI/CD (сборка, тесты, релиз)
└── 📖  docs/                 → Wiki, справочник, гайды
```

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ TECH STACK -->
<a id="tech-stack"></a>

## 🛠️ Технологии

<div align="center">

| Слой | Технология |
|:----:|:-----------|
| 🎨 Интерфейс | React 18 · TypeScript · Tailwind CSS · Framer Motion |
| 🦀 Ядро | Rust · Tauri 2.0 |
| 🗄️ Хранение | SQLite · локальная файловая система |
| 🌐 Сеть | `reqwest` · WinDivert · сетевые сокеты |
| 🧪 Тестирование | Vitest · Playwright · `cargo test` |
| 🚀 CI/CD | GitHub Actions · Tauri bundler |

</div>

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ SCREENSHOTS -->
<a id="screenshots"></a>

## 🖼️ Скриншот

<div align="center">

<img width="640" height="480" alt="sddefault (20)" src="https://github.com/user-attachments/assets/49f221a9-7031-41a8-9cd7-51dfafbf15a9" />

</div>

<br>

## ⌨️ Горячие клавиши

<div align="center">

<table>
<tr>
<td align="center" width="50%" valign="top">

### 🎮 Навигация

| Клавиша | Действие |
|:-------:|:---------|
| `F5` | Обновить статус |
| `F9` | Настройки |
| `Ctrl + L` | Просмотр логов |
| `Ctrl + I` | Информация |
| `Esc` | Закрыть окно |
| `Ctrl + Q` | Выход |

</td>
<td align="center" width="50%" valign="top">

### ⚡ Действия

| Клавиша | Действие |
|:-------:|:---------|
| `Enter` | Запустить обход |
| `Ctrl + S` | Сохранить конфиг |
| `Ctrl + R` | Перезапустить |
| `Ctrl + D` | Сброс настроек |
| `Ctrl + Shift + C` | Копировать лог |
| `Ctrl + H` | Помощь |

</td>
</tr>
</table>

</div>

<br>

<!-- ТОЧКА ПРИЗЕМЛЕНИЯ ДЛЯ КНОПКИ CONTRIBUTING -->
<a id="contributing"></a>

## 🤝 Участие

<div align="center">

```mermaid
graph LR
    A[🍴 Форк] --> B[🌿 Ветка]
    B --> C[💻 Сборка]
    C --> D[💾 Коммит]
    D --> E[📤 Пуш]
    E --> F[🔃 Pull Request]
    F --> G[🎉 Готово!]
    
    style A fill:#E63946,color:#fff
    style B fill:#E63946,color:#fff
    style C fill:#E63946,color:#fff
    style D fill:#E63946,color:#fff
    style E fill:#E63946,color:#fff
    style F fill:#E63946,color:#fff
    style G fill:#00C853,color:#fff
```

</div>

Любой вклад приветствуется — новые функции, исправления ошибок, улучшения интерфейса или переводы. Пожалуйста, прочитайте [CONTRIBUTING.md](CONTRIBUTING.md) перед созданием Pull Request. Каждая заявка проверяется на качество кода, покрытие тестами и совместимость с поддерживаемыми платформами.

<br>

## 📜 Лицензия

```
MIT License — используй, изменяй, распространяй.

Все упомянутые бренды и сервисы являются собственностью их владельцев.
Проект создан сообществом и не аффилирован с ними.
```

<br>

<img src="https://user-images.githubusercontent.com/74038190/212284158-e840e285-664b-44d7-b79b-e264b5e54825.gif" width="100%" />

<br>

<div align="center">
<br>
<a href="https://y.gy/7X9R" style="text-decoration: none;">
  <img src="https://img.shields.io/badge/🚀_ПРИСОЕДИНИТЬСЯ_К_ПРОЕКТУ-1A0B0B?style=for-the-badge&logo=github&logoColor=white" height="45" />
</a>
</div>

<br>

<!-- Надежный футер -->
<div align="center">
<img src="https://img.shields.io/badge/⭐_Поставь_звезду-Свободный_интернет_для_всех-1A0B0B?style=for-the-badge&labelColor=E63946" width="100%" height="50" />
</div>
