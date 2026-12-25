# WPWriter — Write & publish to WordPress

Write SEO blog posts and publish them to your WordPress site straight from Claude. Draft articles, optimize titles and meta descriptions, add alt text, schedule posts and run automatic blogging on your own self-hosted WordPress.

## Use it

1. Install the plugin, then connect WPWriter using Claude's connection and authentication flow.
2. Ask Claude in plain words, for example: "Write a 1,000-word blog post about spring lawn care for my WordPress site and save it as a draft."
3. Claude uses the included skill: it looks first, shows what it plans to change, and asks for your approval before making changes.

## What this plugin's server can do

The WPWriter server acts on the WordPress sites you connect. Besides reading your posts, pages, media, comments, menus, plugins, settings and search data, its tools can make these changes:

- **Send.** No tool sends email or messages to other people. `submit_feature_request` sends your suggestion text to the WPWriter team. `autoblog_configure` can set an email address and a notification mode; WPWriter then emails auto-blogging results to that address.
- **Publish.** `publish_post` and `schedule_post` make a post or page public now or at a set time. `create_homepage` can publish a page and set it as the front page. `autoblog_configure` can turn on automatic blogging that writes posts on a schedule and, if you choose `auto_publish`, `schedule`, `guarded` or `autopilot`, publishes them without a further review. `autoblog_trigger_run` starts a run now. These tools also change the live site: `update_site_settings`, `set_homepage`, `set_blog_page`, `set_site_icon`, `set_site_logo`, `apply_site_identity`, `add_widget`, `manage_menu`, `assign_menu_location`, `update_product` and `update_product_category` (WooCommerce). Plugins, themes, permalinks and Additional CSS are changed by you in WordPress admin: `install_plugin`, `install_theme`, `activate_plugin`, `deactivate_plugin`, `set_permalink_structure` and `update_custom_css` only return the steps.
- **Delete or overwrite.** `delete_post` moves a post or page to the WordPress trash. `delete_comment` moves a comment to the trash, or deletes it permanently when asked. `moderate_comment` can mark a comment as spam or trash it. `delete_category`, `delete_tag`, `remove_menu_item`, `remove_widget`, `delete_template`, `remove_autoblog_topics`, `remove_ai_provider` and `revoke_mcp_key` delete permanently. `optimize_media` replaces images with compressed copies and can remove the originals. `replace_post_content`, `patch_post_content`, `improve_content`, `generate_content`, `replace_images` and `swap_post_image` write over a post's text or images; WordPress keeps a revision where revisions are enabled.
- **Edit.** Other tools change post titles, excerpts, SEO fields, categories, tags, authors, page parents, post type, featured images, media titles, alt text and descriptions, and WPWriter's own writing settings for a site.
- **Pay.** `get_upgrade_link`, `get_resource_pack_link` and `recommend_purchase` return checkout links for a WPWriter plan or a post pack. No tool charges you. You pay only if you open the link and complete checkout in your browser. Writing and image tools use your own AI provider key when one is set, so your AI provider bills you for that use.
- **Change access.** `connect_site` returns a one-time approval link to your own wp-admin. When you approve there, WordPress gives WPWriter access to the site. `remove_ai_provider` deletes a stored AI provider key, and `revoke_mcp_key` disables a WPWriter access key. No tool accepts, copies or returns a key in the chat: you add your own OpenAI, Anthropic or Gemini key on wpwriter.com (your site's page → **AI Models** → **Set up**), where WPWriter stores it encrypted and uses it only to write and illustrate your own posts.

These tools change nothing unless they are called with an explicit confirmation: `publish_post`, `schedule_post`, `delete_post`, `delete_comment`, `delete_category`, `delete_tag`, `delete_template`, `set_homepage`, `set_blog_page`, `update_site_settings`, `remove_menu_item`, `remove_widget`, `optimize_media`, `remove_ai_provider`, `revoke_mcp_key` and `remove_autoblog_topics`. `create_homepage` can save a new draft page without a confirmation; it needs one to publish, to set the homepage or to change an existing page. The included skill also tells Claude to get your go-ahead before publishing, scheduling, deleting or overwriting anything, and before any settings change.

## Data

This bundle contains instructions and a reference to the existing remote connector at https://mcp.wpwriter.com/mcp. Tool requests are handled by WPWriter (https://www.wpwriter.com/privacy/). This bundle contains no separate storage service. The included skill contains instructions only and runs no code on your computer.
