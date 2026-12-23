# Set up JudgeKit with a coding agent

```sh
claude "Set up https://github.com/hletrd/JudgeKit by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Check that `git`, `node` (24 or newer), `openssl` and `psql` exist and that PostgreSQL is running (`pg_isready`). If something is missing, tell the user and ask before you install it. If not, carry on without asking.
- Ask before you create the database role, and before you use a database that already has tables.
- Do not build the Docker judge images. They are only needed for judging submissions.
- Follow [Steps](#steps) and stop there. With the server running, the last command should print:

  ```text
  200
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Build the judge images for Python and C++." This needs Docker; see [Language presets](languages.md#docker-image-presets).
- "Deploy JudgeKit to my server." See the [deployment guide](deployment.md). The login below is for local use only.
- "Stop the server and delete the database."

## Steps

```bash
psql -U postgres -c "CREATE ROLE judgekit LOGIN PASSWORD 'judgekit'"
psql -U postgres -c "CREATE DATABASE judgekit OWNER judgekit"
git clone https://github.com/hletrd/JudgeKit.git && cd JudgeKit
bash scripts/setup.sh --defaults
```

On Ubuntu and Debian use `sudo -u postgres psql` instead of `psql -U postgres`, with PostgreSQL from Homebrew `psql postgres`. If sudo needs a password, ask the user to run the two commands. If the setup stops after `Pulling schema from database...` without an error, it can't reach PostgreSQL: check `DATABASE_URL` in `.env`.

Start the server in the background and wait for the login page. The first request takes longer because the page is compiled:

```bash
npm run dev
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/login
```

Tell the user to open http://localhost:3000 and to log in with `admin` / `admin123`. JudgeKit asks for a new password at the first login.
