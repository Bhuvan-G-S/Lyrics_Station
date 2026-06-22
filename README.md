# Lyrics_Station Setup
**Setup Instructions:**

**Step 1: Colllect all component Listed:**

Waveshare RGB LED matrix display-https://www.waveshare.com/rgb-matrix-p4-64x32.htm

ESP32N16R8 or similar 

Dupont connectors or your prefered wires for connectig components 

(NOTE: T_he waveshare Display might come with its own connector check product discription and plan accordingly)

**_OPTIONAL but recomended components:_**

Light Sensor

Temperature+Humidity Sensor

touch sensor 

Buzzer









# MatrixOS: Async Background-Caching Proxy Server(OPTIONAL)

This proxy server acts as a high-speed middleman between your ESP32 matrix and the LRCLIB lyrics database. It uses a "Fire & Forget" asynchronous caching method: if a song isn't in the local cache, it instantly rejects the ESP32 to prevent the clock from freezing, and quietly downloads the lyrics in the background for the next loop.So when you repeat a song the esp32 doesnt have to fetch the lyrics all the way from lyricslb instead it can fetch this local cache.This prevents long waiting times and gives faster loading time.
It also features a hardcoded 5GB storage limit to prevent server bloat.

**Setup Instructions**

**Step 1: Navigate to your proxy directory, and open a new one and run:**
```
cd <your_path_to_directory>
rm server.js
nano server.js
```
**Step 2: Paste the Server Code,Copy and paste the entire block below into the empty Nano window:**
```
const express = require('express');
const fs = require('fs');
const path = require('path');

const app = express();
const PORT = 3000;
const CACHE_DIR = path.join(__dirname, 'lyrics_cache');
const MAX_CACHE_BYTES = 5 * 1024 * 1024 * 1024; // 5GB Limit

// Ensure cache directory exists
if (!fs.existsSync(CACHE_DIR)) fs.mkdirSync(CACHE_DIR);

// Helper: Clean filenames
const sanitizeFilename = (name) => name.replace(/[^a-z0-9]/gi, '_').toLowerCase();

// Helper: Calculate total folder size
const getCacheSize = () => {
    let totalSize = 0;
    const files = fs.readdirSync(CACHE_DIR);
    for (const file of files) {
        const stats = fs.statSync(path.join(CACHE_DIR, file));
        totalSize += stats.size;
    }
    return totalSize;
};

app.get('/lyrics', (req, res) => {
    const song = req.query.song;
    const artist = req.query.artist;

    if (!song || !artist) return res.status(400).json({ error: "Missing song or artist" });

    const filename = `${sanitizeFilename(artist)}_${sanitizeFilename(song)}.json`;
    const filepath = path.join(CACHE_DIR, filename);

    // ==========================================
    // PATH 1: LOCAL CACHE HIT (Lightning Fast)
    // ==========================================
    if (fs.existsSync(filepath)) {
        console.log(`[HIT] Serving: ${artist} - ${song}`);
        const cachedData = fs.readFileSync(filepath, 'utf-8');
        return res.json(JSON.parse(cachedData));
    }

    // ==========================================
    // PATH 2: CACHE MISS (Instantly release ESP32)
    // ==========================================
    console.log(`[MISS] Releasing ESP32. Background downloading: ${artist} - ${song}`);
    
    // Send a 404 immediately so the ESP32 doesn't wait!
    res.status(404).json({ error: "Cache miss. Downloading in background." });

    // ==========================================
    // BACKGROUND TASK: Fetch and Save
    // ==========================================
    const publicUrl = `https://lrclib.net/api/get?track_name=${encodeURIComponent(song)}&artist_name=${encodeURIComponent(artist)}`;
    
    fetch(publicUrl, { headers: { "User-Agent": "MatrixOS-Cache/1.1" } })
        .then(response => {
            if (!response.ok) throw new Error(`LRCLIB returned ${response.status}`);
            return response.json();
        })
        .then(data => {
            if (data && (data.syncedLyrics || data.plainLyrics)) {
                const currentSize = getCacheSize();
                if (currentSize < MAX_CACHE_BYTES) {
                    fs.writeFileSync(filepath, JSON.stringify(data, null, 2));
                    console.log(`[SAVED] Background cache successful: ${filename}`);
                } else {
                    console.log(`[WARNING] 5GB Cache Limit Reached! Cannot save: ${filename}`);
                }
            } else {
                console.log(`[SKIP] No synced lyrics available for: ${filename}`);
            }
        })
        .catch(err => console.error(`[BACKGROUND FETCH FAILED] ${err.message}`));
});

app.listen(PORT, '0.0.0.0', () => {
    console.log(`Matrix Background-Caching Proxy running on Port ${PORT}`);
    console.log(`Storage Limit set to 5GB.`);
});
```
**Step 3: Restart the Docker Container**
```
sudo docker compose restart
```
**Step 4: Enter your servers IP address in the main C code.**

( make sure the server has a static IP address )
