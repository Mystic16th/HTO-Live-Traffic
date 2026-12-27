# HTO Live Traffic

**The Greek sky comes alive in Falcon BMS.**
A live-traffic Tactical Engagement for the HTO theater, Falcon BMS. Created by Mystic_J.

From 07:00Z and around the clock, the skies and seas of Greece fill with traffic, just like the real thing.

## What you get

- **Up to 410 flights a day** (316 in winter):
  - Domestic and international A320s (callsigns Aegean, Elvis and Angel), based on real traffic data.
  - Hellenic Air Force F-16s, Mirage 2000-5s, Rafales and F-4s with their training loadouts.
  - C-27J and C-130 transports, helicopters, T-6s and P-3Cs.
- **170 to 195 ships a day:** ferries on their real timetables, cargo ships and tankers on the real shipping lanes, anchorages, cruise ships in summer, navy and coast guard patrols. Every ship sails at its own real speed.
- **A different sky and sea every day.** Seasons, weekends and Greek summer/winter time follow the real date. The day changes at 00:00Z, at the same moment for everyone.

## How to use it

1. Download `HTO_Live_Traffic_v1.9.3.exe` from the latest release and put it anywhere.
2. Run it. A map of the HTO opens in your web browser. Leave the black window open while you use the map. If more than one BMS is installed on your PC, choose the one you fly. The program remembers it; **Change BMS** at the top left lets you pick another one.
3. **Sterile areas (optional):** draw the areas you want kept clear (polygon or circle), each with a lower and upper limit. Traffic is steered around them, or over or under them. Press **LINE** next to an area to draw it as a LINE on the HSD.
4. **Take-off time:** type the time you want to take off in Zulu, e.g. `15:00` (07:01Z or later). The TE clock starts 2 hours earlier, so the sky is already full when you take off.
5. **Real-world NOTAMs (optional):** tick it to load today's area NOTAMs of the Athinai FIR (source: HCAA Aero webGIS). Traffic is steered around the active ones. Click a NOTAM on the map to draw it as a LINE.
6. **Create the mission file.** Choose the folder for the files, normally the campaign folder of your BMS. The program writes `Live_Traffic.tac`, `Live_Traffic.l16.txtpb` and `Live_Traffic.ini` (the LINES) there. Next time the window opens at the same folder. It asks before it replaces old files.
7. Open `Live_Traffic.tac` in TE and add your own flights, with the take-off time you gave on the map.

**Do not change the start time inside TE.** BMS does not fly the hours you skip, and the game can crash. Set the time only in HTO Live Traffic.

In multiplayer only the host's file counts, so the host sets the areas and the take-off time.

## Good to know

- Runs locally, with nothing to install. Nothing about you is sent anywhere. The program only goes online to check for a new version and, if you tick them, to get the NOTAMs.
- Your areas are kept in `Live_Traffic_areas.json` next to the program. Send it to your wingmen to share the same areas.
- All traffic flies under the US flag, so it stays out of the Greek flight lists.

The full guide and the changelog are in `HTO_Live_Traffic_Overview.pdf`.
