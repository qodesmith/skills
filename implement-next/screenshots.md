# Screenshots

How `implement-next` captures the shots a PR's **Try it** section calls for (steps 6 and 8), and puts them in the PR (step 9). The `pr` skill decides which shots a PR gets; this file covers how. It applies to any project with visuals.

Use whatever tools your harness gives you to run the app, control a browser and take screenshots. The steps say what has to happen, not which tool does it.

## Capture

1. **Find out how the app runs.** Look in the repo's agent instructions, its README and docs, then its scripts or build files. Prefer a mode with fake or seeded data when there is one: it's repeatable, and a shot in a PR is seen by everyone who can see the repo, so it must show no secrets or personal data.
2. **Start the app** from the worktree as a background task, and note the URL, port or window it reports. Tickets can run side by side, so confirm you're looking at this worktree's app and not another checkout's.
3. **Connect to it** with a tool that can both act on the app and capture it: a browser for a web app, a browser automation tool over the debugging port for an Electron app, a simulator or emulator for a mobile app, desktop control for a native app.
4. **Get past first-run screens.** A new worktree may start with empty data, so the app can open on a sign-in or onboarding screen. Go through it with the project's fake or test account. If it needs a real account, ask the human to sign in.
5. **Follow the Try it steps.** Before each shot, wait for an element the shot must show.
6. **Capture the part that changed**: the panel, dialog or row. Capture the whole window only when the change spans it, or when your tool can't capture less. Save the shots as `before.png` and `after.png` in a folder inside the worktree that ignores itself, so they never get committed:

   ```sh
   mkdir -p .pr-shots/<name> && echo '*' > .pr-shots/.gitignore
   ```

   Keep them inside the worktree: some browser tools only upload files from there. Look at each shot before you use it.
7. **Stop the app** by stopping its background task. Closing the browser session may leave the app running.

## Upload

These steps are for a PR on GitHub. On another host, upload the shots the way it supports, such as its uploads API, and put the links it returns in the body. If it has no way you can use, follow the last paragraph of this file.

GitHub has no API for images in a PR body. The comment box on the PR's page uploads them, so this part happens in **the user's own browser**, where they're signed in to GitHub. A fresh or headless browser isn't signed in.

The comment box has no file input until clicked, and a click opens the native file picker, which browser tools usually can't control. So the file goes in through an input you add, and reaches the box as a paste.

1. Open the PR in a new tab.
2. Add a file input by running this JavaScript in the page:

   ```js
   const input = document.createElement('input')
   input.type = 'file'
   input.setAttribute('aria-label', 'screenshot upload')
   document.body.append(input)
   ```

3. Set one shot as that input's file, with your browser tool's file upload action.
4. Paste it into the comment box, and wait for the tag GitHub writes. If your tool doesn't allow `await` at the top level, wrap this in an async function and return the last line:

   ```js
   const file = document.querySelector('input[aria-label="screenshot upload"]').files[0]
   const box = document.querySelector('form[aria-label="Add comment form"] textarea')
   const before = (box.value.match(/user-attachments\/assets/g) ?? []).length
   const data = new DataTransfer()
   data.items.add(file)
   box.focus()
   box.dispatchEvent(new ClipboardEvent('paste', {clipboardData: data, bubbles: true, cancelable: true}))
   for (let i = 0; i < 60 && (box.value.match(/user-attachments\/assets/g) ?? []).length === before; i++) {
     await new Promise(resolve => setTimeout(resolve, 500))
   }
   box.value
   ```

   Each paste appends a tag such as `<img width="2560" height="1640" alt="after" src="https://github.com/user-attachments/assets/…" />`. Repeat steps 3 and 4 for each shot.
5. **Clear the box** so nothing posts: click it, select all, delete. Remove the input, then close the tab.
6. **Fill the body.** Take each tag, delete its `width` and `height`, set `alt` to `Before` or `After`, and place it in the body's Screenshots section as the `pr` skill lays out. Write the body with `gh pr edit <pr> --body-file <file>`.

To check the result, load the PR's page. On a private repo the bare asset link answers 404 to anyone logged out; the page serves the image through a signed link.

When you can't control the user's browser or a step here fails, the PR keeps its Try it steps, leaves out Screenshots, and says in one line under Try it why the shots are missing.
