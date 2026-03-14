# 🛠️ Troubleshooting Key Performance Indicators

## **Objective**:  

Restore the suite to ✅ ACHIEVED status by identifying failures in Ingest, Render, or Cleanup. 

## Phase 1: Environment & Dependency Audit

Before checking data, ensure the "Plumbing" is intact.

* **Core Logic Sync**: Does core_service.py (v1.9.8+) correctly resolve your config.toml? If you’ve moved files, verify the project_root variable in CoreService.

* **Virtual Environment**: Run which python3. It should point to /home/<user>/PycharmProjects/noaa/.venv/bin/python3.

* **Permissions**: Ensure <user> has write access to both the $PROJ and $VIDEO_ROOT directories.

## Phase 2: The Data Flow "Handshake"

Troubleshoot by following the path of a single image from the internet to the final MP4.
1. Ingest Failures (No Images Found)

* **Check**: Navigate to ~/Videos/satellite/[module]/[target]/images/.

* **Validation**: Are there files with today's date?

* **Common Culprits**: * API Key expiration or NASA/NOAA server downtime.

    * `retrieve_goes.py` or `space_fetcher.py` timing out.

    * **Action**: Run the specific _fetcher_ manually: `./swpc/space_fetcher.sh` and watch the CLI output for 403 or 404 errors.

2. Production Failures (Images Exist, No Video)

* **Check**: Navigate to `~/Videos/satellite/[module]/[target]/videos/`.

    * **Validation**: Is there an MP4 with today's date? Is the file size >100KB?

    * **Common Culprits**: * `ffmpeg` failed due to missing libraries or a corrupted image frame.

    * **The Date Glob Issue**: The script is looking for `*$(date +%Y%m%d)*` but the files are named with underscores or different patterns.

    * **Action**: Check `$VIDEO_ROOT/logs/daily_render.log` for `ffmpeg` "Demuxer" errors.

3. Cleanup Failures (Watchdog Alerts)

* **Check**: Run universal_watchdog.sh.

* **Validation**: Are there >500 images in any one directory?

* **Common Culprits**: * Logic Break: The render script only purges if the video render returns an Exit 0. If the render failed, the images stay.

    * **Path Mismatch**: The `rm` command in the shell script is looking in the wrong subfolder.

    * **Action**: Manually test the purge command for one target: `find /path/to/images -name "*.jpg" -mtime +1`.

## Phase 3: Specific GOES Troubleshooting

Since the GOES pipeline is currently "two steps back," use this specific sub-checklist:

* **Check Date Format**: In `retrieve_goes.py`, ensure the timestamp format matches what `compile_all_daily.sh` expects.

* **Verify the Glob**: If the video includes multiple days, your `ffmpeg` input (usually a .txt file or a wild-card) is too broad. It must be restricted to T-1.

    * **Purge Manual Test**:
    * **Test**: Does this find ONLY yesterday's images?

```bash
    ls ~/Videos/satellite/goes/goes_east/images/$(date -d "yesterday" +%Y%m%d).jpg
```

📈 Improving Productivity with the Suite

To avoid the "_looking over your shoulder_" feeling, adopt these three Golden Rules when requesting updates:

Rule | Action
--- | ---
**Log First** | Always paste the last 5 lines of the relevant .log file before asking for a fix. 
**T-1 Enforcement** | Explicitly state: "_Ensure this script only targets files from yesterday (T-1) to avoid multi-day bloat._"
**Backward-Compat Check** | Before applying a `core_service.py` update, ask: "_Will this break my existing class-based fetchers?_"

