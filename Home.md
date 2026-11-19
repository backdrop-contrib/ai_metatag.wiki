## AI Metatag

Draft titles, descriptions, and social sharing metadata from a page’s content. Review suggestions on the edit form or let the module fill empty tags when editors save.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and AI and Metatag. Configure a chat model for generation. AI Async is optional for background generation.

## Set up and try it

1. Make the Metatag fieldset available for the content types where editors will use it.
2. Open `admin/config/ai/ai-metatag` and enable those types. Select the model and review the token limit.
3. Grant **Generate metatags with AI** and either **Edit meta tags** or **Administer meta tags** to the relevant roles.
4. Edit a node and select **Generate SEO with AI** in the Metatag fieldset. Review the suggestions and save.
5. Review **Auto-generate meta tags on save** and the optional AI Async setting. The automatic path only fills missing values. The manual button can replace matching text values.

## Project-specific details and patterns
- Admin page: `ai_metatag_settings_form()` in `ai_metatag.module` (path: `admin/config/ai/ai-metatag`).
- Button injection: the module attaches both `hook_form_alter()` and an `#after_build` handler (`ai_metatag_after_build`) to ensure the Generate button is added after Metatag builds its UI.
- Text extraction: `ai_metatag_collect_text_from_values()` and `ai_metatag_collect_text_from_entity()` recursively gather content to provide context to the model (limits are applied to avoid token overuse).
- Model selection: module-level options fall back to `ai.settings` when not set; see `options.ai_model` and `options.ai_max_tokens` in the settings form.
- Permission: the custom permission is `generate metatags with ai` (see `ai_metatag_permission()`).
- Logging/diagnostics: the module uses Backdrop `watchdog()` calls for debug/error information if generation or form injection fails.

## Files of interest
- `ai_metatag.module` — main logic (form alters, AJAX, generation and presave behavior).
- `ai_metatag.info` — module metadata and declared dependencies.

## Troubleshooting

- If the button is absent, check the content type, Metatag fieldset, and permissions.
- If generation fails, confirm the provider and chat model are enabled, then inspect site logs for `ai_metatag`.
- If saved tags are still empty with background processing enabled, check the AI Async job status.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_metatag/issues)
