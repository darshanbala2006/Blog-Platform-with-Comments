# TripSphere
**Explore Places. Share Stories. Connect Travelers.**

A travel blogging and community platform that runs entirely in the browser. No backend, no build step.

## Structure
```
TripSphere/
├── index.html   (all HTML, CSS and JavaScript)
└── README.md
```

## How to run
1. Download the project and extract the folder.
2. Open `TripSphere`.
3. Double-click `index.html`. It opens in Chrome.

An internet connection is needed for the CDN libraries (Bootstrap, Bootstrap Icons, Google Fonts, Leaflet), map tiles and sample photos.

## Features
Landing page with search · register / login / logout · profile editing · personal feed · blog create / edit / delete / publish / draft with image upload · likes, comments, replies, follow, bookmarks, share, report · 8 communities with join/leave and posts · travel buddy requests (send / accept) · destination explorer with search and category filters · digital passport with badges · Leaflet/OpenStreetMap map · trip planner with day-wise activities · weekly photo contest with voting · notifications · admin dashboard (users, blogs, communities, reports) · dark/light mode · reset demo data.

## Demo logins
| Email | Password | Role |
|---|---|---|
| asha@demo.com | demo123 | User |
| ravi@demo.com | demo123 | User |
| admin@demo.com | admin123 | Admin |

## How data storage works
All data is one JSON object saved in `localStorage` under the key `tripsphere_v1`. It persists across refreshes. Uploaded images are stored as base64 and limited to 400 KB each. Use **Reset demo data** (home page footer or admin) to restore the sample content.

## Known limitations
- Authentication is a **demo only**. Passwords are stored in plain text in the browser and are not secure. Do not use real passwords.
- Data lives in one browser on one device; users do not see each other's changes across devices.
- localStorage is about 5 MB, so many large images will fill it.
- Share copies a local link only.
- Tested target: current Chrome, Edge, Firefox, Safari.

## Future improvements
Real backend and secure authentication, cloud image storage, real-time notifications, community post comments, photo contest weekly rotation, rich text editor.
