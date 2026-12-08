# SPRAY.LAND — Open-Data Virtual Lands Archive

Automated nightly **zero-PII** public snapshot of every SPRAY.LAND Virtual Land and visible 3D artwork (JSON, RFC 7946 GeoJSON, NDJSON, voxel geometry, JSON Schema 2020-12, starter examples, and offline custom GLB .tar.zst bundles in **GitHub Releases**).

- **Live Status & Downloads Portal**: https://spray.land/status/lands/
- **On-Demand Single Land API**: `https://api.spray.land/api/public/lands/<PARCEL_ID>/export` (supports `?format=geojson` and `Accept: text/markdown`)
- **Publisher workflow**: `.github/workflows/export-lands-archive.yml` in `maximusmaximus/graffiland` (add `LANDS_ARCHIVE_TOKEN` secret to enable automatic nightly commits & releases).