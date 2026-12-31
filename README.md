# Sandrock Companion Fix

English | [中文](#中文说明)

An add-on plugin for **My Time at Sandrock** that extends the **Sandrock Companion 2.4.0** in-game F6 window with fixes, quality-of-life tools and additional cheats.

Requires **BepInEx 5.4.x (x64)** and **Sandrock Companion 2.4.0** (`SandrockTrainer.dll`). Single-player only.

![F6 window: Quests](screenshots/quests.png)

| | |
|---|---|
| ![Items](screenshots/items.png) | ![Achievements](screenshots/achievements.png) |
| ![People](screenshots/people.png) | ![Misc](screenshots/misc.png) |

## Install

1. Install BepInEx 5.4.x (x64) and Sandrock Companion 2.4.0 for My Time at Sandrock.
2. Download `SandrockFix.dll` (or the release zip) from the latest release.
3. Copy `SandrockFix.dll` to `<game folder>\BepInEx\plugins\SandrockFix\`.
4. Start the game in single-player, load a save, and press **F6**.

The plugin's settings are stored in `BepInEx/config/stephen.sandrock.fix.cfg`.

## Hotkeys

| Key | Action |
|---|---|
| **F6** | Open / close the Sandrock Companion window (base mod). |
| **F8** | Jump to the tracked quest objective (base mod). |
| **F7** | Toggle time freeze. Configurable under `[Keys] FreezeTime` in `stephen.sandrock.fix.cfg`; enter any Unity `KeyCode` name (for example `F7`, `F8`, `Insert`). |
| **Enter / Space** | Confirm the active dialog button. Ignored while typing in an input field. |
| **Mouse right-click** | Cancel the current dialog by pressing its cancel button when a cancel button was already present before the click. Does not interfere with right-click purchases in shops. Right-click in the backpack search box clears the search text. |
| **Mouse wheel** | Page through paged storage UIs: backpack, shop, storage boxes, cooking bag and similar panels. The panel under the pointer is paged. |

## Fixes and additions

### Input and dialogues

- **Space = Enter**: Space now confirms dialog buttons just like Enter.
- **Right-click = Cancel**: Right-click activates an existing cancel button (取消 / Cancel / No / Abandon etc.). It never cancels a dialog that was just opened by the same right-click (for example, shop buy dialogs), so shop right-click buying/selling continues to work normally.
- **Fast dialogue auto-advance**: fixed lines that occasionally stopped auto-advancing and required an extra click. The auto-advance now keeps retrying until the next line or until a choice appears.
- **Time freeze improvements**: the trainer's freeze option now pauses game time without stopping machine clocks. High tailoring tables, drying racks and other machines keep progressing while time is frozen.

### Backpack and storage

- **Backpack search box**: shown while the backpack is open. Searches item names by Chinese text, full pinyin or pinyin initials (fuzzy), with polyphonic readings included. Filters the backpack live.
- **Mouse wheel paging**: scrolling the wheel over a paged storage panel (backpack, shop, storage box, cooking bag, etc.) changes that panel's page. Scroll down for next page, up for previous page.
- **F6 fuzzy search**: the filter box on F6 tabs (Quests, Items, Achievements, People, Places, Chests) supports Chinese, full pinyin and pinyin initials.

### F6 tabs

- **Quests**: every running quest row gets a **Fill Items** button. It adds all missing items for the quest's current step to the bag at once and refreshes the current target progress.
- **Items**: in addition to the base Give action, each row gets **Set Count** (set the amount of that item in the bag to the chosen quantity) and **Remove** (remove that item completely from the bag).
- **Me**:
  - **Base Attributes**: Attack Min/Max, Defense, Luck, Max HP, Max Stamina, Max Focus, Crit Rate and Crit Damage each support `+10 / +100 / +1000` and `-10 / -100 / -1000` permanent changes.
  - **Bag Slots**: shows the current slot count and supports `+1 / +5 / +10` and `-1 / -5 / -10`. Reduction only removes empty slots so items are never lost; bag UI refreshes immediately.
- **People**:
  - **Pin / Unpin** an NPC; pinned NPCs are stored in `[State] PinnedPeople` and appear in a Pinned group at the top.
  - Favor actions now also include **-100** and **-Max** to lower favor.
  - **Confession Gift** gives one original confession gift item matching that NPC's gift data. Give it to the NPC through the normal gift interaction to trigger the game's original confession dialogue/animation; the mod does not directly change the relationship. If confession conditions are not met, the result message explains the reason (for example 18X content disabled, same-sex restriction, already has a lover, married, proposal, breakup/divorce recovery, relationship level too low).
  - **Clear Cooldowns** clears every daily interaction cooldown for that NPC: today's gift count (`SendGiftModule`), recent-gift / negative-energy state, the play (PK) daily counters and refusal flag, and the engagement daily count. Gift, play and date interactions can then be repeated immediately.
- **Places**:
  - **Pin / Unpin** places; pinned places are stored in `[State] PinnedPlaces` and appear in a Pinned group at the top.
- **Misc**:
  - **Jump Height** choice ×1.5 to ×10.
  - **Fast Dialogue** toggle: dialogue text appears instantly and advances automatically.
  - **Auto Pet** toggle: automatically pets all animals after waking up.
  - **Ignore Item Requirements** toggle: crafting, assembly, home presets and machine upgrades ignore material requirements. Machine upgrade blueprints still need to be unlocked.
  - **Infinite Ammo & No Reload** toggle: default on, persisted. Guns never spend ammo and never need reloading.
  - **Machine Name HUD** toggle: default off, persisted. Shows machine names above placed machines within 15 m at the player's eye/camera height, with a rounded dark background, centered bold text and shadow. Hidden automatically while indoors/inside a house, while any other game UI is open, and while the F6 window is open.
  - **Disable Fall Damage** toggle: default on, persisted. The player takes no fall damage; other actors are unaffected.
  - **Animation Speed** slider, shown at the bottom of the Misc tab: 1.0x to 20.0x, default 1.0x, persisted. Accelerates active world/character/machine Animator animations only during normal gameplay. It does not change the game clock, skips UI animations, and automatically restores 1x during dialogs, story, cutscenes, menus and other non-gameplay states so story events and dialogue timing are not skipped. When set back to 1x or disabled, original Animator speeds are restored.
  - **Game → Time Adjustment**: **-1 Hour** and **+1 Hour** buttons move the game clock back or forward by exactly one hour. Forward moving uses the game's own time jump; moving back rewinds the clock directly and re-syncs the daily timers so the new time takes effect at once.
  - **Game → Sleep** button: puts the player to sleep immediately in the player's own bed, using the same bed selection as auto-sleep, with no late-sleep/force-sleep penalties (no HP/SP loss, no black eyes, no late-sleep count). Before sleeping, today's unfinished calendar reminders are shown in a confirmation dialog just like sleeping in bed normally; confirm to sleep or cancel to stay awake.

### Display language

The Fix plugin follows the game's display language and also updates when language is changed in-game. Its own text is available in **English, Simplified Chinese, Traditional Chinese, French and German**; other game languages fall back to English. Config descriptions are localized using the current language when the plugin loads.

## Configuration

`BepInEx/config/stephen.sandrock.fix.cfg`:

| Section / Key | Default | Meaning |
|---|---|---|
| `Keys` / `FreezeTime` | `F7` | Time freeze hotkey (`KeyCode` name). |
| `State` / `MoveSpeedEnabled` | current value | Remember move speed toggle. |
| `State` / `MoveSpeedMult` | current value | Remember move speed multiplier. |
| `State` / `JumpEnabled` | `false` | Remember jump height toggle. |
| `State` / `JumpMult` | `2` | Jump height multiplier (1.5–10). |
| `State` / `FastDialogEnabled` | `false` | Fast dialogue toggle. |
| `State` / `AutoPet` | `false` | Auto-pet animals after waking up. |
| `State` / `IgnoreItemRequirements` | `false` | Ignore material requirements. |
| `State` / `InfiniteAmmo` | `true` | Infinite ammo and no reload. |
| `State` / `MachineNameHud` | `false` | Machine name HUD toggle. |
| `State` / `NoFallDamage` | `true` | Disable player fall damage. |
| `State` / `AnimationSpeed` | `1` | Animation speed multiplier (1–20). |
| `State` / `PinnedPeople` | empty | Pinned NPC IDs (comma separated). |
| `State` / `PinnedPlaces` | empty | Pinned place keys (semicolon separated). |

## Notes

- Test on a copy of your save first.
- The Confession Gift button only gives the item; it does not force or set the relationship stage, so the original confession animations and events are preserved.
- Animation speed only affects Animator playback during normal gameplay; story/dialog/cutscene states always run at 1x.
- Single-player only.

## 中文说明

[English](#sandrock-companion-fix)

这是《沙石镇时光》的附加修复插件，基于 **Sandrock Companion 2.4.0**（F6 窗口）扩展，为其增加修复、便利工具和额外作弊功能。

需要 **BepInEx 5.4.x（x64）** 以及 **Sandrock Companion 2.4.0**（`SandrockTrainer.dll`）。仅支持单人游戏。

### 安装

1. 安装 BepInEx 5.4.x 和 Sandrock Companion 2.4.0。
2. 从最新 Release 下载 `SandrockFix.dll`（或发布压缩包）。
3. 将 `SandrockFix.dll` 放到 `<游戏目录>\BepInEx\plugins\SandrockFix\`。
4. 启动游戏读档，按 **F6** 打开窗口。

配置文件位于 `BepInEx/config/stephen.sandrock.fix.cfg`。

### 快捷键

| 按键 | 作用 |
|---|---|
| **F6** | 打开/关闭 Sandrock Companion 窗口（原模组）。 |
| **F8** | 前往当前追踪的任务目标（原模组）。 |
| **F7** | 切换冻结时间。可在 `stephen.sandrock.fix.cfg` 的 `[Keys] FreezeTime` 中自定义，填写 Unity `KeyCode` 名称（如 `F7`、`F8`、`Insert`）。 |
| **回车 / 空格** | 确认当前对话框按钮；在输入框内输入文字时不触发。 |
| **鼠标右键** | 当前已存在取消按钮的对话框（取消 / CANCEL / 否等）会点击取消。不会误取消右键刚打开的弹窗，因此商店右键买卖仍保持原版逻辑。在背包搜索框内右键会清空搜索内容。 |
| **鼠标滚轮** | 对分页存储界面翻页：背包、商店、仓库箱、烹饪背包等；鼠标位于哪个分页面板上，就翻对应面板。 |

### 修复与新增功能

#### 输入与对话

- **空格等同回车**：确认对话框按钮。
- **右键等同取消**：只对右键前已经打开的对话框/取消按钮生效；商店右键购买不会被取消。
- **快速对话修复**：修复偶尔不自动继续、需要手动点一下的问题；没有选项时会持续自动推进。
- **冻结时间改进**：暂停游戏时间时机器时钟继续推进，高级裁缝台、晾晒架等机器不会停转。

#### 背包与存储

- **背包搜索框**：打开背包时显示，支持中文、全拼、拼音首字母模糊搜索（含多音字），实时过滤背包物品。
- **滚轮翻页**：背包、商店、仓库箱、烹饪背包等分页面板支持鼠标滚轮翻页；滚轮位于哪个面板上就翻哪边。
- **F6 拼音搜索**：F6 各页（任务、物品、成就、人物、地点、宝箱）的筛选框都支持中文、全拼和拼音首字母模糊搜索。

#### F6 各页新增

- **任务**：每个进行中的任务旁新增“补齐物品”按钮，一次性把当前任务步骤缺少的物品补到背包，并刷新任务目标进度。
- **物品**：在原有“给予”之外，每项新增“设为数量”（把背包中该物品数量改为当前数量字段的值）和“移除”（从背包彻底移除该物品）。
- **主角**：
  - **基础属性**：攻击力下限/上限、防御力、幸运值、生命上限、体力上限、专注上限、暴击率、暴击伤害均支持 `+10/+100/+1000` 和 `-10/-100/-1000` 永久增减。
  - **背包槽位**：显示当前槽位数量，支持 `+1/+5/+10` 和 `-1/-5/-10`；减少时只移除空槽位，不会丢失物品，并立即刷新已打开的背包界面。
- **人物**：
  - 支持置顶/取消置顶，置顶列表保存在 `[State] PinnedPeople`，置顶人物显示在顶部“置顶”分组。
  - 好感度新增 `-100` 和 `-最大`，可降低好感度。
  - 新增“告白礼物”：自动给出该角色对应的原版告白礼物道具；把它按正常送礼流程送给对方即可触发游戏原版告白对话/动画，不直接修改关系阶段。如果当前告白条件不满足，会提示原因（如 18X 未开启、同性限制、已有恋人、已婚、求婚中、分手/离婚恢复期、关系等级不足等）。
  - 新增“清除冷却”：清除该角色当天的全部互动冷却——送礼次数（`SendGiftModule`）、近期送礼与负能量状态、玩耍（PK）每日计数与拒绝标记、约会每日次数；清除后可立即再次送礼、玩耍、约会。
- **地点**：支持置顶/取消置顶，保存在 `[State] PinnedPlaces`，置顶地点显示在顶部“置顶”分组。
- **杂项**：
  - **跳跃高度**：×1.5 到 ×10 可选。
  - **快速对话**：开关，对话文字秒出并自动继续。
  - **自动抚摸**：开关，每天起床自动抚摸所有动物。
  - **无视物品需求**：开关，制造、组装台、家园编辑样板房以及机器升级均无视材料需求（机器升级仍需已解锁对应图纸）。
  - **无限子弹 & 无需换弹**：默认开启并持久化；枪械不消耗子弹，也不用换弹。
  - **机器名称 HUD**：默认关闭并持久化。在距离玩家 15 米内的机器上方显示名称，高度按人物相机视线高度显示，圆角半透明深色底、居中粗体字带阴影；玩家在室内/房子里、打开其他游戏界面或打开 F6 窗口时自动隐藏。
  - **取消落地伤害**：默认开启并持久化；仅玩家免疫落地伤害，不影响其他角色。
  - **动画速度**：显示在“杂项”页底部的横向滑块，1.0 倍到 20.0 倍，默认 1.0 倍并持久化。只在正常游戏状态下加速场景/角色/机器 Animator 动画，不修改游戏时钟，不加速 UI 动画；对话、剧情、过场、菜单等非正常游戏状态会自动恢复 1 倍，避免错过剧情或触发错乱；调回 1 倍或关闭后恢复原有动画速度。
  - **游戏 → 时间调整**：**-1 小时** 与 **+1 小时** 按钮，每次把游戏时钟回退或前进整 1 小时。前进走游戏自带的时间跳转；回退直接改写时钟并重置每日计时器，使新时间立即生效。
  - **游戏 → 睡觉**：点击后直接睡在玩家自己的床上（与自动入睡选同一张床），没有晚睡/强睡负面效果（不扣生命/体力，不加黑眼圈，不增加晚睡计数）。睡前会像主动上床睡觉一样弹出当天日历未尽事项提醒；确认后入睡，取消则保持清醒。

### 显示语言

插件会跟随游戏显示语言，并在游戏内切换语言后实时生效。插件自身文字支持**英语、简体中文、繁体中文、法语、德语**；其他游戏语言使用英语。配置说明在插件加载时按当前语言显示。

### 配置项

`BepInEx/config/stephen.sandrock.fix.cfg`：

| 分组 / 键 | 默认值 | 作用 |
|---|---|---|
| `Keys` / `FreezeTime` | `F7` | 冻结时间快捷键（KeyCode 名称）。 |
| `State` / `MoveSpeedEnabled` | 当前值 | 记住移动速度开关。 |
| `State` / `MoveSpeedMult` | 当前值 | 记住移动速度倍率。 |
| `State` / `JumpEnabled` | `false` | 记住跳跃高度开关。 |
| `State` / `JumpMult` | `2` | 跳跃高度倍率（1.5–10）。 |
| `State` / `FastDialogEnabled` | `false` | 快速对话开关。 |
| `State` / `AutoPet` | `false` | 每天起床自动抚摸动物。 |
| `State` / `IgnoreItemRequirements` | `false` | 无视材料需求。 |
| `State` / `InfiniteAmmo` | `true` | 无限子弹且无需换弹。 |
| `State` / `MachineNameHud` | `false` | 机器名称 HUD 开关。 |
| `State` / `NoFallDamage` | `true` | 取消玩家落地伤害。 |
| `State` / `AnimationSpeed` | `1` | 动画速度倍率（1–20）。 |
| `State` / `PinnedPeople` | 空 | 置顶人物 NPC ID（逗号分隔）。 |
| `State` / `PinnedPlaces` | 空 | 置顶地点键（分号分隔）。 |

### 注意

- 建议先在存档副本上测试。
- “告白礼物”只提供原版告白道具，不直接修改关系阶段，以保留原版告白动画和事件。
- 动画速度只在正常游戏状态生效，剧情/对话/过场始终按 1 倍播放。
- 仅支持单人游戏。
