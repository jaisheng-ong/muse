# Experiment 005 — 番茄大厦 (Tomato Building) Space

A functional Space inside Muse that visualizes Muse as a small company:
Jai talks only to Boss Muse, who restates each task, assigns it to a
department worker, and dispatches real work. The building's clock, sky, and
worker schedule follow Jai's timezone, and real scheduled jobs pull workers
back to their desks (red-phone overtime) even during meals, standby, or rest.

Version records auto-push to this folder as new versions ship: a text
changelog entry per version, plus a screenshot from v10 onward.

## Current state (v15, 2026-12-29)

- 10 floors + rooftop: Boss (10F), Boardroom & Skills Hub (9F), Weather
  (8F), GitHub (7F), Reminders (6F), Research (5F), Dorm (4F), Gym (3F),
  Canteen (2F), Lobby (1F)
- Clicking a floor opens a 3D room with three camera modes: Overview
  (360° orbit with smart wall cutaway), 3rd-Person Follow (camera trails a
  worker or the office cat), and 1st-Person (eye level inside the room,
  WASD/arrow keys or tap-the-floor to move, all 4 walls visible)
- Daily schedule: breakfast 8–9am, desks 9–11am & 1–5pm, boardroom meeting
  11am–12pm, lunch 12–1pm, dinner 6–7pm, standby around meals, dorm
  11pm–7am; real tasks override everything
- Canteen serves one cuisine per day from a 15-cuisine no-repeat cycle, with
  labeled dishes visible in the serving trays; breakfast has its own dish
  set per cuisine, separate from lunch/dinner
- 9F Skills server racks open a panel of the real installed skills
- Standby workers rotate among rooftop/gym/canteen/lobby; the office cat
  roams between rooftop, lobby, canteen, and dorm
- Crew of 7 including a Front Desk Receptionist at the 1F lobby desk
  (9am–12pm & 1–5pm, skips the 11am meeting); clicking her shows a Front
  Desk Summary. Idle workers occasionally wave/chat, and pet the cat
- Real glass entrance doors on the back wall and clearly marked elevator
  doors on the front wall of each 3D room; streetlamps clear of the
  building, directory board inside 1F, seating faces the right way, and
  workers have slimmer flat-fronted torsos
- Boss Office has a playful tomato business stocks board (7F keeps its
  trending board); lobby orange waiting chairs removed; gym motivation
  boards on both side walls
- Canteen menu board sits in the back wall's middle window bay, above the
  serving counter; the canteen wall TV shows a drawn League of Legends
  esports broadcast (stylized, not real footage)

![v15 building at night, rest hours](screenshots/v15-building.png)

*Screenshot note: captured 2026-12-29 at night during rest hours (crew
asleep in the 4F dorm, cat napping in the 2F canteen), cropped to the
directory + building. The capture frame ends at 4F; 3F Gym, 2F Canteen,
and 1F Lobby continue below.*

## Version changelog

### v1 — 2026-12-27 — One-floor office
First version from a reference video: one isometric floor, Boss Muse in a
corner office, five Muse workers by role, employee tree (Jai → Boss →
workers), task board seeded with real standing assignments, and a "Tell the
boss" chat that restates, assigns, and dispatches real work.

### v2 — 2026-12-27 — Whole glass building
Feedback: one floor doesn't make sense for a company. Rebuilt as a whole
building with transparent windows, one department per floor, click a floor
to look closer, daylight following Jai's timezone.

### v3 — 2026-12-27 — B1 dorm + daily schedule
Added a B1 Employee Dorm and a real-time schedule (desks 9am–5pm, standby
7–9am & 5–11pm, rest 11pm–7am), with red-phone overtime wake-up when a real
task arrives off-clock. Boss Muse follows the same schedule as everyone.

### v4 — 2026-12-27 — 8 floors + street base
Removed B1; stack became Rooftop / Boss / Weather / GitHub / Reminders /
Research / Gym / Dorm / Lobby. Grounded street base with sidewalk, crosswalk,
trees, and streetlamps; muted skyline behind; glowing rooftop 番茄大厦 sign
at dusk/night; color-coded floor tags.

### v5 — 2026-12-27 — 3D rooms, skins, movement
Clicking a floor opens a spacious orbitable 3D room (Overview/Inspect
toggle). Each worker got a unique skin and nameplate with live status.
Movement tied to real state: running job → desk and typing; idle on-clock →
wanders (coffee, water, stretching).

### v6 — 2026-12-27 — 10 floors, Boardroom/Skills Hub, Canteen
Added 9F Boardroom with clickable Skills server racks listing real installed
skills, and 2F Canteen with a daily rotating menu (15 cuisines, no-repeat
cycle) and sparkling water machine. Dorm moved to 4F. Schedule gained an
11am–12pm boardroom meeting and 12–1pm lunch.

### v7 — 2026-12-27 — 360° rooms
Removed the 180° rotation limit; full 4-wall rooms with smart auto-cutaway
(the wall between camera and room fades). Removed floating floor status
banners for a cleaner view.

