Open issues are on [GitHub Issues](https://github.com/terrylinooo/githuber-md/issues).

Things that work this way on purpose:

* **Posts saved outside the editor.** Posts saved through the REST API are converted from Markdown only with "Convert REST API Saves" turned on (General tab). Posts saved through XML-RPC, WP-CLI or `wp_insert_post()` in code are stored as sent.
* **Switching a post to the rich editor.** Saving it from the rich editor replaces the Markdown source with HTML. The revisions saved before still hold the Markdown and can be restored.
* **Uninstalling on multisite.** With "Clear all Settings" on, uninstalling cleans the site it runs on only; the other sites keep their options and post meta. Post content is never deleted.
* **Emoji.** A `:shortcode:` without a Unicode emoji (such as `:octocat:`) stays as text.
