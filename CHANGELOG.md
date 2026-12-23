## [unreleased]

### 📚 Documentation

- Warn that rebindPostgres rewrites ? inside string literals

### ⚙️ Miscellaneous Tasks

- Test storage against postgres service alongside sqlite
## [1.6.2] - 2026-11-16

### 🐛 Bug Fixes

- Giver_username should be in GROUP BY for postgresql statement to work properly
## [1.6.1] - 2026-11-16

### ⚙️ Miscellaneous Tasks

- Build on correct go version image
## [1.6.0] - 2026-11-16

### 🚀 Features

- Ability to add reason to karma givings

### ⚙️ Miscellaneous Tasks

- Update go to 1.26.11
## [1.5.0] - 2026-10-15

### 🚀 Features

- Retry transient Mattermost REST failures with capped backoff
- Calendar week/month periods with configurable timezone and rollover time
- If user mentions bot wrong (mid-text or wrong order) - bot will send help message

### 📚 Documentation

- Update README. Add AGENTS.md
- Added RU README
- Add bilingual landing page for GitHub Pages

### ⚙️ Miscellaneous Tasks

- Gitignore update
## [1.4.0] - 2026-09-02

### 🚀 Features

- Add support for postgresql db backend
- Admin should be able to list all the channels karmabot was started in

### ⚙️ Miscellaneous Tasks

- Each docker-compose file can be run standalone without targeting main and overriding files (hate this)
## [1.3.0] - 2026-08-31

### 🚀 Features

- Bot now replies in threads. So channel stays clean
## [1.2.0] - 2026-08-31

### 🚀 Features

- Allow setting unlimited karma votes
- Allow settings karma periods in days

### ⚙️ Miscellaneous Tasks

- Add CHANGELOG generating with git-cliff (manual)
## [1.1.0] - 2026-08-29

### 🚀 Features

- Add multilanguage support (eng, rus)
- Setup daily karma limits via envs

### ⚙️ Miscellaneous Tasks

- Build and publish with github actions
- Use UTC timezone
## [1.0.0] - 2026-08-29
