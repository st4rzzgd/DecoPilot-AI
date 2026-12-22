# DecoPilot AI

Describe a look, or add a picture, and watch your Geometry Dash level get decorated with real, editable objects.

![Example design](docs/example.png)

The picture shows the engine building a sample design written by hand for testing. Your results depend on your prompt and the AI model you choose.

**Works with:** Geometry Dash 2.2091 on Windows, Geode 6.1.0.

## Install

1. Install [Geode](https://geode-sdk.org/install) and close Geometry Dash.
2. Extract the zip and double-click **Install DecoPilot AI.cmd**. It finds your Steam copy and puts the mod in place.
3. Start the game and open a level in the editor. The **DecoPilot AI** tag appears near the top.

By hand: copy `gunner.decopilot-ai.geode` into `Geometry Dash\geode\mods`.

This mod was written with AI and uses AI to place objects. Geode's rules allow neither in its public mod index, so it is shared as a file instead. Please do not submit it there.

## Copy a picture

![A picture rebuilt in the editor from about 5,000 objects](docs/picture-copy.png)

1. Click the tag, then **Add Picture**, and choose a PNG or JPG. A screenshot of a level works best.
2. The panel lists its main colors and how many glows it found.
3. **Copy Picture** rebuilds it where you are looking in the editor. This needs no AI, account or internet, and the picture stays on your computer.
4. **Use As Style** sends the picture to your chosen AI instead, which decorates the whole level to match.

In **More Settings**, *Picture Pieces* (500 to 20,000) sets how fine the copy is, and *Picture Size* how big.

**How close is it?** Close, but not identical. In game, a dark level screenshot came out about 99% like the original and a very busy, colorful one about 96%, measured as average color difference with 5,000 pieces. Small text and faces are the weakest.

**What a picture cannot tell:** a still image does not contain triggers or say which objects made it. The mod rebuilds what it *looks* like, and adds gentle glow pulses of its own. Turn off *Triggers and Movement* for a still copy. A copied picture sits behind the gameplay and has no collision.

## Choose an AI

The first time you open the panel, it helps you set up: press **Get Free Key**, copy the key, then press **Paste Key**. If Ollama is already running, one button uses it. **More Choices** has every service; press **Test** there to check the connection.

| Service | Cost | Privacy |
|---|---|---|
| Gemini | Free tier, needs a Google account | Prompt, level summary, design preview and any style picture go to Google, which may use them to improve its products |
| Local (Ollama) | Free | Everything stays on your computer |
| Claude Sonnet | Paid per use | Prompt, level summary, design preview and any style picture go to Anthropic |
| Custom API | Depends | Any service that accepts OpenAI-style chat requests |

**Local:** install Ollama from ollama.com, then run `ollama pull qwen3:4b` in a terminal and enter `qwen3:4b` as the model. Local models need a strong graphics card. On a 4 GB card, expect small models, several minutes per design, and simpler results than an online model.

**Claude:** create a key in the Claude Console and paste it into Key.

Keys are kept in the mod's save file on your computer as plain text and are never written to logs. Do not share that file (`saved.json`). Each service keeps its own key, and online addresses must use https.

## Use it

1. **Scan Level** shows what the mod sees. (Generating always scans again.)
2. Write your prompt, or press **Ideas** for an example: theme, colors, lighting, shapes, background, mood, and how the level should change as it goes.
3. The controls on the right are optional. Your prompt always wins.
4. **Generate Decoration.** Online AI first makes a design, then sees a preview of it and improves it, which uses two requests. (Turn this off with *AI Reviews Its Design*.) You can pause, resume or cancel while it builds. Cancel removes everything built so far.
5. **Keep**, **Undo** or **Revise** the result.

Drag the tag to move it. Click its dash to fold it into a small icon.

Each design goes on its own editor layer, so you can select or edit it as a whole. The view switches to All layers while building, because the editor dims other layers.

## Safety

- Your own objects are never moved, changed or deleted.
- Every piece is checked against the game's object list, the estimated player route and gameplay objects before it is placed. Every placed piece has no collision.
- Blocks in groups are left alone because they may move. Slopes and part blocks keep their own look.
- A `.gmd` backup is saved before each design in `%LOCALAPPDATA%\GeometryDash\geode\mods\gunner.decopilot-ai\backups`. The newest 20 are kept.
- The editor's own undo and redo work on a whole design. Only DecoPilot's Undo also restores the background and ground colors.

## Known limits

- Triggers only ever act on new groups made for the design. Very old computers may slow down with large pictures.
- The player route is an estimate that keeps extra space clear. It is not a full simulation. Playtest your level after decorating.
- Undo Last and Remove All only know designs made since you opened the level. Later, use the design's editor layer to select and delete it.
- Movement is limited to swaying, floating, turning, pulsing, twinkling, background colors and flashes.
- One AI answer covers the whole level. Very long levels repeat motifs more, with variation by section.
- If you save and exit while a design is paused, the part already built is saved.

## Testing checklist

Checked automatically inside the game, using a stand-in AI server:

- [x] No tag at the main menu, tag in the editor, hidden during a playtest
- [x] Drag, fold, unfold, click to open, Pause button
- [x] Scan of blocks, structures and all eight starting game modes
- [x] Every placed object matches the design (383 of 383)
- [x] Native undo and redo, Undo Last, Cancel; original objects identical afterwards
- [x] Broken AI answers are refused and asked for again; unknown pieces are left out
- [x] Request formats for Ollama, OpenAI-style and Claude; keys hidden in error messages
- [x] Leaving the editor during a request
- [x] PNG and JPG pictures copied and compared with the original on screen; a file that is not a picture is refused
- [x] During a playtest: 141 pieces moved, 13 turned and 39 faded, with the right timing
- [x] The AI receives the style picture and the preview of its first design

Not checked yet:

- [ ] A design from a real AI model (no key or local model was available)
- [ ] The Paste Key button with a real key, and the file window
- [ ] Opening a backup file in the game
- [ ] Very large real levels (a 12,600-object level was tested outside the game only)
- [ ] Typing with a real keyboard in the prompt box

## Build from source

Needs the Geode SDK, CMake, Ninja, Clang and the Windows SDK. In Git Bash:

```
. ./env.sh
cmake -S . -B build
cmake --build build
```

`src/core` holds the scanner's analysis and the decoration engine as plain C++ with tests in `tests`. `src/ai` holds the prompt, design format and connections. `src/game` and `src/ui` hold everything that touches Geometry Dash. Configure with `-DDECO_SELFTEST=ON` and run `dev-test.ps1` for the in-game test; it restarts the game.
