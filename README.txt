# Mintlify version

This package converts the supplied standalone HTML page into a Mintlify MDX page.

## Install

1. Unzip these files into the same directory that contains your Mintlify `docs.json`.
2. Keep `index.mdx` and `defaced.css` in that directory.
3. Ensure `index.mdx` is included in your `docs.json` navigation if you want it in the sidebar. If your site already has an `index.mdx`, use a different filename (for example `defaced.mdx`) and add that page path to navigation.
4. Commit and push the changes, then let Mintlify deploy.

`defaced.css` is automatically loaded by Mintlify when it is in the content directory containing `docs.json`.

The page uses Mintlify's `custom` layout and a fixed black overlay so it visually behaves like a standalone page. It will cover the Mintlify navigation while this page is open.
