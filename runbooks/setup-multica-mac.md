# Set up self hosted Multica on a Mac

Free, fully local. Needs Docker Desktop and at least one agent CLI that is
already signed in (Claude Code, Cursor, or another supported one).

## Install
1. Install Docker Desktop and confirm it runs: `docker --version`
2. Confirm the agent CLI works: `claude` (then `/exit`), or `cursor-agent status`
3. Install the server and CLI:
   `curl -fsSL https://raw.githubusercontent.com/multica-ai/multica/main/scripts/install.sh | bash -s -- --with-server`
4. Open http://localhost:3000 and enter your email. No email is sent. Read the code with:
   `docker logs multica-backend-1 2>&1 | grep -i "verification code"`
5. On the welcome screen choose Continue on web.
6. Connect this Mac as a runtime: `multica setup self-host`, then `multica daemon status`
7. In the app: Team, Runtimes, Start with Mika. Pick the Claude runtime and the default model.

## Daily use
- The app only loads while Docker Desktop is running.
- Agents only work while the daemon is running. After a restart: `multica daemon start`
- Optional desktop app: in Chrome, click the install icon at the right end of the address bar.

## Stop
- `multica daemon stop`
- Quit Docker Desktop.
