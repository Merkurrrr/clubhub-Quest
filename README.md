# ClubHub

ClubHub is a social multiplayer prototype built in Unity 6000.6.12f1. The source project is based on Unity's VR Multiplayer template. ClubHub uses its existing URP, Input System, OpenXR, Netcode for GameObjects, Unity Transport, Multiplayer Services, and Vivox packages. The original template scenes and prefabs are available under `Assets/Scenes` and `Assets/VRMPAssets`.

## Standalone Quest

The standalone Quest build runs directly on the headset. Build the APK with Unity’s standard Android target using Android 10 (API 29) minimum, IL2CPP, and ARM64. See [QUEST.md](QUEST.md) for the build command and headset controls.

In the headset, press **Y** or the left controller’s **Menu** button to open **ClubHub Settings**. Use either thumbstick to select **Move**, then press the right trigger to switch between the left and right movement sticks. The game saves your choice on the headset. Movement follows the direction you face.

## Start in DormRoom

Open `Assets/ClubHub/Scenes/DormRoom.unity` in the matching Unity Editor and enter Play Mode. DormRoom is the first scene in the ClubHub build. Try the duvet color interaction, toss the desk ball, then use the Club Center door. ClubCenter has reception, a lounge, basketball hoops, whiteboards, and portals to Practice, Lounge, and DormRoom. Duvet finishes and whiteboard notes save on the current device.

On Linux, if OpenXR Project Validation prevents desktop Play Mode, disable the OpenXR provider temporarily in **Project Settings → XR Plug-in Management → Standalone**. Re-enable it for the Windows PCVR build. The ClubHub Desktop build menu excludes Standalone XR loaders for the build and restores the Editor's loader list afterward.

| Action | Desktop | PCVR |
| --- | --- | --- |
| Move | WASD | Left thumbstick |
| Look | Mouse | Head tracking |
| Turn | Mouse | Right thumbstick. Press T on the companion keyboard to switch snap and smooth turning |
| Jump | Space | — |
| Interact | E | Aim the right-hand ray and press trigger |
| Grab | Left click | Hold right grip near a prop |
| Release / throw | Left click to release, right click to throw | Release right grip while moving the hand |
| Teleport | — | Hold the left primary face button and use the right trigger while pointing at the floor |
| Rooms, notes, settings | Esc | Left menu or secondary button, or Esc. Use the companion window's mouse and keyboard |

| Action | Standalone Quest | PhoneVR |
| --- | --- | --- |
| Move | Left thumbstick by default. Change it in Settings | Use Teleport |
| Look | Head tracking | Phone motion |
| Turn | Turn your head or body | Turn your phone |
| Interact | Aim the right-hand ray and press trigger | Aim with your gaze or tracked hand until the meter fills |
| Grab | Hold the right trigger near a prop | Pinch near a prop with hand tracking enabled in the Web build |
| Release / throw | Release the right trigger | Release the pinch in hand tracking mode |
| Teleport | — | Select **Teleport** in the gaze menu, then look at a clear floor spot for three seconds |
| Open menu | Press Y or the left Menu button | Select the floating menu in the game world |
| Sleep in bed | Press X near the bed | — |

