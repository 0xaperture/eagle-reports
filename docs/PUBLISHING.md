# Repeatable Eagle Forecast Studio publishing workflow

1. Run Eagle Forecast Studio and refresh your available data.
2. Generate the designated weekly or four-week outlook. Verify the target period, data freshness and model uncertainty; retain the source report privately.
3. Copy the weekly template from _drafts into _posts. Fill in the editorial summary and forecast table. Do not paste internal logs, API keys, raw datasets, or private location details.
4. In a separate report section, record dated recent observations and their sources. Label social-only/unverified reports and stale evidence. Do not turn an unverified report into a confirmed count.
5. Attach a public-safe forecast graphic if desired. Put it in assets/images with a unique date-based name and set image, image_alt and image_caption in the report front matter.
6. Include direct source links and limitations. Recommend photography opportunities based on evidence and uncertainty, not guaranteed sightings. Verify access and conditions before travel.
7. Commit to a review branch, preview if available, then merge into main. Check the deployed post, archive, dates, tables, image and links on desktop and mobile.

## Initial acceptance
- [ ] Reports landing page loads on HTTPS.
- [ ] Archive shows the empty state until a real post is published.
- [ ] About page is readable.
- [ ] Publish a genuine sourced report; verify new article and archive entry.
- [ ] Inspect mobile layout and report tables.
- [ ] Confirm parent 0xAperture link and update if custom domain is configured.

The main landing site and Eagle Reports project can release independently. Updating an Eagle Reports Markdown file does not require editing the parent landing page.