### v8 — 2026-12-28 — Visible canteen food
The serving counter showed only silver containers. Now five open trays hold
labeled dishes matching the day's cuisine (British day: Fish & Chips,
Shepherd's Pie, Sunday Roast, Bangers & Mash, Sticky Toffee Pudding), with
steam over hot dishes. All 15 cuisines have their own dish sets.

### v9 — 2026-12-28 — Three meals a day
Breakfast 8–9am and dinner 6–7pm joined lunch 12–1pm in the canteen, whole
crew including Boss. Standby shrank around the meals; the canteen shows the
current or next meal.

### v10 — 2026-12-28 — Dynamic standby + roaming cat
Standby workers no longer have fixed floors: each randomly picks among
rooftop, gym, canteen, and lobby, rotating every ~20–30 minutes. The office
cat roams between rooftop, lobby, canteen, and dorm, alternating walking,
lounging, and napping. Screenshot above.

### v11 — 2026-12-28 — 3D camera modes
The 3D room camera now has three modes on every floor, replacing the old
Overview/Inspect toggle. Overview keeps the full-room 360° orbit and zoom
with smart wall auto-cutaway. 3rd-Person Follow puts the camera behind and
above a worker or the office cat as they move around the room; clicking
someone else or a "Next" button switches who it follows, and if that target
leaves the floor the camera hands off to someone else there or falls back to
Overview. 1st-Person stands you inside the room at eye level with all 4
walls visible: drag to look around 360°, move with WASD/arrow keys on
desktop, or tap a spot on the floor to glide there on mobile. Also removed
the duplicate top-left "Whole building" back button so only one back button
shows. Screenshot above.

### v12 — 2026-12-28 — Life & Lobby
Four "Life & Lobby" improvements. The 1F reception desk moved back to face
the entrance doors, leaving the doorway clear. A Front Desk Receptionist
joined the crew (6 → 7) with her own look — navy blazer, scarf, gold badge,
headset — and a role-only nameplate. She staffs the lobby desk 9am–12pm and
1–5pm, skipping the 11am boardroom meeting so the front desk stays covered,
and joins everyone else for meals, standby rotation, and dorm rest.
Clicking her opens a Front Desk Summary: duty status, today's canteen
cuisine and meal dishes, the next scheduled job, and whether anyone is on
overtime. She takes no task assignments — those still go through Boss Muse.
Canteen menus became meal-specific: each of the 15 cuisines now has a
breakfast set separate from its lunch/dinner set, shown in the serving
trays, menu board, menu panel, and dining plates, with the next meal's set
shown outside meal hours. Workers also came alive a little: idle crew who
cross paths during standby, meals, or the meeting occasionally pause, wave,
and trade a short speech bubble, and a worker sharing a floor with the
office cat sometimes walks over to pet it while the cat purrs back. Real
tasks still interrupt everything immediately. Screenshot above.

### v13 — 2026-12-29 — Visual fixes
Six visual fixes spotted in review. The back-wall door is now a real
building entrance: recessed glass double doors in a deep bronze frame, with
see-through glass to the street, vertical pull handles, kick plates, a
threshold, and an entry mat; the wall trim stops at the doorway instead of
crossing in front of it, and the exterior doors got the same treatment.
The front-wall doors on every floor are now clearly the elevator: recessed
brushed-metal double doors with a lit floor indicator (arrow + floor
number), an ELEVATOR sign, and call buttons — still where 1st-Person mode
starts. Both streetlamps moved outward symmetrically so neither blocks the
building or 2F, and the 1F directory board now sits fully inside the
floor. Chairs and sofas face their tables, desks, or the room, and seated
workers face the same way as their seat (the backwards sitters were fixed;
the receptionist faces the entrance). Finally, the workers' belly is gone:
slimmer, flat-fronted torsos with outfits unchanged. Screenshot above.

### v14 — 2026-12-29 — Tomato stocks, lobby, TV, gym boards
Four room changes. The Boss Office "</> trending" board was replaced with
a playful tomato business stocks board — a TOMATO ticker with a price
chart and sauce/ketchup/harvest lines, just for fun and not real market
data; the 7F GitHub floor keeps its trending board. In the 1F lobby the
orange waiting chairs were removed, while the blue front-desk chair and
the sofas stayed. The 2F canteen got a wall television beside the menu
board showing Tomato TV with the day's cuisine and meal. The 3F gym got
motivation boards on both side walls ("STRONG EVERY DAY" and "YOU'VE GOT
THIS"). Screenshot above.

### v15 — 2026-12-29 — Canteen menu board + esports TV
Two 2F Canteen changes. The menu board moved off the TV wall into the
back wall's middle window bay, so it now sits above the serving counter
and food trays like a real canteen menu; the side windows stay, and the
board keeps the same cuisine/meal content. The canteen TV now shows a
drawn League of Legends esports broadcast instead of Tomato TV: a MOBA
map with lanes, river, and jungle, blue vs red champion dots, a minimap,
a LIVE score bar (TOMATO 14–11 RIVAL), and a lower third — stylized
artwork, not real match footage. The exterior building view matches.
Screenshot above.
