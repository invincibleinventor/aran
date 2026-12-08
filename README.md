# Aran: demo runbook

```
aran-desk/   Python Desk (FastAPI + one offline HTML page). ./run.sh → http://localhost:8000
android/     systemsync.apk (mock spy, HIGH 0.85) · batterysaver.apk (REVIEW 0.40) · vault.apk (Calculator)
             build.sh <app> rebuilds without Gradle · setup_phone.sh installs + grants on the demo phone
```

## One-time setup (≈5 min)
1. Phone: Settings → About → tap Build number 7× → Developer options → **USB debugging ON**. Plug in, tap **Allow**.
2. `android/setup_phone.sh`: installs the 3 APKs, turns on the mock's accessibility + notification access,
   makes Battery Saver a device admin, hides the mock's icon, puts demo screenshot + chat export in Downloads.
   If it prints `!!`, do that step on the phone.
3. `cd aran-desk && ./run.sh`, then run one **live** scan. This saves `fixtures/latest_live.json`, and
   "Replay saved scan" will reuse it if adb flakes.
4. `export PATH="$PWD/aran-desk/bin:$PATH"` so `aran verify …` works in the terminal.

Secret sum: **1947 + 58 =** opens the real vault. Decoy: **1111 + 1 =** opens an empty vault.
