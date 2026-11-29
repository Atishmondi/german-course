# 🥨 Deutsch in 26 Wochen

> *From "Hallo, ich heiße…" to arguing about Mülltrennung, in six months.*

**▶ Open the course: https://atishmondi.github.io/german-course/**

---

## Was ist das?

A complete German course from **A1 to B1** that runs in your browser. No sign-up, no ads, no streak guilt.
You open it, it shows you today's lesson, and it remembers where you stopped.

Built from scratch by **Atish**, one lesson at a time, while learning German every single day.

## Die Zahlen

| | |
|---|---|
| 📅 Study plan | **26 weeks × 6 days**, about 2 hours a day |
| 📚 Chapters | **36** (12 each for A1, A2, B1) |
| 🧑‍🏫 Lessons | **363** |
| 🔁 Practice days | **121** |
| ❓ Questions | **12,260** |
| 🗂️ Words | **4,184** |
| 📐 Grammar tables | **80** |
| 📝 Practice exams | **7** mock tests |

## Wie eine Lektion funktioniert

```
  Introduction  →  Learn cards  →  Drills  →  Quiz  →  New sentence on your own  →  Save & pause
   why it matters   teach first     use it     check     say it yourself              done ✔
```

- **Teach before you test.** You never get a question about something no card has taught you yet.
- **Colour-coded grammar.** Every sentence is split into coloured parts (subject, verb, case, der/die/das…), so you *see* the structure.
- **"Explain it more simply"** on every card, for the days your brain says *nein*.
- **"A bit deeper"** for the days it says *mehr!*
- **Grammar page in learning order.** Each table sits where you first meet it, with links back to the lessons.
- **Videos and *Nicos Weg*** episodes picked for every lesson.

## Die Besetzung

You'll spend six months with **Mira, Ben, Leon, Anna, Frau Weber and Herr Ali**. They move flats, miss trains, cook badly and complain about the weather, all in grammatically correct German.

## Unter der Haube

- Plain HTML, CSS and JavaScript. No frameworks, no build step, no libraries.
- Lessons are written as JSON and compiled into the site by `compile-course.py`, which also checks every lesson against the course rules.
- Every chapter's German is run through a checker (LanguageTool, spelling, Wiktionary gender and plural).
- Your progress stays in your own browser (localStorage). Nothing is sent anywhere.

Run it locally:

```bash
python3 -m http.server 8792 --directory dist
```

Then open http://localhost:8792.

## Geheimnisse 🤫

There are a few easter eggs hidden in the site. Gamers will find one fast. Potato lovers too.

## Credits

Made with Kaffee & Kuchen by **Atish** · © 2026

All lessons, examples and exercises are original work. The course follows the A1 to B1 syllabus of the *Netzwerk neu* textbooks, but no book content is included here.
Please don't copy this course and call it your own. *Lern lieber Deutsch.* 😉