See [PhoneVR](#phonevr) for setup and controls.

## Multiplayer

Enter ClubCenter and open the menu. Set a username, then choose a connection mode.

- **LAN** — Use **Host LAN** on one copy and **Join LAN** on the other with the host's IPv4 address. Use `127.0.0.1` for two copies on the same computer. LAN uses UDP port 7777.
- **Online** — Link the Unity project to your organization/project in **Project Settings → Services**. In Unity Cloud, configure the same environment for Authentication with anonymous sign-in, Multiplayer Services sessions, and Relay. Build both profiles with the same project and environment. Use the public room list or share a room's join code privately. The source project currently has an empty Cloud project ID.
- **Voice** — Configure Vivox in the same Unity Cloud project to enable the optional online room voice channel. Voice is opt-in and joins with the microphone muted. The room menu has local participant mute, avatar block, and local report controls. Reports save one record on the device and have no submission or review backend.

Room membership is confined to ClubCenter in this prototype. Leave the room from the menu to use a portal. Start with a two-client LAN check before validating Relay or voice.

## Build profiles

The ClubHub menu creates the profile assets with a shared scene list. The profile assets must be generated in Unity once the Editor can start.

| Profile | Target | Setup |
| --- | --- | --- |
| ClubHub Desktop | Linux x86_64 | **ClubHub → Create Desktop Build Profile**, then **ClubHub → Build Desktop** |
| ClubHub PCVR | Windows x86_64 | **ClubHub → Create PCVR Build Profile**, activate it in **File → Build Profiles**, verify OpenXR Standalone settings, then build |

If an older editor session logged an OpenXR NullReferenceException while building, allow scripts to reload. ClubHub repairs missing OpenXR feature references on reload. You can also run **ClubHub → Repair OpenXR Settings**. Use **ClubHub → Build Desktop** for Linux so its build excludes the Standalone XR loader.

PCVR requires the Windows build support module, an active Windows OpenXR runtime, and the matching controller interaction profile. Use the OpenXR **Project Validation** page for graphics API and controller requirements. The PCVR profile adds `CLUBHUB_PCVR`; the project uses the existing Standalone OpenXR provider.

## Performance

ClubHub reuses the template's URP asset. The scenes use simple instancing-enabled materials, static geometry flags for lightmapping and occlusion, minimal runtime lighting without realtime shadows, and no new post-processing. Desktop starts at the Low graphics setting with reduced render scale and texture resolution. Lightmap and occlusion data still need to be baked in Unity. See [PROGRESS.md](PROGRESS.md) for what has been verified.

## PhoneVR

1. Open [ClubHub](https://clubhub-gamehub.masd63812.workers.dev/) in your phone browser. Wait for the game to load, tap **Start phone VR**, and allow motion access.
2. Hold your phone sideways and move it slightly to start the split-screen view. Use **Enter fullscreen** if offered. On iPhone, open ClubHub from the Home Screen if Safari keeps its browser bar visible.
3. Look at the floating menu button until it opens. Select **Teleport**, then hold your gaze on a clear floor spot for three seconds. Select **Teleport** again before each jump.

- **Gaze controls.** Look at an interactive object until the meter fills. On a whiteboard, keep the reticle over the board to draw after the marker activates.
- **Hand tracking.** Select **Hands on** and allow camera access. Point at a menu button and hold the **+** on it for about a second. Pinch to grab a prop, then release the pinch to drop it. Point at the whiteboard to draw. Teleport still uses your gaze after you select it from the menu.
- **Rooms.** Use **Join room** or **Create room** on the start screen. In VR, **Join room** opens the in-game keypad. Enter the four-digit code and select **Enter**.
- **Recording.** Use **Record mode** in the floating menu to capture a single view. **Spawn camera** creates a third-person camera you can reposition with hand tracking.

## Cloud-hosted Web build

The Web client renders the rooms directly in the browser. It supports browser mouse/keyboard play and a phone orientation mode with split eye views, the world-space gaze menu, and whiteboard drawing. **Teleport** must be selected in the gaze menu before each three-second floor dwell.

1. In Unity Hub, go to **Installs → Unity 6000.6.12f1 → Manage → Add modules** and install **Web Build Support**.
2. Open the project, select **ClubHub → Create Web Build Profile**, and activate **ClubHub Web** in **File → Build Profiles**. Confirm that the Web template is **ClubHub**.
3. Build into `Build/Web`. The output should contain `index.html`, the generated `Build/` files and the web app manifest. Keep the whole directory together for deployment.
4. The current build is published at `https://clubhub-gamehub.masd63812.workers.dev/`. The deployed package uses the ClubHub viewer and Brotli-compressed Unity assets. GameHub streams the asset parts with the matching content types. Rebuild and republish to update the browser game.

The deployed GameHub uses D1 for room codes and expiration and a Durable Object per room for connections and player poses. Its cloud-browser smoke test created a room, joined twice, relayed a pose, and observed the count drop after disconnect. Physics props, whiteboard strokes and voice are local or unavailable in this initial Web client. The Linux Desktop and PCVR room systems still use their existing backend.
