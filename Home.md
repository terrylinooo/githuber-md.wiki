![Githuber MD](https://github.com/terrylinooo/githuber-md/raw/2.x/assets/images/readme/cover.png)

Githuber MD lets you write WordPress posts and pages in Markdown. It replaces the classic editor's text box with a Markdown editor (CodeMirror 6) and a live preview. On your site it adds code highlighting, math, diagrams, emoji and a table of contents.

Every library ships with the plugin. Neither the editor nor your site loads anything from another server.

The full documentation is in the [README](https://github.com/terrylinooo/githuber-md/tree/2.x#readme).

## How it works

1. Your Markdown is saved in `wp_posts.post_content_filtered`.
2. When you save, the Markdown is converted to HTML and saved in `wp_posts.post_content`. That HTML is what visitors, feeds and other plugins see.
3. On your site, one small script checks each page and loads only the libraries it needs. A post saved before you turned a feature on gets that feature too, without being saved again.

## Requirements

* WordPress 6.7 or later (tested up to 7.1)
* PHP 7.4 or later

## Download

| Source | Download |
| --- | --- |
| WordPress.org | https://wordpress.org/plugins/wp-githuber-md |
| GitHub releases | https://github.com/terrylinooo/githuber-md/releases |

## Installation

1. Install the plugin from the Plugins screen, or upload the `wp-githuber-md` folder to `/wp-content/plugins/`.
2. Activate it on the Plugins screen.
3. Go to Githuber MD > Dashboard to turn features on, and to Githuber MD > Settings to adjust them.

![The editor in split mode](https://github.com/terrylinooo/githuber-md/raw/2.x/assets/images/readme/editor.png)

## Pages

* [[Changelog]]
* [[Code languages for syntax highlighting|HTML Code Language for Syntax Highlighting]]
* [[Translations]]
* [[Known issues|Known Issues]]

## More from the author

**[Chess Manor](https://chessmanor.com/en/)**: Play chess in your browser against the computer at four levels, from beginner to master, or with a friend by link. Paste a PGN or FEN to get a review of the whole game, with each mistake explained in plain words. Lessons cover the rules, openings, tactics, checkmates and endgames, plus puzzles. Free, with no sign-up.

**[PCDIY](https://pcdiy.com/)**: Hundreds of free tools that run in your browser: run Python, JavaScript or PHP, format JSON, test a regex, compress images and video, merge or sign a PDF, look up DNS, and more. File tools run on your own device, so your files are never uploaded. No sign-up, no watermark.

## License

GPLv3 or later
