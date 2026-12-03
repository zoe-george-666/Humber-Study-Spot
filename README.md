# Humber Study Spot: mid-fi prototype

A clickable mid-fidelity prototype for MMDD-231 design reviews (Week 12). iOS, sized for iPhone 16 (393 × 852 pt).

**Open it on your phone, not a laptop.** For the most app-like feel on iPhone, open the link in Safari, tap Share, then tap **Add to Home Screen** and launch it from there.

## The task (Sam's words)

> "I've got an hour between my 10:00 and 12:00 classes. While I'm on the bus, find me somewhere I can work on my own and charge my laptop, then save it so I know where I'm going."

- **Start:** the welcome screen (`index.html`), opening the app for the first time.
- **Finish:** the spot is saved in Favourites.

Please try the task before anyone explains the app.

## Screens

| # | Screen | File |
|---|---|---|
| 01 | First run: welcome | `index.html` |
| 02 | First run: what do you need? | `Needs.html` |
| 03 | Spots filtered (Individual + Outlets) | `Filtered.html` |
| 04 | Spot detail | `Detail.html` |
| 05 | Saved: task complete | `Saved.html` |
| 06 | All spots (returning user) | `Explore.html` |
| 07 | Map view | `Map.html` |
| 08 | Room rental detail | `RoomDetail.html` |
| 09 | Empty: no favourites yet | `EmptyFav.html` |
| 10 | Empty: no matches | `NoMatch.html` |
| 11 | Error: offline on the bus | `Offline.html` |

Screen 11 isn't linked from inside the app, so open it directly with its URL.

Prototype limits: only the main path is wired up. Search, the Group and Library filters, and Directions don't do anything yet. The map is a rough sketch and doesn't show where buildings really are.
