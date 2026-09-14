# How to run the UniMelb Room Finder

This guide is written for someone who has never set up software before.
Follow it top to bottom. Most people only need Steps 1 and 2.

The app is a single web page (`index.html`). There is nothing to install.
It loads the map and the room list from MazeMap over the internet, so you
need to be online while using it.

---

## What you need

- A computer (Mac or Windows) with an internet connection.
- A web browser: Chrome, Edge, Firefox or Safari. Any recent version is fine.
- The project folder. Step 1 shows how to get it.

---

## Step 1 — Get the project folder

**If someone sent you the folder** (for example as a ZIP file), unzip it and skip
to Step 2.

**If you are getting it from GitHub:**

1. Open the project page on GitHub in your browser.
2. Click the green **Code** button.
3. Click **Download ZIP**.
4. Find the downloaded file (usually in your *Downloads* folder) and double-click
   it. This creates a folder called something like `Excavate-main`.
5. Move that folder somewhere you can find again, such as your *Desktop* or
   *Documents*.

Inside the folder you should see a file called `index.html`. That is the app.

---

## Step 2 — Open the app

1. Open the project folder.
2. Double-click `index.html`.
3. It opens in your web browser as a page called **UniMelb Room Finder**.

What you should see after a few seconds:

- A map of the Parkville campus on the right.
- A list of buildings on the left.
- A line under the title that says something like **`366 rooms · 60 buildings`**.

Click a building to expand it and see its rooms. The first time you open a
building, the app also checks MazeMap for that building's other teaching rooms
(theatres and seminar rooms that MazeMap never tagged) and adds them in grey.
On the map, dots on the floor you are looking at are solid; dots on other floors
are half-faded and show the floor name (like L2 or G) so you know where to look.
Click a room to fly to it on the map. Type in the search box to filter buildings
or rooms.

The app remembers the room data for a week so it opens faster next time. If the
list ever looks out of date, click **refresh data** at the top of the list.

**If it works, you are done.** You can bookmark the page or keep the folder
somewhere handy and double-click `index.html` whenever you want to use it.

**If it does not work**, look at the line under the title:

| The line says… | What to do |
|---|---|
| `Starting…` and nothing happens for 30 seconds | Your browser may be blocking the map. Try a different browser (Chrome works best). If it still does not load, go to Step 3. |
| `SDK failed to load` | You are probably offline. Connect to the internet and refresh the page (press **F5** on Windows, **Cmd+R** on Mac). |
| `Fetch failed: …` | Your browser refused to load data from a file opened directly. Go to Step 3. |
| `Map error: …` | Refresh the page once. If it keeps happening, go to Step 3. |
| A room count, but the map area is grey or blank | Your computer may not support the 3D map. The room list still works. Try Chrome, or see Step 3. |

---

## Step 3 — Run it through a "local server" (only if Step 2 failed)

Some browsers are stricter with pages opened straight from a file. Running a
tiny web server on your own computer fixes that. It sounds technical, but it is
one line of typing. Nothing is sent anywhere; it only runs on your machine.

### On a Mac

1. Open **Terminal**. Press **Cmd+Space**, type `Terminal`, press **Enter**. A
   window with a text prompt appears.
2. Type `cd ` (the letters c, d, then one space). Do not press Enter yet.
3. Drag the project folder from Finder and drop it onto the Terminal window. The
   folder's location appears after `cd `.
4. Press **Enter**.
5. Copy this line, paste it into Terminal, and press **Enter**:

   ```
   python3 -m http.server 8000
   ```

   The first time, your Mac may ask to install "command line developer tools".
   Click **Install**, wait for it to finish, then repeat this step.

6. You should see a message like `Serving HTTP on :: port 8000`.
7. Open your browser and go to this address:

   ```
   http://localhost:8000
   ```

8. The app loads exactly as described in Step 2.

To stop the server when you are finished: click on the Terminal window and press
**Ctrl+C**, then close the window. Next time, repeat steps 1 to 7.

### On Windows

1. Install Python if you do not have it. Go to <https://www.python.org/downloads/>
   and click the big yellow **Download Python** button. Run the installer.
   **Important:** on the first screen, tick the box that says
   **"Add python.exe to PATH"** before clicking **Install Now**.
2. Open the project folder in File Explorer.
3. Click in the address bar at the top of the File Explorer window (where the
   folder path is shown), type `cmd`, and press **Enter**. A black window opens,
   already pointed at your project folder.
4. Copy this line, paste it into the black window, and press **Enter**:

   ```
   py -m http.server 8000
   ```

5. You should see a message like `Serving HTTP on :: port 8000`.
6. Open your browser and go to this address:

   ```
   http://localhost:8000
   ```

7. The app loads exactly as described in Step 2.

To stop the server when you are finished: click on the black window and press
**Ctrl+C**, then close it. Next time, repeat steps 2 to 6.

### Something went wrong?

| Problem | Fix |
|---|---|
| `command not found` or `not recognized` | Python is not installed, or (Windows) the "Add to PATH" box was not ticked. Reinstall Python from the link above and tick the box. |
| `Address already in use` | Something else is using port 8000. Change `8000` to `8080` in the command, and use `http://localhost:8080` in the browser. |
| Browser says "This site can't be reached" | The server is not running. Check the Terminal or black window is still open and shows the "Serving HTTP" message. |
| Page loads but shows an old version | Press **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac) to force a full refresh. |

---

## Step 4 (optional) — Use it on your phone

The app does not have to live on your computer. If the project is in a GitHub
account you control, GitHub can host the page for free so you can open it from
any device.

1. On GitHub, open the project and click **Settings** (top row of tabs).
2. In the left menu, click **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
5. Wait one or two minutes, then refresh the Pages settings screen. A box at the
   top shows a link like `https://your-name.github.io/Excavate/`.
6. Open that link on your phone. Add it to your home screen for one-tap access.

Two things to know:

- GitHub Pages is free for public projects. Hosting a private project this way
  needs a paid GitHub plan.
- This tool is for personal use. MazeMap's data is theirs, so keep the link to
  yourself rather than sharing it publicly.

---

## Updating to a newer version

Download the ZIP again (Step 1) and replace your old folder. Nothing is stored
inside the folder that you would lose.

## How it works, in one paragraph

Everything happens inside your browser. When the page opens, it downloads the
MazeMap map library, draws the Parkville campus, then asks MazeMap for every
room that is tagged as a Lecture Theatre, Flexible Learning Space or
Collaborative Learning Space. It sorts those rooms by building using the room
codes and shows them as a list and as dots on the map. When you open a building
it asks MazeMap for that one building's full room list and adds any other rooms
with a real name. No account or password is needed, and nothing about you is
sent to anyone.
