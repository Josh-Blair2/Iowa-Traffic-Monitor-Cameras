# Iowa-Traffic-Monitor-Cameras

This is a dashboard showing the Iowa DOT 511 traffic cameras in a readable format. See what the TMC (Traffic Management Center) sees, check road and weather conditions along your route when traveling through Iowa, or monitor camera health across the state.

Built as a single self-contained HTML file to run on just about any device that has a browser—including GitHub Pages, a local Raspberry Pi web server, or cast directly to a display through Home Assistant.

What It Does

Shows functioning and down cameras by region and network: Breaks down online and offline camera counts across Iowa's major metro areas (Des Moines, Cedar Rapids, Quad Cities, Council Bluffs, Sioux City, Waterloo, Iowa City, Dubuque, Ames), plus Statewide RWIS weather stations, Rest Areas, and Wrong-Way Ramp Detection cameras.

Interactive Statewide Camera Map: Plots all monitored cameras across Iowa with pan and zoom controls. Markers are color-coded so you can spot issues at a glance:

Green — Online camera

Red — Offline / non-responding camera

Cyan — RWIS weather station camera

Amber — Wrong-way detection camera

Live Video & Multi-Feed Video Wall: Watch a single camera in 1-Up mode, view a 2×2 quad wall, or open the full-screen Camera Wall supporting 1 to 20 simultaneous feeds. Drag and drop cameras from the list onto any tile, or drag one tile onto another to swap feeds.

Long-Term Feed Recording: Record any active camera stream to a .webm video file. On supported browsers (Chrome/Edge), it streams directly to disk so you can record continuously for hours, days, or even an entire year without running out of browser memory.

FAQ

Q. Why are some cameras showing as "Snapshot Only" instead of live video?

A. Not every Iowa DOT site has a public .m3u8 HLS video stream enabled. Some sites—especially RWIS weather stations and rest area cameras—only publish still images that refresh automatically every 15 seconds.

Q. Camera location is not exactly where Google Maps puts the pin, why?

A. Location coordinates come directly from the public Iowa DOT ArcGIS feed. Sometimes the coordinates point to the roadside ITS cabinet or nearest milepost rather than the exact pole where the camera is mounted.


A. Technicians can use it to capture intermittent video dropouts, glare, or weather/snow buildup on a lens over time. The public or researchers can use it to document road conditions during winter storms, check construction bottlenecks, or review traffic flow along a corridor.
