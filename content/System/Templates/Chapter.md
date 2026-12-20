---
publish: true
created:
modified: 2026-11-12T16:42:05.745Z
published: 2026-11-12T16:42:05.745Z
tags:
  - resource
  - chapter
chapter_number:
chapter_title:
book:
page_start:
page_end:
page_length:
---

# Executive Summary

# Highlights

> [!quote] P1

**Takeaway**

---
# Navigation
`````tabs
tab: Back
```dataview
TABLE chapter_title AS Title, tags
FROM #chapters
WHERE book = this.book
  AND chapter_number < this.chapter_number
SORT chapter_number DESC
LIMIT 5
```
tab: Next
```dataview
TABLE chapter_title AS Title, tags
FROM #chapters
WHERE book = this.book
  AND chapter_number > this.chapter_number
SORT chapter_number ASC
LIMIT 5
```
`````
<%await tp.file.move("Resources/PARA")%>
<%*
tp.hooks.on_all_templates_executed(async () => {
    const file = tp.file.find_tfile(tp.file.path(true));

	const number = await tp.system.prompt("Chapter Number:");
    const title = await tp.system.prompt("Chapter Title:");
	const page_start = await tp.system.prompt("Enter Start Page Index:");
	const page_end = await tp.system.prompt("Enter End Page Index:");

    // Find project notes
    const bookFiles = tp.app.vault.getMarkdownFiles().filter(f => {
        const cache = tp.app.metadataCache.getFileCache(f);
        const tags = tp.obsidian.getAllTags(cache) ?? [];
        return tags.includes("#book") && !tags.includes("#template");
    });

    // Searchable picker: select a project note
    const book = await tp.system.suggester(
        f => f.basename,
        bookFiles,
        false,
        "Search books..."
    );

    if (!book) return;

    let tags = await tp.system.prompt(
        "Tags:", "resource,chapter,", false, true
    );

    tags = (tags ?? "")
        .split(",")
        .map(tag => tag.trim())
        .filter(tag => tag !== "");

    const date = tp.date.now();

    await tp.app.fileManager.processFrontMatter(file, fm => {
        fm.tags = tags;
        fm.chapter_title = title;
		fm.chapter_number = parseInt(number);
        fm.created = date;
        fm.book = `[[${book.path.replace(/\.md$/, "")}]]`;
		fm.page_start = parseInt(page_start);
		fm.page_end = parseInt(page_end);
		fm.chapter_length = fm.page_end - fm.page_start;
    });
});
%>