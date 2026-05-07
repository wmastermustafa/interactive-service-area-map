# Interactive Service Area Map

A clean, client-safe demo of an interactive service area map built with HTML, CSS, vanilla JavaScript, Leaflet, and OpenStreetMap tiles.

## What was cleaned

- Removed client/company-specific naming and copy.
- Replaced brand-specific CSS/JS prefixes with neutral `sam-*` naming.
- Replaced real service copy and internal-looking URLs with sample demo data.
- Added a complete standalone HTML document structure.
- Added basic accessibility improvements for tabs, search, and clickable location rows.
- Added HTML escaping for popup content to make the demo safer if data is later edited.
- Kept Leaflet and OpenStreetMap attribution intact.

## How to run

Open `service-area-map.html` directly in a browser, or serve it with a local static server:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000/service-area-map.html
```

## How to customize

Edit the `serviceAreas` array inside `service-area-map.html`:

```js
const serviceAreas = [
  {
    id: "northeast-region",
    title: "Northeast Region",
    shortTitle: "Northeast",
    description: "...",
    locations: [
      {
        name: "Demo Location 1, NJ",
        lat: 40.8259,
        lng: -74.209,
        status: "active",
        url: "#demo-location-1"
      }
    ]
  }
];
```

Use `status: "active"` when a location has a live page and `status: "pending"` when the page is not available yet.

## Dependencies

- [Leaflet](https://leafletjs.com/)
- [OpenStreetMap](https://www.openstreetmap.org/)

Both are loaded through CDN links in the HTML file.

## Notes before publishing

Review the sample data and replace it with only information you are allowed to publish. Do not include private client names, unpublished service locations, internal URLs, API keys, analytics IDs, or proprietary business copy.
