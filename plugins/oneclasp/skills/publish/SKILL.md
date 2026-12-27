---
name: publish
description: Put a file, web page, built site or client page online with OneClasp and get a link back. Use when the user asks to publish, share, host, deploy or send something as a link, to update or undo a published link, or to see how often one was opened.
---

# Publish with OneClasp

OneClasp keeps drafts and live pages apart. Making a draft is always safe: nobody can open it.

## Put something online

1. Call `create_draft` with `html`, `markdown` or `files`. For a ZIP or a large file, call `import_assets` with `request_upload`, send the bytes to `upload_url` with PUT, then call `validate` with the `upload_id`. Never send a token to `upload_url`.
2. Call `validate` with `wait_seconds: 20` until `state` is `ready`. If it is `needs_review`, fix the listed problems and send the content again.
3. Give the user the `preview_url`. It works for a short time.
4. Call `publish` only after the user says to go live. Links are unlisted unless they ask for something else. Pass `confirm_public: true` only when they agreed that anyone may find the page.
5. Give them the `url`.

## A folder on this computer

The hosted server cannot read local files. When you have a terminal, use the command line tool. It leaves out `.env` files and private keys.

```sh
npx --yes --package=https://github.com/oneclasp/oneclasp-js/releases/download/v0.1.0/oneclasp-sdk-0.1.0.tgz oneclasp deploy ./dist
```

It needs `ONECLASP_API_KEY`, which the user creates in Settings, API keys. Do not ask them to paste the key into the chat. Build the project first: OneClasp serves files and runs no build. Add `--publish` only when the user asked to go live.

## Later

- Change it: `update` with the `project_id`, check the preview, then `publish` the returned `import_id`. The link stays the same.
- Undo: `rollback` to an earlier `version_id`.
- Who can open it: `set_visibility`. Results: `get_analytics`.
- Bio links and client pages: `create_page`, `get_page`, `update_page`, `publish_page`. Send the whole document back with the `revision` you read.
- Delete: `delete_project`, only after the user confirmed that exact project.

If a tool answers `insufficient_scope`, tell the user which permission is missing and ask them to connect again. If it answers with a plan limit, say what the limit is. Never suggest that you can upgrade a plan.
