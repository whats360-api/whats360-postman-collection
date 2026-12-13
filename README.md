# whats360.live Postman Collection

Importable Postman collection for the [whats360.live WhatsApp API](https://github.com/whats360-api/whats360-api-docs): send messages, manage devices, run campaigns.

## Version

0.1.0. The collection file carries that number in its `info.version`, and [CHANGELOG.md](CHANGELOG.md) is the record of what changed in each version.

## Use
1. Import `whats360.postman_collection.json` and `whats360.postman_environment.json`.
2. In the environment set `api_key` (your token) and `device_id`. Leave them empty in anything you commit or share.
3. Variables: `{{base_url}}`, `{{api_key}}`, `{{device_id}}`, `{{campaign_id}}`, `{{jid}}`.
4. Run one text send to your own number first.

`disconnect` and `delete` change device state. Use a test device.

Status: built from the official reference, JSON validated, not run against production. The campaign recipients body is undocumented in the source.

Website: https://whats360.live?utm_source=github&utm_medium=repo_readme&utm_campaign=growth30&utm_content=postman-footer · WhatsApp: https://wa.me/whats360.live · Direct chat support: https://wa.me/201030741766 · info@whats360.live

## Contact / التواصل

- Whats360 business WhatsApp: **+201030741766**
- WhatsApp link: **https://wa.me/201030741766**
