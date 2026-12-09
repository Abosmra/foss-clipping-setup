# FOSS Clipping Setup

A free, open-source replacement for NVIDIA Instant Replay (ShadowPlay), built on **OBS Studio**. It records in the background all the time, saves what just happened with one key, and sorts clips into a folder per game. It stays out of sight: no window, no taskbar button, no tray icon.

Everything here is free and open source: **OBS Studio**, **LosslessCut** and **FFmpeg**.

---

## Setup

Works on Windows 10 or 11 with an NVIDIA or AMD graphics card. Step 3 has settings for both; everything else is the same.

### 1. Turn off NVIDIA's or AMD's own replay

- **NVIDIA:** NVIDIA App → Settings → Features → **NVIDIA Overlay** → off.
- **AMD:** AMD Software (Adrenalin) → Record & Stream → turn off **Instant Replay**, and in Settings → Hotkeys clear any shortcut on `Alt` + `Z` (it opens the Adrenalin overlay by default on some versions).

This frees up `Alt` + `Z` and stops two replay buffers running at once.

### 2. Install OBS Studio

Download it from [obsproject.com](https://obsproject.com) and install it. When the auto-configuration wizard opens on first launch, click **Cancel**; you'll set everything by hand below.

### 3. Recording settings

Settings → **Output** → set **Output Mode** to **Advanced**, then open the **Recording** tab.

**NVIDIA:**

| Setting | Value |
|---|---|
| Recording Path | The folder you want clips in, e.g. `D:\Clips` |
| Recording Format | Hybrid MP4 |
| Video Encoder | **NVIDIA NVENC AV1** on RTX 40/50 · **NVENC HEVC** on RTX 20/30 · **NVENC H.264** on older cards |
| Rate Control | VBR |
| Bitrate | 25000 Kbps (Good, see presets below) |
| Maximum Bitrate | 40000 Kbps (Good, see presets below) |
| Keyframe Interval | 1 s |
| Preset | P6: Slower (Better Quality) |
| Tuning | High Quality |
| Multipass Mode | Two Passes (Quarter Resolution) |
| Look-ahead, Adaptive Quantization | both on |
| B-Frames | 2 |

**AMD:**

| Setting | Value |
|---|---|
| Recording Path | The folder you want clips in, e.g. `D:\Clips` |
| Recording Format | Hybrid MP4 |
| Video Encoder | **AMD HW AV1** on RX 7000/9000 · **AMD HW H.265 (HEVC)** on RX 5000/6000 · **AMD HW H.264** on older cards |
| Rate Control | VBR (or Peak Constrained VBR) |
| Bitrate | 25000 Kbps (Good, see presets below) |
| Maximum Bitrate | 40000 Kbps (Good, see presets below) |
| Keyframe Interval | 1 s |
| Preset | Quality |
| B-Frames | 2 (if the option is shown) |

**Quality presets (optional).** Pick one and type its two numbers into **Bitrate** and **Maximum Bitrate** above. The tables use **Good**.

| Preset | Bitrate | Maximum Bitrate | Typical size per minute | Worst case per minute | Looks like |
|---|---|---|---|---|---|
| **Low** | 8000 Kbps | 12000 Kbps | ~61 MB | ~91 MB | Small files, softer in fast scenes |
| **Okay** | 15000 Kbps | 25000 Kbps | ~114 MB | ~189 MB | Fine for sharing, slight blur in chaos |
| **Good** | 25000 Kbps | 40000 Kbps | ~189 MB | ~301 MB | Recommended: clean even in fast games |
| **Best** | 40000 Kbps | 60000 Kbps | ~301 MB | ~451 MB | Near-lossless, for editing and YouTube |

Sizes are for 1080p60 with AV1 or HEVC, including audio. Busy, colourful games land near the worst case; menus and quiet scenes come out much smaller. On an older card using **H.264**, add about half again to the bitrates for the same look (e.g. Good = 38000 / 60000) and expect files about 50% bigger.

### 4. Replay buffer, video and tray

- Output → **Replay Buffer** tab: tick **Enable Replay Buffer**, set **Maximum Replay Time** to how far back you want clips to reach (e.g. 120 s for 2 minutes, 60 s for 1 minute).
- **Video**: Base and Output resolution = your monitor's (e.g. 1920×1080), FPS **60**.
- **General** → System Tray: tick **Enable** and **Minimize to system tray when started**. The script hides the tray icon later, but it needs the tray turned on to work.

### 5. Add your screen

In the **Sources** box, click **+** → **Display Capture** → OK → choose the monitor you game on. Desktop audio and your mic are captured by default.

The script in the next step keeps Display Capture on your main monitor automatically. If Windows renames the monitor internally (a common cause of black clips), it switches back within 30 seconds.

### 6. Add the clipping script

The script makes the save hotkey put clips into per-game folders, plays a sound right after you press it (0.3 s later, so the sound itself isn't recorded into the clip) and a second one once the clip is fully saved, makes `Alt` + `Z` show/hide OBS, keeps the replay buffer on, hides the tray icon, keeps capture on your main monitor, and moves full recordings (the Start Recording button) into the game's folder too.

1. Copy the whole script below, open Notepad, and paste.
2. **File → Save As**: set "Save as type" to **All files**, name it `clip-folders.lua`, and save it somewhere permanent, e.g. your Documents folder.
3. In OBS: **Tools → Scripts → +** → pick `clip-folders.lua`.
4. **Recommended: the felt piano sounds.** Download [felt-piano-press.wav](https://github.com/Abosmra/foss-clipping-setup/raw/main/sounds/felt-piano-press.wav) and [felt-piano-saved.wav](https://github.com/Abosmra/foss-clipping-setup/raw/main/sounds/felt-piano-saved.wav) and save them **in the same folder as `clip-folders.lua`**. The script uses them automatically, no settings needed (if OBS was already open, click the ⟳ reload button in Tools → Scripts). Press plays one soft F note; saved rolls a gentle C major chord after it, so the pair sounds like *got it… done*. They're quiet, warm and free to use (CC0). Without them, the script uses two Windows sounds.
5. Optional, in the same window: change the hotkeys (type them, e.g. `F9`, `Shift+F9`, `Ctrl+Alt+C` or `Mouse4`), pick a different **Clips folder**, use any other `.wav` for the two sounds (leave either empty for silence), or change the **Press sound delay** (default 300 ms; lower feels snappier, but below about 250 ms the sound can end up at the very end of your clip). Left empty, the clips folder is your Recording Path.

<details>
<summary><b>clip-folders.lua</b> (click to expand)</summary>

```lua
-- clip-folders.lua
-- Saves each replay straight into a per-game folder, named like NVIDIA's.
-- Use the "Save clip to game folder" hotkey (default F9), not OBS's own
-- "Save Replay" hotkey. Clips saved another way are moved afterwards.
-- Layout:
--   <root>\<Game>\<Game> YYYY.MM.DD - HH.MM.SS.mp4
-- The game is the foreground window when you press the save hotkey.
-- If it isn't fullscreen (or it's the desktop), the clip goes to "Desktop".

local obs = obslua
local ffi = require("ffi")
local bit = require("bit")

ffi.cdef [[
typedef void* HWND;
typedef void* HANDLE;
typedef void* HMONITOR;
typedef struct { long left, top, right, bottom; } RECT;
typedef struct { unsigned long cbSize; RECT rcMonitor; RECT rcWork; unsigned long dwFlags; } MONITORINFO;
HWND GetForegroundWindow(void);
int GetWindowTextW(HWND hWnd, uint16_t* lpString, int nMaxCount);
int GetClassNameW(HWND hWnd, uint16_t* lpClassName, int nMaxCount);
int GetWindowRect(HWND hWnd, RECT* lpRect);
HMONITOR MonitorFromWindow(HWND hwnd, unsigned long dwFlags);
int GetMonitorInfoW(HMONITOR hMonitor, MONITORINFO* lpmi);
unsigned long GetWindowThreadProcessId(HWND hWnd, unsigned long* lpdwProcessId);
HANDLE OpenProcess(unsigned long dwDesiredAccess, int bInheritHandle, unsigned long dwProcessId);
int QueryFullProcessImageNameW(HANDLE hProcess, unsigned long dwFlags, uint16_t* lpExeName, unsigned long* lpdwSize);
int CloseHandle(HANDLE hObject);
int WideCharToMultiByte(unsigned int CodePage, unsigned long dwFlags, const uint16_t* lpWideCharStr, int cchWideChar, char* lpMultiByteStr, int cbMultiByte, const char* lpDefaultChar, int* lpUsedDefaultChar);
int MultiByteToWideChar(unsigned int CodePage, unsigned long dwFlags, const char* lpMultiByteStr, int cbMultiByte, uint16_t* lpWideCharStr, int cchWideChar);
int PlaySoundW(const uint16_t* pszSound, void* hmod, unsigned long fdwSound);
typedef int (__stdcall *WNDENUMPROC)(HWND, intptr_t);
int EnumWindows(WNDENUMPROC lpEnumFunc, intptr_t lParam);
unsigned long GetCurrentProcessId(void);
int PostMessageW(HWND hWnd, unsigned int Msg, uintptr_t wParam, intptr_t lParam);
int IsWindowVisible(HWND hWnd);
int IsIconic(HWND hWnd);
int ShowWindow(HWND hWnd, int nCmdShow);
int SetForegroundWindow(HWND hWnd);
typedef struct {
    unsigned long cbSize; HWND hWnd; unsigned int uID; unsigned int uFlags; unsigned int uCallbackMessage; void* hIcon;
    uint16_t szTip[128]; unsigned long dwState; unsigned long dwStateMask; uint16_t szInfo[256];
    unsigned int uVersion; uint16_t szInfoTitle[64]; unsigned long dwInfoFlags;
    uint8_t guidItem[16]; void* hBalloonIcon;
} NOTIFYICONDATAW;
int Shell_NotifyIconW(unsigned long dwMessage, NOTIFYICONDATAW* lpData);
typedef struct {
    unsigned long cb; uint16_t DeviceName[32]; uint16_t DeviceString[128];
    unsigned long StateFlags; uint16_t DeviceID[128]; uint16_t DeviceKey[128];
} DISPLAY_DEVICEW;
int EnumDisplayDevicesW(const uint16_t* lpDevice, unsigned long iDevNum, DISPLAY_DEVICEW* lpDisplayDevice, unsigned long dwFlags);
]]
local shell32 = ffi.load("shell32")

local C = ffi.C
local winmm = ffi.load("winmm")
local root_setting = "" -- empty = use OBS's own recording folder (Settings > Output)
-- Default sounds: the felt piano pair if its files sit next to this script
-- (felt-piano-press.wav / felt-piano-saved.wav), otherwise two Windows sounds.
local function default_sound(file, fallback)
    local p = script_path() .. file
    local f = io.open(p, "rb")
    if f then f:close(); return p end
    return fallback
end
local sound = default_sound("felt-piano-press.wav", "C:/Windows/Media/Speech On.wav") -- plays the moment the hotkey is pressed
local saved_sound = default_sound("felt-piano-saved.wav", "C:/Windows/Media/ding.wav") -- plays when the clip is fully written

-- Where clips go: the folder chosen in the script settings, or OBS's recording path.
local function clips_root()
    if root_setting ~= "" then return root_setting end
    local ok, p = pcall(obs.obs_frontend_get_current_record_output_path)
    if ok and p and p ~= "" then return p end
    return (os.getenv("USERPROFILE") or "C:") .. "/Videos"
end
local sound_buf -- keeps the wide string alive while the sound plays async

-- Length of a .wav file in seconds, read from its header (0 if unknown).
local function wav_seconds(path)
    local f = io.open(path, "rb")
    if not f then return 0 end
    local d = f:read(4096) or ""
    f:close()
    local fmt = d:find("fmt ", 1, true)
    local data = d:find("data", 1, true)
    if not fmt or not data or #d < data + 7 or #d < fmt + 19 then return 0 end
    local function u32(i) local a, b, c, e = d:byte(i, i + 3); return a + b * 256 + c * 65536 + e * 16777216 end
    local byterate = u32(fmt + 16) -- "fmt " id, chunk size, format+channels, sample rate, then byte rate
    if byterate == 0 then return 0 end
    return u32(data + 4) / byterate
end

local sound_ends_at = 0 -- when the currently playing sound finishes (ns)

local function play_file(path)
    if path == nil or path == "" then return end
    local n = C.MultiByteToWideChar(65001, 0, path, -1, nil, 0)
    if n <= 0 then return end
    sound_buf = ffi.new("uint16_t[?]", n)
    C.MultiByteToWideChar(65001, 0, path, -1, sound_buf, n)
    winmm.PlaySoundW(sound_buf, nil, 0x00020001 + 0x0002) -- SND_FILENAME | SND_ASYNC | SND_NODEFAULT
    sound_ends_at = obs.os_gettime_ns() + math.floor(wav_seconds(path) * 1e9)
end

-- Saved sound: Windows plays one sound at a time, so if the press sound is
-- still playing, wait for it to finish instead of cutting it off.
local press_pending = false -- the press sound is scheduled but hasn't played yet
local saved_waiting = false -- the clip finished saving before the press sound played
local press_delay_ms = 300  -- delay so the press sound lands after the clip's cut-off point

local function play_saved_now()
    obs.timer_remove(play_saved_now)
    play_file(saved_sound)
end
local function schedule_saved()
    local wait_ms = math.floor((sound_ends_at - obs.os_gettime_ns()) / 1e6)
    print(string.format("[clip-folders] saved sound in %d ms", math.max(wait_ms, 0)))
    if wait_ms > 20 then obs.timer_add(play_saved_now, wait_ms) else play_saved_now() end
end
local function play_saved_sound()
    if saved_sound == nil or saved_sound == "" then return end
    if press_pending then saved_waiting = true; return end -- play it right after the press sound
    schedule_saved()
end

-- Press sound: played a moment after the key, so it isn't recorded into the
-- end of the clip it confirms (the clip's audio runs a little past the key press).
local function play_press_now()
    obs.timer_remove(play_press_now)
    press_pending = false
    play_file(sound)
    if saved_waiting then saved_waiting = false; schedule_saved() end
end
local function play_sound()
    if sound == nil or sound == "" then return end
    if press_delay_ms <= 0 then play_press_now(); return end
    press_pending = true
    obs.timer_add(play_press_now, press_delay_ms)
end

local function wide_to_utf8(buf, len)
    if len <= 0 then return "" end
    local n = C.WideCharToMultiByte(65001, 0, buf, len, nil, 0, nil, nil)
    if n <= 0 then return "" end
    local out = ffi.new("char[?]", n)
    C.WideCharToMultiByte(65001, 0, buf, len, out, n, nil, nil)
    return ffi.string(out, n)
end

local function window_text(hwnd)
    local buf = ffi.new("uint16_t[512]")
    return wide_to_utf8(buf, C.GetWindowTextW(hwnd, buf, 512))
end

local function window_class(hwnd)
    local buf = ffi.new("uint16_t[256]")
    return wide_to_utf8(buf, C.GetClassNameW(hwnd, buf, 256))
end

local function process_name(hwnd)
    local pid = ffi.new("unsigned long[1]")
    C.GetWindowThreadProcessId(hwnd, pid)
    local h = C.OpenProcess(0x1000, 0, pid[0]) -- PROCESS_QUERY_LIMITED_INFORMATION
    if h == nil then return "" end
    local buf = ffi.new("uint16_t[1024]")
    local size = ffi.new("unsigned long[1]", 1024)
    local ok = C.QueryFullProcessImageNameW(h, 0, buf, size)
    C.CloseHandle(h)
    if ok == 0 then return "" end
    local full = wide_to_utf8(buf, size[0])
    return (full:match("([^\\/]+)$") or ""):gsub("%.[Ee][Xx][Ee]$", "")
end

local function is_fullscreen(hwnd)
    local r = ffi.new("RECT")
    if C.GetWindowRect(hwnd, r) == 0 then return false end
    local mi = ffi.new("MONITORINFO")
    mi.cbSize = ffi.sizeof("MONITORINFO")
    if C.GetMonitorInfoW(C.MonitorFromWindow(hwnd, 2), mi) == 0 then return false end
    local m = mi.rcMonitor
    return r.left <= m.left and r.top <= m.top and r.right >= m.right and r.bottom >= m.bottom
end

local function clean(name)
    name = name:gsub("%s*%b()%s*$", "")          -- "Rocket League (64-bit, DX11)" -> "Rocket League"
    name = name:gsub('[<>:"/\\|%?%*%c]', " ")      -- invalid path chars -> space (like NVIDIA)
    name = name:gsub("^%s+", ""):gsub("[%s%.]+$", "")
    if #name > 80 then name = name:sub(1, 80):gsub("[%s%.]+$", "") end
    return name
end

local function current_game()
    local hwnd = C.GetForegroundWindow()
    if hwnd == nil then return "Desktop" end
    local cls = window_class(hwnd)
    local exe = process_name(hwnd)
    if cls == "Progman" or cls == "WorkerW" or cls == "Shell_TrayWnd" or exe:lower() == "explorer" then
        return "Desktop"
    end
    if not is_fullscreen(hwnd) then return "Desktop" end
    local name = clean(window_text(hwnd))
    if name == "" then name = clean(exe) end
    if name == "" then name = "Desktop" end
    return name
end

local function last_replay_path()
    if obs.obs_frontend_get_last_replay then
        local p = obs.obs_frontend_get_last_replay()
        if p and p ~= "" then return p end
    end
    local rb = obs.obs_frontend_get_replay_buffer_output()
    if rb == nil then return nil end
    local cd = obs.calldata_create()
    obs.proc_handler_call(obs.obs_output_get_proc_handler(rb), "get_last_replay", cd)
    local p = obs.calldata_string(cd, "path")
    obs.calldata_destroy(cd)
    obs.obs_output_release(rb)
    return p
end

-- Show/hide the OBS window: send OBS's own tray icon a "clicked" message,
-- so OBS runs its normal show/hide code (same as clicking the tray icon).
local tray_hwnd = nil
local my_pid = C.GetCurrentProcessId()
local enum_cb = ffi.cast("WNDENUMPROC", function(hwnd, _)
    local pid = ffi.new("unsigned long[1]")
    C.GetWindowThreadProcessId(hwnd, pid)
    if pid[0] == my_pid and window_class(hwnd):find("TrayIconMessageWindowClass", 1, true) then
        tray_hwnd = hwnd
        return 0
    end
    return 1
end)

-- The main OBS window: title starts with "OBS " and it belongs to this process.
local main_hwnd = nil
local main_cb = ffi.cast("WNDENUMPROC", function(hwnd, _)
    local pid = ffi.new("unsigned long[1]")
    C.GetWindowThreadProcessId(hwnd, pid)
    if pid[0] == my_pid and window_class(hwnd):find("QWindowIcon", 1, true)
        and window_text(hwnd):sub(1, 4) == "OBS " then
        main_hwnd = hwnd
        return 0
    end
    return 1
end)

-- After OBS starts minimized to the tray, its first "show" leaves the window
-- minimized on the taskbar. Un-minimize it and bring it to the front.
local function restore_if_minimized()
    obs.timer_remove(restore_if_minimized)
    main_hwnd = nil
    C.EnumWindows(main_cb, 0)
    if main_hwnd ~= nil and C.IsWindowVisible(main_hwnd) ~= 0 then
        if C.IsIconic(main_hwnd) ~= 0 then C.ShowWindow(main_hwnd, 9) end -- SW_RESTORE
        C.SetForegroundWindow(main_hwnd)
    end
end

local function toggle_obs_window()
    tray_hwnd = nil
    C.EnumWindows(enum_cb, 0)
    if tray_hwnd == nil then
        print("[clip-folders] tray window not found (is the tray icon enabled?)")
        return
    end
    C.PostMessageW(tray_hwnd, 0x8000 + 101, 0, 0x400) -- WM_APP+101 (Qt tray msg), NIN_SELECT
    obs.timer_add(restore_if_minimized, 300)
end

-- Keep OBS's tray icon removed from the taskbar. OBS still has its (hidden)
-- tray message window, so the Alt+Z toggle above keeps working. Re-checked
-- every few seconds in case Explorer restarts and the icon gets re-added.
local function remove_tray_icon()
    tray_hwnd = nil
    C.EnumWindows(enum_cb, 0)
    if tray_hwnd == nil then return end
    local nid = ffi.new("NOTIFYICONDATAW")
    nid.cbSize = ffi.sizeof("NOTIFYICONDATAW")
    nid.hWnd = tray_hwnd
    nid.uID = 0
    shell32.Shell_NotifyIconW(2, nid) -- NIM_DELETE (no-op if already gone)
end

-- ---------------------------------------------------------------------------
-- Black-clip guard: Windows sometimes renames a monitor internally (after a
-- driver update, cable swap, etc). Display Capture then points at a monitor
-- that no longer exists and records black. Every 30 s we make sure every
-- Display Capture source is on the main (primary) monitor.
-- ---------------------------------------------------------------------------
local function wstr(arr, maxlen)
    local n = 0
    while n < maxlen and arr[n] ~= 0 do n = n + 1 end
    return wide_to_utf8(arr, n)
end

local function current_monitors()
    local list = {}
    local adapter = ffi.new("DISPLAY_DEVICEW")
    adapter.cb = ffi.sizeof("DISPLAY_DEVICEW")
    local i = 0
    while C.EnumDisplayDevicesW(nil, i, adapter, 0) ~= 0 do
        if bit.band(adapter.StateFlags, 0x1) ~= 0 then -- attached to desktop
            local mon = ffi.new("DISPLAY_DEVICEW")
            mon.cb = ffi.sizeof("DISPLAY_DEVICEW")
            if C.EnumDisplayDevicesW(adapter.DeviceName, 0, mon, 1) ~= 0 then -- EDD_GET_DEVICE_INTERFACE_NAME
                local id = wstr(mon.DeviceID, 128)
                if id ~= "" then
                    table.insert(list, { id = id, primary = bit.band(adapter.StateFlags, 0x4) ~= 0 })
                end
            end
        end
        i = i + 1
    end
    return list
end

local function fix_display_capture()
    local main = nil
    for _, m in ipairs(current_monitors()) do
        if m.primary then main = m end
    end
    if main == nil then return end
    local sources = obs.obs_enum_sources()
    if sources == nil then return end
    for _, src in ipairs(sources) do
        if obs.obs_source_get_unversioned_id(src) == "monitor_capture" then
            local s = obs.obs_source_get_settings(src)
            local id = obs.obs_data_get_string(s, "monitor_id")
            if id:lower() ~= main.id:lower() then
                obs.obs_data_set_string(s, "monitor_id", main.id)
                obs.obs_source_update(src, s)
                print("[clip-folders] Display Capture set to the main monitor: " .. main.id .. " (was " .. id .. ")")
            end
            obs.obs_data_release(s)
        end
    end
    obs.source_list_release(sources)
end

-- ---------------------------------------------------------------------------
-- Full recordings (Start/Stop Recording button): while recording, note which
-- fullscreen game is in front every few seconds; when it stops, move the file
-- into that game's folder, named like the clips.
-- ---------------------------------------------------------------------------
local rec_counts = nil
local rec_start = nil

local function sample_recording_game()
    if rec_counts == nil then return end
    local g = current_game()
    if g ~= "Desktop" then rec_counts[g] = (rec_counts[g] or 0) + 1 end
end

local function recording_game()
    local best, n = "Desktop", 0
    for g, c in pairs(rec_counts or {}) do
        if c > n then best, n = g, c end
    end
    return best
end

local function move_recording()
    local ok, src = pcall(obs.obs_frontend_get_last_recording)
    if not ok or not src or src == "" then
        print("[clip-folders] could not find the last recording to move")
        return
    end
    local game = recording_game()
    local ext = src:match("(%.[^%.\\/]+)$") or ".mp4"
    local dir = clips_root():gsub("[\\/]+$", "") .. "/" .. game
    obs.os_mkdirs(dir)
    local base = dir .. "/" .. game .. " " .. os.date("%Y.%m.%d - %H.%M.%S", rec_start or os.time())
    local dst, i = base .. ext, 2
    while obs.os_file_exists(dst) do dst = base .. " (" .. i .. ")" .. ext; i = i + 1 end
    if obs.os_rename(src, dst) == 0 then
        print("[clip-folders] recording " .. src .. " -> " .. dst)
    else
        print("[clip-folders] failed to move recording " .. src .. " -> " .. dst)
    end
end

local hotkey_id = nil
local show_hotkey_id = nil
local pending_dir = nil -- set when our hotkey pointed the replay buffer at a game folder

-- Our own save hotkey: point the replay buffer at the game folder first,
-- so OBS writes (and reports) the final path directly.
local function save_clip()
    local rb = obs.obs_frontend_get_replay_buffer_output()
    if rb == nil then return end
    if not obs.obs_output_active(rb) then obs.obs_output_release(rb); return end
    play_sound() -- chime the instant the key is pressed; the file is written in the background
    local game = current_game()
    local dir = clips_root():gsub("[\\/]+$", "") .. "/" .. game
    obs.os_mkdirs(dir)
    local s = obs.obs_data_create()
    obs.obs_data_set_string(s, "directory", dir)
    obs.obs_data_set_string(s, "format", game:gsub("%%", "") .. " %CCYY.%MM.%DD - %hh.%mm.%ss")
    obs.obs_output_update(rb, s)
    obs.obs_data_release(s)
    obs.obs_output_release(rb)
    pending_dir = dir
    obs.obs_frontend_replay_buffer_save()
end

-- Always keep the replay buffer running, however OBS was started.
local function ensure_replay_buffer()
    obs.timer_remove(ensure_replay_buffer)
    if not obs.obs_frontend_replay_buffer_active() then
        print("[clip-folders] starting replay buffer")
        obs.obs_frontend_replay_buffer_start()
    end
end

local function on_event(event)
    if event == obs.OBS_FRONTEND_EVENT_FINISHED_LOADING then
        obs.timer_add(ensure_replay_buffer, 2000)
        fix_display_capture()
        return
    end
    if event == obs.OBS_FRONTEND_EVENT_RECORDING_STARTED then
        rec_counts, rec_start = {}, os.time()
        sample_recording_game()
        obs.timer_add(sample_recording_game, 3000)
        return
    end
    if event == obs.OBS_FRONTEND_EVENT_RECORDING_STOPPED then
        obs.timer_remove(sample_recording_game)
        move_recording()
        rec_counts, rec_start = nil, nil
        return
    end
    if event ~= obs.OBS_FRONTEND_EVENT_REPLAY_BUFFER_SAVED then return end
    play_saved_sound() -- the clip is fully written now
    local src = last_replay_path()
    if not src or src == "" then return end
    if pending_dir and src:gsub("\\", "/"):sub(1, #pending_dir + 1):lower() == (pending_dir .. "/"):lower() then
        pending_dir = nil
        print("[clip-folders] saved " .. src)
        return -- already in the right place
    end
    pending_dir = nil
    -- Saved some other way (e.g. tray menu): move it like before.
    local game = current_game()
    local ext = src:match("(%.[^%.\\/]+)$") or ".mp4"
    local dir = clips_root():gsub("[\\/]+$", "") .. "/" .. game
    obs.os_mkdirs(dir)
    local base = dir .. "/" .. game .. " " .. os.date("%Y.%m.%d - %H.%M.%S")
    local dst, i = base .. ext, 2
    while obs.os_file_exists(dst) do dst = base .. " (" .. i .. ")" .. ext; i = i + 1 end
    if obs.os_rename(src, dst) == 0 then
        print("[clip-folders] " .. src .. " -> " .. dst)
    else
        print("[clip-folders] failed to move " .. src .. " -> " .. dst)
    end
end

-- ---------------------------------------------------------------------------
-- Hotkeys, typed as text in the script settings: "F9", "Alt+Z", "Ctrl+Shift+F10",
-- "Mouse4". The text fields are the source of truth; they are applied when OBS
-- starts and whenever you change them.
-- ---------------------------------------------------------------------------
local key_aliases = {
    ESC = "ESCAPE", ENTER = "RETURN", DEL = "DELETE", INS = "INSERT",
    PGUP = "PAGEUP", PGDN = "PAGEDOWN", PRINTSCREEN = "PRINT", PRTSC = "PRINT",
    SPACEBAR = "SPACE", BACK = "BACKSPACE", CAPSLOCK = "CAPSLOCK",
    MOUSE1 = "MOUSE1", MOUSE2 = "MOUSE2", MOUSE3 = "MOUSE3", MOUSE4 = "MOUSE4", MOUSE5 = "MOUSE5",
}

-- Turns "Ctrl+Shift+F10" into an OBS hotkey binding array, or nil + reason.
local function parse_hotkey(text)
    local arr = obs.obs_data_array_create()
    text = (text or ""):gsub("%s", "")
    if text == "" then return arr end -- empty = no hotkey
    local k = obs.obs_data_create()
    local key = nil
    for part in text:gmatch("[^+]+") do
        local u = part:upper()
        if u == "CTRL" or u == "CONTROL" then obs.obs_data_set_bool(k, "control", true)
        elseif u == "ALT" then obs.obs_data_set_bool(k, "alt", true)
        elseif u == "SHIFT" then obs.obs_data_set_bool(k, "shift", true)
        elseif u == "WIN" or u == "WINDOWS" then obs.obs_data_set_bool(k, "command", true)
        elseif key then
            obs.obs_data_release(k); obs.obs_data_array_release(arr)
            return nil, "more than one key in \"" .. text .. "\""
        else
            u = key_aliases[u] or u
            if u:match("^NUMPAD%d$") then u = "NUM" .. u:sub(-1) end
            key = "OBS_KEY_" .. u
        end
    end
    if key == nil or obs.obs_key_from_name(key) == (obs.OBS_KEY_NONE or 0) then
        obs.obs_data_release(k); obs.obs_data_array_release(arr)
        return nil, "unknown key in \"" .. text .. "\""
    end
    obs.obs_data_set_string(k, "key", key)
    obs.obs_data_array_push_back(arr, k)
    obs.obs_data_release(k)
    return arr
end

local save_key_text, show_key_text = "F9", "Alt+Z"
local applied = {}

local function apply_hotkey(id, text, label)
    if id == nil or applied[id] == text then return end
    local arr, err = parse_hotkey(text)
    if arr == nil then
        print("[clip-folders] " .. label .. " hotkey not changed: " .. err)
        return
    end
    obs.obs_hotkey_load(id, arr)
    obs.obs_data_array_release(arr)
    applied[id] = text
    print("[clip-folders] " .. label .. " hotkey: " .. (text ~= "" and text or "(none)"))
end

function script_description()
    return "ShadowPlay-style clipping for OBS: saves the replay into a per-game folder, " ..
           "shows/hides OBS with a hotkey, keeps the replay buffer on and hides the tray icon.\n\n" ..
           "Hotkeys: type them below, e.g. F9, Alt+Z, Ctrl+Shift+F10, Mouse4. Leave empty for none."
end

function script_properties()
    local p = obs.obs_properties_create()
    obs.obs_properties_add_text(p, "save_key", "Save clip hotkey", obs.OBS_TEXT_DEFAULT)
    obs.obs_properties_add_text(p, "show_key", "Show/hide OBS hotkey", obs.OBS_TEXT_DEFAULT)
    obs.obs_properties_add_path(p, "root", "Clips folder (empty = OBS recording path)", obs.OBS_PATH_DIRECTORY, nil, nil)
    obs.obs_properties_add_path(p, "sound", "Sound when you press the hotkey (.wav, empty = none)", obs.OBS_PATH_FILE, "WAV files (*.wav)", "C:/Windows/Media")
    obs.obs_properties_add_path(p, "saved_sound", "Sound when the clip is fully saved (.wav, empty = none)", obs.OBS_PATH_FILE, "WAV files (*.wav)", "C:/Windows/Media")
    obs.obs_properties_add_int(p, "press_delay", "Press sound delay (ms, keeps it out of the clip)", 0, 2000, 50)
    return p
end

function script_defaults(settings)
    obs.obs_data_set_default_string(settings, "save_key", "F9")
    obs.obs_data_set_default_string(settings, "show_key", "Alt+Z")
    obs.obs_data_set_default_string(settings, "root", "")
    obs.obs_data_set_default_string(settings, "sound", default_sound("felt-piano-press.wav", "C:/Windows/Media/Speech On.wav"))
    obs.obs_data_set_default_string(settings, "saved_sound", default_sound("felt-piano-saved.wav", "C:/Windows/Media/ding.wav"))
    obs.obs_data_set_default_int(settings, "press_delay", 300)
end

function script_update(settings)
    root_setting = obs.obs_data_get_string(settings, "root") or ""
    sound = obs.obs_data_get_string(settings, "sound")
    saved_sound = obs.obs_data_get_string(settings, "saved_sound")
    press_delay_ms = obs.obs_data_get_int(settings, "press_delay")
    print("[clip-folders] sounds: press=" .. (sound ~= "" and sound or "(none)") .. "  saved=" .. (saved_sound ~= "" and saved_sound or "(none)"))
    save_key_text = obs.obs_data_get_string(settings, "save_key") or ""
    show_key_text = obs.obs_data_get_string(settings, "show_key") or ""
    apply_hotkey(hotkey_id, save_key_text, "Save clip")
    apply_hotkey(show_hotkey_id, show_key_text, "Show/hide")
end

function script_load(settings)
    obs.obs_frontend_add_event_callback(on_event)
    -- If the script is (re)loaded after OBS finished starting, check right away.
    obs.timer_add(ensure_replay_buffer, 5000)
    obs.timer_add(remove_tray_icon, 3000)
    obs.timer_add(fix_display_capture, 30000)
    hotkey_id = obs.obs_hotkey_register_frontend("clip_folders_save", "Save clip to game folder",
        function(pressed) if pressed then save_clip() end end)
    show_hotkey_id = obs.obs_hotkey_register_frontend("clip_folders_toggle_window", "Show/hide OBS window",
        function(pressed) if pressed then toggle_obs_window() end end)
    script_update(settings)
end
```

</details>

### 7. Start with Windows, already recording

Open PowerShell, paste this one line, and press Enter:

```powershell
$s=(New-Object -ComObject WScript.Shell).CreateShortcut("$([Environment]::GetFolderPath('Startup'))\OBS Clipping.lnk"); $s.TargetPath="$env:ProgramFiles\obs-studio\bin\64bit\obs64.exe"; $s.Arguments="--startreplaybuffer --minimize-to-tray --disable-shutdown-check"; $s.WorkingDirectory="$env:ProgramFiles\obs-studio\bin\64bit"; $s.Save(); "Done: OBS will start hidden with Windows."
```

That puts an **OBS Clipping** shortcut in your Startup folder, so OBS starts hidden with Windows and the replay buffer already running. **To undo it** (OBS stops starting with Windows), paste this line into PowerShell:

```powershell
$f="$([Environment]::GetFolderPath('Startup'))\OBS Clipping.lnk"; if (Test-Path $f) { Remove-Item $f; "Removed: OBS no longer starts with Windows." } else { "Nothing to remove: no OBS Clipping shortcut in Startup." }
```
### 8. Test it

Restart OBS (or your PC), play anything fullscreen for a bit, press `F9`. You should hear the press sound, then the saved sound, and a clip should appear in `<clips folder>\<Game name>\`.

To close OBS completely: `Alt` + `Z` → File → Exit.

---

## Trim and share to Discord

Two right-click entries for saved clips: one opens the clip in LosslessCut to cut it down, the other makes a small copy that fits Discord's 10 MB upload limit.

### 1. Install FFmpeg and LosslessCut

- **FFmpeg** does the compressing. Open PowerShell and run:

  ```powershell
  winget install Gyan.FFmpeg
  ```

- **LosslessCut** trims clips instantly without losing quality. Download the Windows build from [its GitHub releases page](https://github.com/mifi/lossless-cut/releases) and extract it somewhere permanent, e.g. `C:\Program Files\LosslessCut-win-x64`.

### 2. Add the right-click entries

Open a **new** PowerShell window, paste the whole installer below, and press Enter. It needs no admin rights and only changes your own user's right-click menu. If it can't find LosslessCut on its own, it asks for the path to `LosslessCut.exe`.

<details>
<summary><b>Installer</b> (click to expand)</summary>

```powershell
& {
# Clip tools installer: adds "Trim in LosslessCut" and "Compress for Discord (10 MB)"
# to the right-click menu of video files. Per-user only, no admin needed.
$dir  = Join-Path $env:USERPROFILE 'ClipTools'
$root = 'HKCU:\Software\Classes\SystemFileAssociations'
$types = 'video', '.ts', '.flv'   # "video" covers mp4, mkv, mov, webm, avi...
New-Item -ItemType Directory -Force -Path $dir | Out-Null

@'
# discord-compress.ps1
# Right-click a clip -> "Compress for Discord (10 MB)".
# Makes a copy next to the original that fits under the size limit: 720p 30 fps,
# H.264 (plays inline in Discord everywhere), at most 2 Mbps. Originals are untouched.
# Uses the GPU encoder it finds (NVIDIA, then AMD, then Intel), else the CPU.

param(
    [int]$TargetMB = 10,
    [Parameter(ValueFromRemainingArguments = $true)][string[]]$Files
)

$ErrorActionPreference = 'Stop'
try { Start-Transcript -LiteralPath (Join-Path $PSScriptRoot 'last-run.log') -Force | Out-Null } catch {}
trap { Write-Host "Error: $($_.Exception.Message)" -ForegroundColor Red; try { Stop-Transcript | Out-Null } catch {}; Read-Host "Press Enter to close"; exit 1 }
if (-not $Files -or $Files.Count -eq 0) { Write-Host "No file was passed in. Right-click a video -> Compress for Discord (10 MB)." -ForegroundColor Red; Read-Host "Press Enter to close"; exit 1 }

$bin = Join-Path $env:USERPROFILE 'scoop\apps\ffmpeg-shared\current\bin'
$ffmpeg = Join-Path $bin 'ffmpeg.exe'; $ffprobe = Join-Path $bin 'ffprobe.exe'
if (-not (Test-Path $ffmpeg)) {
    $c = Get-Command ffmpeg -ErrorAction SilentlyContinue
    if (-not $c) { throw 'ffmpeg was not found. Install it with "winget install Gyan.FFmpeg", then sign out and back in.' }
    $ffmpeg = $c.Source; $ffprobe = Join-Path (Split-Path $ffmpeg) 'ffprobe.exe'
}

# Pick the first H.264 encoder that actually works on this PC (a tiny test encode).
# Set CLIPTOOLS_ENCODER to force one, e.g. libx264.
function Test-Encoder($name) {
    & $ffmpeg -hide_banner -loglevel quiet -f lavfi -i "color=c=black:s=1280x720:r=30:d=0.2" -c:v $name -f null - 2>$null
    return $LASTEXITCODE -eq 0
}
$encoder = $env:CLIPTOOLS_ENCODER
if (-not $encoder) {
    foreach ($e in 'h264_nvenc', 'h264_amf', 'h264_qsv') { if (Test-Encoder $e) { $encoder = $e; break } }
    if (-not $encoder) { $encoder = 'libx264' }
}
$encName = @{ h264_nvenc = 'NVIDIA GPU'; h264_amf = 'AMD GPU'; h264_qsv = 'Intel GPU'; libx264 = 'CPU (slower)' }[$encoder]
Write-Host "Encoder: $encName" -ForegroundColor DarkGray

function Get-EncoderArgs($kbps) {
    $rate = @('-b:v', "${kbps}k", '-maxrate', "${kbps}k", '-bufsize', "$($kbps * 2)k")
    switch ($encoder) {
        'h264_nvenc' { @('-c:v', 'h264_nvenc', '-preset', 'p6', '-tune', 'hq', '-rc', 'cbr', '-multipass', 'qres') + $rate }
        'h264_amf'   { @('-c:v', 'h264_amf', '-quality', 'quality', '-rc', 'cbr') + $rate }
        'h264_qsv'   { @('-c:v', 'h264_qsv', '-preset', 'slower') + $rate }
        default      { @('-c:v', 'libx264', '-preset', 'medium') + $rate }
    }
}

$limitBytes = $TargetMB * 1000 * 1000          # stay under Discord's limit with margin
$failed = $false

foreach ($file in $Files) {
    if (-not (Test-Path -LiteralPath $file)) { continue }
    $item = Get-Item -LiteralPath $file
    Write-Host ""
    Write-Host "== $($item.Name) -> under $TargetMB MB" -ForegroundColor Cyan

    $dur = [double](& $ffprobe -v error -show_entries format=duration -of csv=p=0 -- $item.FullName)
    if (-not $dur -or $dur -le 0) { Write-Host "Couldn't read the clip length, skipped." -ForegroundColor Red; $failed = $true; continue }

    $out = Join-Path $item.DirectoryName ("{0} (Discord {1}MB).mp4" -f $item.BaseName, $TargetMB)
    $factor = 0.92
    for ($try = 1; $try -le 3; $try++) {
        $totalKbps = [math]::Floor($limitBytes * 8 / 1000 / $dur * $factor)
        $audioKbps = if ($totalKbps -ge 600) { 96 } else { 64 }
        # Always 720p30, low bitrate: at most 2 Mbps, less if needed to fit the limit.
        $videoKbps = [math]::Min($totalKbps - $audioKbps, 2000)
        if ($videoKbps -lt 150) {
            Write-Host ("Too long for {0} MB ({1:N0} s). Trim it first, e.g. in LosslessCut." -f $TargetMB, $dur) -ForegroundColor Red
            $failed = $true; break
        }
        $h = 720; $fps = 30
        Write-Host ("Pass {0}: {1}p{2}, video {3} kbps, audio {4} kbps" -f $try, $h, $fps, $videoKbps, $audioKbps)

        $vargs = Get-EncoderArgs $videoKbps
        & $ffmpeg -hide_banner -loglevel error -stats -y -i $item.FullName `
            -map 0:v:0 -map 0:a:0? `
            -vf "scale=-2:'min($h,ih)':flags=lanczos,fps=$fps,format=yuv420p" `
            @vargs `
            -c:a aac -b:a "${audioKbps}k" -ac 2 -movflags +faststart $out
        if ($LASTEXITCODE -ne 0) { Write-Host "ffmpeg failed." -ForegroundColor Red; $failed = $true; break }

        $size = (Get-Item -LiteralPath $out).Length
        $frames = [int](& $ffprobe -v quiet -select_streams v:0 -count_packets -show_entries stream=nb_read_packets -of csv=p=0 -- $out)
        if ($frames -lt 10) {
            Remove-Item -LiteralPath $out -ErrorAction SilentlyContinue
            Write-Host "The source video couldn't be read (it may be damaged). Nothing was created." -ForegroundColor Red
            $failed = $true; break
        }
        if ($size -le $limitBytes) {
            Write-Host ("Done: {0}  ({1:N1} MB)" -f (Split-Path $out -Leaf), ($size / 1MB)) -ForegroundColor Green
            break
        }
        Write-Host ("{0:N1} MB is still over the limit, retrying smaller..." -f ($size / 1MB)) -ForegroundColor Yellow
        $factor *= 0.85
        if ($try -eq 3) { Write-Host "Couldn't get it under the limit. Trim the clip first." -ForegroundColor Red; $failed = $true }
    }
}

try { Stop-Transcript | Out-Null } catch {}
# Close straight away when everything worked; keep the window open on errors.
if ($failed) { Write-Host ""; Read-Host "Press Enter to close" }
'@ | Set-Content -LiteralPath (Join-Path $dir 'discord-compress.ps1') -Encoding UTF8

@'
@echo off
rem Send To launcher for discord-compress.ps1 (logs what Explorer passed, keeps the window open on failure)
title Discord (10 MB)
echo %date% %time% args: %* > "%~dp0launcher.log"
if "%~1"=="" (
  echo No file was passed in. Right-click a video, then Send to, then Discord ^(10 MB^).
  pause
  exit /b 1
)
"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -ExecutionPolicy Bypass -File "%~dp0discord-compress.ps1" -TargetMB 10 %*
set rc=%errorlevel%
echo exit code %rc% >> "%~dp0launcher.log"
if not "%rc%"=="0" (
  echo.
  echo Something went wrong ^(exit code %rc%^).
  pause
)
'@ | Set-Content -LiteralPath (Join-Path $dir 'discord-10mb.cmd') -Encoding ASCII

function Add-MenuEntry($key, $label, $icon, $command) {
    foreach ($t in $types) {
        $p = "$root\$t\shell\$key"
        New-Item -Path "$p\command" -Force | Out-Null
        Set-ItemProperty -LiteralPath $p -Name '(default)' -Value $label
        Set-ItemProperty -LiteralPath $p -Name 'Icon' -Value $icon
        Set-ItemProperty -LiteralPath "$p\command" -Name '(default)' -Value $command
    }
    Write-Host "Added: $label" -ForegroundColor Green
}

$cmdPath = Join-Path $dir 'discord-10mb.cmd'
$discordIcon = if (Test-Path "$env:LOCALAPPDATA\Discord\app.ico") { "$env:LOCALAPPDATA\Discord\app.ico" } else { "$env:WINDIR\System32\imageres.dll,190" }
Add-MenuEntry 'Discord10MB' 'Compress for Discord (10 MB)' $discordIcon "`"$cmdPath`" `"%1`""

$lc = @("$env:ProgramFiles\LosslessCut-win-x64\LosslessCut.exe", "$env:ProgramFiles\LosslessCut\LosslessCut.exe",
        "$env:LOCALAPPDATA\Programs\LosslessCut\LosslessCut.exe", "$env:USERPROFILE\Desktop\LosslessCut-win-x64\LosslessCut.exe",
        "$env:USERPROFILE\Downloads\LosslessCut-win-x64\LosslessCut.exe") | Where-Object { Test-Path -LiteralPath $_ } | Select-Object -First 1
if (-not $lc) {
    $ws = New-Object -ComObject WScript.Shell
    $found = Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu", "$env:ProgramData\Microsoft\Windows\Start Menu", "$env:USERPROFILE\Desktop" -Recurse -Filter 'LosslessCut*.lnk' -ErrorAction SilentlyContinue | Select-Object -First 1
    if ($found) { $lc = $ws.CreateShortcut($found.FullName).TargetPath }
}
if (-not $lc -or -not (Test-Path -LiteralPath $lc)) {
    $lc = (Read-Host 'Paste the full path to LosslessCut.exe (or press Enter to skip)').Trim('"', ' ')
}
if ($lc -and (Test-Path -LiteralPath $lc)) {
    Add-MenuEntry 'LosslessCutTrim' 'Trim in LosslessCut' "$lc,0" "`"$lc`" `"%1`""
} else {
    Write-Host 'Skipped "Trim in LosslessCut" (LosslessCut not found). Run this again after installing it.' -ForegroundColor Yellow
}
if (-not (Get-Command ffmpeg -ErrorAction SilentlyContinue)) {
    Write-Host 'Note: ffmpeg was not found. Run "winget install Gyan.FFmpeg", then sign out and back in.' -ForegroundColor Yellow
}
Write-Host 'Done. Right-click a video > Show more options.'
}
```

</details>

### 3. Use them

Right-click a clip → **Show more options** (or `Shift` + right-click):

- **Trim in LosslessCut**: set the start and end, click Export. The trimmed copy lands next to the original.
- **Compress for Discord (10 MB)**: makes `… (Discord 10MB).mp4` next to the original, at 720p 30 fps and at most 2 Mbps. A black window shows progress while it works.

For the sharpest Discord clips, trim to about 30 seconds first, then compress. Longer clips have to be squeezed much harder to fit in 10 MB. The compressor uses your graphics card's encoder automatically (NVIDIA, AMD or Intel) and falls back to the CPU if none works. The window closes by itself when it's done, and stays open only if something went wrong.

### 4. Uninstall (optional)

To remove both right-click entries and the tool files, open PowerShell, paste this one line, and press Enter:

```powershell
& { foreach ($t in 'video', '.ts', '.flv') { foreach ($k in 'Discord10MB', 'LosslessCutTrim') { $p = "HKCU:\Software\Classes\SystemFileAssociations\$t\shell\$k"; if (Test-Path $p) { Remove-Item $p -Recurse -Force } } }; Remove-Item "$env:USERPROFILE\ClipTools" -Recurse -Force -ErrorAction SilentlyContinue; "Removed: Trim in LosslessCut and Compress for Discord (10 MB)" }
```

It only deletes the two menu entries it added and the `ClipTools` folder in your user folder. Your clips, OBS and LosslessCut stay as they are.

---

## Optional extras

- **Cleaner mic in clips:** Audio Mixer → **⋮** under Mic/Aux → Filters → add **Noise Suppression** (RNNoise), then **Noise Gate** and **Compressor**. It only affects your clips, not what Discord hears.
- **Tidier window:** the **Docks** menu lets you untick Scenes and Scene Transitions, then Lock Docks.
- **Windowed games** are saved to the **Desktop** folder. Play fullscreen or borderless to get a game folder.

## About the script

The script is plain Lua that runs inside OBS. It reads the active window's title to name the game folder and calls only Windows and OBS functions. It doesn't download or send anything.

