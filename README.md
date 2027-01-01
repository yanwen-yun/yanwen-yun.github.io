# Yanwen Yun’s website

English: https://yanwen-yun.github.io/ · 中文: https://yanwen-yun.github.io/zh/

## Updating the site

Everything you might want to change is in the `_data` folder. Open a file on GitHub, click the pencil icon, edit it, and click **Commit changes**. The English and Chinese pages both update within a few minutes.

| To change | Edit |
| --- | --- |
| Published papers | `_data/publications.yml` |
| Working papers, work in progress, resting papers | `_data/working_papers.yml` |
| Books | `_data/books.yml` |
| Projects | `_data/projects.yml` |
| Talks and conferences | `_data/talks.yml` |
| News on the home page | `_data/news.yml` |
| Introduction, contact details, CV page | `_data/profile.yml` |
| Menu names and headings | `_data/ui.yml` |

To add an item, copy an existing block, paste it where you want it, and change the text.

- Lines ending in `_zh` are shown on the Chinese pages.
- Keep the quotation marks around the text and the spaces at the start of each line.
- For quotation marks inside the text, use “ ” and not " ".

If a change does not appear, open the **Actions** tab. A red cross means the file has a typing mistake. The previous version of the site stays online until it is fixed.

**Photo:** replace `assets/portrait.jpg` (416 × 520) and `assets/portrait-large.jpg` (720 × 900), keeping the file names.

**CV:** the CV page lists the PDFs set under `CV PAGE` in `_data/profile.yml`. The PDFs themselves go in the `assets` folder.

The site uses no outside fonts, scripts or trackers, so its pages open without services that are blocked in mainland China. Links that lead to Google still need Google. The font is [Barlow](https://github.com/jpt/barlow), under the licence in `assets/fonts/OFL.txt`.
