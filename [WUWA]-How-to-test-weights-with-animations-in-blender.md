# WuWa Animation Extraction & Import Guide

## 🛠️ Requirements

### ✅ WuWa Installed

Obviously, you need the game installed.

### ✅ FModel (with animation fix)

Use the custom fork with animation support.
Direct file links:

* 🔹 [FModel.exe (Discord CDN, will expire)](https://cdn.discordapp.com/attachments/1242494993927766147/1373032529321525298/FModel.exe?ex=687df870&is=687ca6f0&hm=f617d8669e4d4011b8577d6f78da0328c4e2a73d0abe21c3b7a5a18bdc922f38)
* 🔹 [Reupload link (yowai)](https://yowai.bbaka.moe/6axweEyAsfnq.exe)
* 🔹 [Message from maintainer (Discord)](https://discord.com/channels/637265123144237061/1242494993927766147/1373032529644228648)

### ✅ Blender Addons

* 🔹 **PSK/PSA Importer** (Blender 3.6/4.0+):
  [DarklightGames/io\_scene\_psk\_psa](https://github.com/DarklightGames/io_scene_psk_psa)

* 🔹 **UEFormat Importer** (Blender 4.0+ only):
  [h4lfheart/UEFormat](https://github.com/h4lfheart/UEFormat/tree/blender)

* 🔹 **XXMI Armature Addon**:
  [Seris0/Gustav0 - ArmatureXXMI](https://github.com/Seris0/Gustav0/tree/main/Addons/ArmatureXXMI)

### ✅ WW AES Keys

* 🔹 [AES Key List](https://github.com/ClostroOffi/wuwa-aes-archive)

---

## 🎥 Video Guide Ripping Animation

Below is an embedded video that walks through the full process of ripping game animations and assets:

**▶️ Ripping Game Animation / Asset**


https://github.com/user-attachments/assets/6217e16d-7f89-4eff-88c8-9a2652348050

---

## 📦 Process

1. **Import model**
   Use the appropriate addon (PSK or UEFormat) to import your WuWa model.

2. **Import animations**
   Import animations from both `ribbonanim` and `baseanim` folders.

---

## 🎬 Blender Animation Workflow

### Step 1: Set up the DopeSheet

* Switch timeline to **DopeSheet** → **Action Editor**.
* Select your **Armature**, enter **Pose Mode**, and select **all bones**.

### Step 2: Process `Rib_` animation

* Select the action with `Rib_` prefix.
* Expand `Summary`.
* **Mute all channels** for the `Root` bone.
* **Reset** bone transform: `Alt + R`.
* Click **Push Down** to convert it into an NLA track.

### Step 3: Process `BaseAnim` animations

* Select the action from the `BaseAnim` folder.
* Expand `Summary`, search and select **Hair**, then **mute all channels**.
* Repeat for **Piao**.
* **Reset** bone transforms.
* Click **Push Down**.

### Step 4: Combine animations

* Switch to **DopeSheet → NonLinear Animation**.
* For both tracks, set **Blending** to `Combine`.

---

## 🔄 Bake Combined Action

1. Switch to **Object Mode**, select the armature.
2. Go to **Object** → **Animation** → **Bake Action**.
3. Set:

   * **Visual Keying**: ✅ Enabled

   * **Bake Data**: `Pose`
4. A new combined action will be created.

---

## 🧹 Final Cleanup

* In the **NonLinear Animation** tab, **disable all other tracks**.
* Use the **XXMI Armature Addon**

---

## 🎞️ Full Guide Video

Here is a full video walkthrough of the entire process, from model import to animation baking:

**▶️ WuWa Animation Full Guide**

# [PART1]

https://github.com/user-attachments/assets/00aa41bf-f79f-4c8b-baf8-ac86180e6204

# [PART2]

https://github.com/user-attachments/assets/5d09e14b-8e76-4ab5-abd7-914bfaef258f



##  Credits

Special thanks to **Yuki (Voidnon)** for the videos and step-by-step guide.

---
# 