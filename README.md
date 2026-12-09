# Bruges Waffle Monster 🧇

A 2D side-scrolling mobile game (iPhone and Android) made with **Unity**. You play a
waffle monster stealing waffles and toppings in a city inspired by Bruges.

> **Heads up:** the game is still early. Much of the work so far is the "behind the
> scenes" code: movement, enemies, the Chef. There isn't a full level to play yet.
> If you open the project and see a mostly empty scene, nothing is broken.

---

## New to all of this? Start here

You don't need any coding experience to get the project running on your computer.
This guide walks through it one step at a time. Plan on about **an hour** the first
time, mostly spent waiting for downloads.

### A few words you'll see

| Word | What it means |
|---|---|
| **Unity** | The program used to build the game. Think of it as Photoshop, but for games. |
| **Unity Hub** | A small launcher app that installs Unity and opens projects. You open Unity *through* the Hub. |
| **Editor version** | Unity has many versions. The project only opens correctly in the version it was made with. |
| **Git** | A tool that saves the history of every change to the project, so nothing is ever truly lost. |
| **GitHub** | The website where the project's files live online: <https://github.com/smellycat-io/bruges-waffle-monster> |
| **Repository ("repo")** | The project folder, together with its full change history. |
| **Clone** | Download a copy of the repo onto your computer. |
| **Branch** | A separate copy of the project where you can make changes without affecting the main version. |
| **Commit** | Saving a snapshot of your changes, with a short note describing them. |
| **Pull request ("PR")** | Asking for your branch's changes to be reviewed and added to the main version. |

---

## Step 1: Create the accounts you need

1. **GitHub account**: sign up for free at <https://github.com/signup>.
   Send your GitHub username to the project owner so they can give you access to make
   changes. (You can download the project without this, but you can't send changes back.)
2. **Unity account**: sign up for free at <https://id.unity.com>. The free
   **Unity Personal** plan is all you need.

## Step 2: Install the apps

Install these three apps, in this order:

1. **GitHub Desktop**: <https://desktop.github.com>
   A friendly app for downloading the project and saving changes, so you don't have to
   type commands. After installing, open it and sign in with your GitHub account.
2. **Unity Hub**: <https://unity.com/download>
   After installing, open it and sign in with your Unity account. If it asks about a
   license, choose **Personal** (free).
3. **Visual Studio Code** *(optional; only needed if you want to read or edit code)*:
   <https://code.visualstudio.com>

## Step 3: Download (clone) the project

1. Open **GitHub Desktop**.
2. Go to **File → Clone Repository…**
3. Click the **URL** tab and paste:
   ```
   https://github.com/smellycat-io/bruges-waffle-monster
   ```
4. Under **Local Path**, choose where to put it. A folder like `Documents/Games` works
   well. **Remember this location.**
5. Click **Clone** and wait for it to finish.

## Step 4: Open the project in Unity

1. Open **Unity Hub**.
2. Click **Projects** in the left sidebar.
3. Click the **Add** button (top right) → **Add project from disk**.
4. Find and select the `bruges-waffle-monster` folder you cloned in Step 3, then click
   **Open** (or **Add**).
5. The project now appears in your list. **You'll probably see a warning ⚠️ saying the
   editor version is missing.** That's expected. Click it, and the Hub will offer to
   install the correct version: **Unity 6000.6.0f1**.
   - When it asks which **modules** to add, you can skip them all for now. You only
     need "Android Build Support" or "iOS Build Support" later, to put the game on a phone.
   - This is a big download (several GB) and can take a while.
6. When the install finishes, click the project in the Hub to open it.

> ⏳ **The first time you open the project, it can take 5–15 minutes** while Unity
> prepares all the files. It may look frozen. Let it finish. Later opens are much
> faster.

## Step 5: Look around

When Unity opens, you'll see several panels:

- **Project** (usually at the bottom): every file in the game. Game code is in
  `Assets/Scripts`, and art is in `Assets/Art`.
- **Hierarchy** (usually on the left): everything in the scene that's currently open.
- **Scene / Game** (in the middle): the view of the game world.
- **Inspector** (usually on the right): settings for whatever you've selected.

To open the scene: in the **Project** panel, go to `Assets/Scenes` and double-click
**SampleScene**. Press the **▶ Play** button at the top center to run it, and press it
again to stop.

**Keyboard controls (for testing on a computer):**

| Key | Action |
|---|---|
| `A` / `D` or `←` / `→` | Run left / right |
| `Space` or `W` | Jump |
| `↑` / `↓` | Climb up / down a wall |
| `1` / `2` / `3` | Debug: switch the game between its Runner / Kitchen-Approach / Arena stages |

(These only work in a scene that has the player in it. Since there isn't a full
level yet, SampleScene may not respond to them.)

## Step 6 (optional): Run the automated tests

The project includes automated tests that check the game's math and logic still work.
Running them is a good way to confirm everything is set up correctly.

1. In Unity's top menu, go to **Window → General → Test Runner**.
2. Click the **EditMode** tab, then **Run All**.
3. Click the **PlayMode** tab, then **Run All**.

Green checkmarks ✅ mean everything passed. A red ❌ means something failed. Take a
screenshot and send it to the project owner.

---

## Making changes (the safe way)

The most important rule: **never make changes directly on the `main` branch.** `main`
is the copy of the game we know works. Always work on your own branch.

Using **GitHub Desktop**:

1. **Get the latest version first.** At the top, make sure **Current Branch** says
   `main`, then click **Fetch origin** / **Pull origin**.
2. **Create a branch.** Click **Current Branch → New Branch**. Name it with what you're
   doing, for example `feature/new-citizen-art` or `fix/jump-too-high`.
3. **Make your changes** in Unity. Save the scene with **Ctrl+S** (Windows) or
   **Cmd+S** (Mac).
4. **Commit.** Back in GitHub Desktop, you'll see a list of changed files. At the
   bottom left, write a short summary (like `Add new citizen sprite`) and click
   **Commit to [your branch]**.
5. **Push.** Click **Publish branch** (or **Push origin**) at the top.
6. **Open a pull request.** GitHub Desktop will show a **Create Pull Request** button,
   which opens the GitHub website. Describe what you changed and click **Create**. The
   project owner will review it before it's added to `main`.

> 💡 It's normal for GitHub Desktop to show changes to files you didn't touch (such as
> files ending in `.meta`). Unity creates and updates these automatically. **Always
> commit `.meta` files along with the files they belong to.** They keep the project's
> links between files from breaking.

---

## Troubleshooting

| Problem | What to try |
|---|---|
| Unity Hub says the editor version is missing | Click the warning and install **6000.6.0f1** (see Step 4). Don't open the project in a different version. If Unity offers to "upgrade" the project, click **Cancel**. |
| Unity seems frozen on first open | It's probably still importing. Give it up to 15 minutes. |
| Red error messages in the **Console** panel | Take a screenshot (**Window → General → Console**) and send it to the project owner. |
| GitHub Desktop says "push rejected" or "permission denied" | You probably haven't been given access yet. Send your GitHub username to the project owner. |
| Something got messed up and you want to start over | In GitHub Desktop, right-click the changed files → **Discard changes**. Anything already committed is safe in the history. |

---

## Learn more about the project

- [`Docs/GameDesign.md`](Docs/GameDesign.md): how the game is designed to play
  (characters, enemies, rules).
- [`CLAUDE.md`](CLAUDE.md): the project's technical standards and conventions. Most of
  the code is written with the help of an AI coding assistant (Claude Code), and this
  file tells it how to build things consistently. It's worth skimming if you want to
  understand how the project is organized.
