# Contributing to the Technical Learning Library

[Library home](README.md) · [Content & Documentation Policy](CONTENT_POLICY.md) · [Catalog](CATALOG.md)

Thank you for helping improve the Technical Learning Library. This guide explains what we accept and how to submit changes.

## Before you start

1. Read the [Content & Documentation Policy](CONTENT_POLICY.md). Contributions outside its scope will be declined.
2. Check the [Catalog](CATALOG.md) to make sure the resource is not already listed.
3. For a new resource or a structural change, open an issue first so maintainers can confirm scope and placement.

## What we accept

- New entries for technical resources within the six library categories
- Corrections to existing entries, such as titles, links, module lists or prerequisites
- Companion materials, such as code samples or errata, for which a maintainer has confirmed the rights to publish
- Documentation, navigation and formatting improvements

## What we do not accept

- Anything listed under [Exclusions](CONTENT_POLICY.md#3-exclusions)
- Copied third-party content of any kind
- Complete course files, unless redistribution has been explicitly approved
- Unverified claims, invented resources or promotional copy

## Adding a resource

1. Choose the category that matches the resource's primary subject.
2. Create a folder inside that category using a kebab-case name, for example `02-software-engineering/my-resource-name/`.
3. Copy [templates/course-entry.md](templates/course-entry.md) into the folder as `README.md` and complete every field. Write **To be confirmed** for unknown values.
4. Add the resource to the category `README.md` table.
5. Add the resource to [CATALOG.md](CATALOG.md) and update the category count in the summary table and in the main [README.md](README.md).
6. Check that all relative links resolve.

## Pull request checklist

- [ ] The resource falls within the library scope and is not excluded
- [ ] The source label (**Original Resource** or **External Reference**) is correct
- [ ] No copyrighted third-party material is included
- [ ] No course files are uploaded without approved redistribution rights
- [ ] All statements are accurate and verifiable
- [ ] Catalog, category page and resource page are consistent
- [ ] All internal links work

## Updating difficulty levels

A resource's level appears in three places, and all three must match:

1. The resource page (`Level` row)
2. The category `README.md` table
3. [CATALOG.md](CATALOG.md)

To find every provisional level, search the repository for `(provisional)`. To confirm a level, remove the `(provisional)` marker in all three places. To change a level, replace the value in all three places. Make level changes in a single pull request.

## Style

Follow the [documentation standards](CONTENT_POLICY.md#7-documentation-standards). In short: professional English, one H1 per page, a navigation line under the title, relative links, and no emoji or promotional language.

## Commit messages

Use concise, imperative commit messages, for example:

```text
Add FastAPI Masterclass entry to Python & Programming
Fix Gumroad link for Production RAG Mastery
```

## Review

The maintainer reviews every pull request and may request changes, adjust placement, or decline contributions that do not meet the policy.

---

[Library home](README.md)
