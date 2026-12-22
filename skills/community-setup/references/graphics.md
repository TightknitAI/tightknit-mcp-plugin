# Graphics checklist

Show this as a table with a "Have it?" column filled in from `get_site` and
`get_slack_community_settings`. Images are scaled down to fit but never up, so export at
these sizes or larger. Source of truth: https://docs.tightknit.ai/branding#image-assets

## Needed to launch

| Image | Where it appears | Size | Set with | Template |
| --- | --- | --- | --- | --- |
| Site horizontal logo | Top navigation of the site | 240 x 70 px | `edit_site` | [Canva](https://www.canva.com/design/DAGq0MuoqZI/ymPRI7OEUW829YOTT6GFtw/view?mode=preview) |
| Site icon | Navigation, when there's no horizontal logo | 256 x 256 px | `edit_site` | [Canva](https://www.canva.com/design/DAGreMnCVYM/GmC6Lw4QAF-Mmc7-REdZXA/view?mode=preview) |
| Favicon | Browser tab | 256 x 256 px | `edit_site` | [Canva](https://www.canva.com/design/DAGreMnCVYM/GmC6Lw4QAF-Mmc7-REdZXA/view?mode=preview) |
| Social sharing image | Link previews on social media and Slack | 1200 x 627 px | `edit_site` | [Canva](https://www.canva.com/design/DAGY7Q0XnU4/dcgaDcghf39gMv4rsn63Pg/view?mode=preview) |
| Home page banner | Top of the site's home page | 2560 x 640 px (4:1) | `edit_site` | [Canva](https://canva.link/kz7a48hejpv519r) |
| Slack app icon | The Tightknit app's icon in Slack | 256 x 256 px | `edit_slack_community_settings` | [Canva](https://www.canva.com/design/DAGreMnCVYM/GmC6Lw4QAF-Mmc7-REdZXA/view?mode=preview) |
| Member Home banner | Top of the Tightknit app's Home tab in Slack | 2000 x 500 px (4:1, at most 2000 px wide; 2560 is refused) | `edit_slack_community_settings` | [Canva](https://www.canva.com/design/DAGryMy9U28/Ngt10mndlcRkNLWJAluKmg/view?mode=preview) |
| Onboarding badge | The award for finishing the onboarding journey | 500 x 500 px | `create_award` | [Canva](https://www.canva.com/design/DAGq0BwSHkA/7TBDlHSLGuCibQlmdbb_MQ/view?mode=preview) |

## Nice to have

| Image | Where it appears | Size | Set with |
| --- | --- | --- | --- |
| Events, content library, and groups page banners | Top of those site pages | 2560 x 640 px (4:1) | `edit_site` |
| Feed banners | Top of each feed, and the feed's link preview in Slack and on LinkedIn | 2400 x 1260 px (1.9:1), text in the middle half: the feed page crops it to 4:1 and the preview letterboxes it to 1200 x 630 | `update_feed` |
| Event cover images | Each event | 1280 x 720 px (wide; `community-setup` switches the community to wide covers) or 1080 x 1080 px (square, the default) | `create_event` |
| Profile frame | Overlay on a member's photo when they earn an award | 512 x 512 px PNG: a square border with rounded corners and a fully transparent center (photos are square, so not a ring) | `create_award` |
| Login page image | Beside the login form | 1280 x 720 px | `manage_login_marketing_panel` |

Max file sizes are 2 to 4 MB depending on the image; the docs page lists each.
