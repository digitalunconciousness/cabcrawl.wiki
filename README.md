# 🧭 Managing the Arcade Tracker Wiki

This wiki is a separate Git repository linked to the main **Arcade Tracker** project.

---

## 🔗 Clone the Wiki Locally

You can clone the wiki using:

```bash
git clone https://github.com/digitalunconciousness/arcade-tracker.wiki.git
```

This will create a folder named:
```
arcade-tracker.wiki/
```

---

## 📁 Editing the Wiki

1. Edit or add any `.md` file inside this folder.
   Each Markdown file becomes a page in the wiki.

2. Commit your changes:
   ```bash
   git add .
   git commit -m "Updated wiki documentation"
   ```

3. Push to GitHub:
   ```bash
   git push
   ```

Your updates will instantly appear in the repository’s Wiki tab.

---

## 🧩 Recommended File Naming

To control sidebar order, use numbered filenames:

```
1-Home.md
2-Getting-Started.md
3-Features.md
...
```

GitHub sorts wiki pages alphabetically, so numbering ensures logical navigation order.

---

## 📦 Importing Prebuilt Wiki Pages

If you have prebuilt wiki content (like from the `arcade-tracker-wiki-optimized.zip` package):

1. Extract the ZIP file.
2. Copy all `.md` files into your cloned `arcade-tracker.wiki/` directory.
3. Commit and push as shown above.

---

## 🤝 Contributor Tips

- Each Markdown file corresponds to one page.
- Use `#` for page titles — these become the wiki’s visible headers.
- Keep filenames short and descriptive.
- You can include images by placing them in the `/images` folder and using Markdown syntax:
  ```md
  ![Alt text](images/example.png)
  ```

---

✅ **That’s it!** You can now manage and version-control the Arcade Tracker Wiki like any other GitHub project.