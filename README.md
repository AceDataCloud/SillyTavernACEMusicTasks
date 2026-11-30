# ACE Music Scene Tasks for SillyTavern

![ACE Music](icons/acemusic.png)

Retrieve an existing ACE Music task in the Extensions drawer. Select an arrangement from a completed task, press Play and optionally loop it during the chat.

## Install

Use **Extensions → Install extension** in SillyTavern with the URL of the Git repository containing these files at its root. The repository name used for catalog submissions is `SillyTavernACEMusicTasks`. Reload if prompted.

## Load an existing task

Open a chat and expand **Extensions → ACE Music Scene Tasks**. Enter the task ID and an [application token](https://platform.acedata.cloud/console/applications) that can access ACE Music. Press **Load media**. Pending tasks can be checked again after they finish.

The form starts blank. The browser sends the token only to the ACE Music task lookup endpoint. It clears the form and removes the current scene media on chat changes. The extension requires HTTPS media links and uses the existing task ID to retrieve results. It has no server plugin requirements.

[Support and issues](https://github.com/AceDataCloud/SillyTavernAceMusic/issues)
