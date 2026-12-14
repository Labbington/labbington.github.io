# How to update the lab website

You can do everything below in your browser on github.com — no software needed. Changes go live 1–2 minutes after you commit.

> **Editing in the browser:** open the file on GitHub, click the ✏️ pencil icon, make your change, then click **Commit changes**. To add a new file, go to the folder and choose **Add file → Create new file** (or **Upload files** for photos).

## Add yourself to the People page

1. Upload a square photo (about 600×600 px, under 300 KB) to `images/people/`, named `firstname-lastname.jpg`.
2. Open `people/_template.qmd` and copy its contents.
3. In `people/current/`, create `firstname-lastname.qmd`, paste, and fill in your details. Set `image:` to `../../images/people/firstname-lastname.jpg`.
4. Insert the image into the page by typing `![caption-if-you-want-one](../../images/people/firstname-lastname.jpg)` in the location you want the image.

When you graduate or leave, move your file to `people/alumni/` and change `subtitle` to your role and years (e.g. `PhD Student, 2020–2025`) and `description` to where you are now.

## Post lab news

1. In `news/posts/`, create a new file named `YYYY-MM-DD-short-title/index.qmd` (typing the `/` in GitHub's filename box creates the folder).
2. Start it with:

   ```yaml
   ---
   title: "Your headline"
   description: "One-sentence summary"
   date: 2026-12-13
   categories: [fieldwork]   # e.g. fieldwork, publication, award, outreach, lab
   image: photo.jpg          # optional: upload photo.jpg into the same folder
   ---
   ```

3. Write the post below the `---` in plain Markdown.

## Add or edit a field site on the map

Edit `data/field-sites.csv`. Each row is one marker: `name, project, theme, lat, lng, description, link`. Put quotes around any value that contains a comma.

## Add a publication

Edit or update `publications.bib` Commit changes.

## Markdown basics

`**bold**`, `*italic*`, `[link text](https://...)`, `## Heading`, `- bullet`, and `![alt text](images/photo.jpg)` for an image.

## Ground rules

- Keep photos small (under ~500 KB). Large images slow the site and bloat the repo.
- Get permission before posting photos of people, especially field partners and community members.
- For bigger changes (new pages, layout, navigation), open a pull request so someone can review it first.
