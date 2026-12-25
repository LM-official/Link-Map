# Update the Link Map digital garden

Integrate the links provided below or in my accompanying message into the existing digital garden. They may be videos, articles, websites, documentation, repositories, tools, papers, or other resources.

## Understand the garden and the links

- Read the current `content/` directory, including `index.md`, all hubs, and all entries. Read `README.md` for the garden's conventions. Base your decisions on the contents and structure at the time of this request.
- Open and examine each supplied link. Understand its actual subject and purpose using the source itself, including descriptions, chapters, or transcripts when relevant. If a source is inaccessible, use reliable available information. Ask for clarification if its subject cannot be established.
- Check for existing entries about the same subject, related topics, resource collections, and duplicate URLs.

## Integrate the resources

- Add another source about an existing subject to its existing entry. Add a useful reference to the relevant resource collection when appropriate. Create a new entry only when the subject merits its own place in the graph.
- Give each new entry one primary home in the most relevant existing hub or collection, under the appropriate heading. Follow the garden's current taxonomy and use its existing tags according to the resource's purpose.
- Connect related subjects through annotated wiki links in `## Connections` sections. Explain the specific relationship in a short sentence. Prioritize direct, meaningful connections, including across domains. Add links from existing entries to new ones where they improve navigation. Avoid loosely related connections and unnecessary duplication.
- Match the surrounding Markdown exactly in style, language, naming, and level of detail. Use descriptive titles, concise descriptions, plain URL bullets with labels where useful, and the existing YAML frontmatter and wiki-link conventions. Preserve existing file formatting and meaningful URL parameters.
- Keep changes focused on the supplied resources and their relevant connections. Preserve existing notes and uncommitted user changes, and update the README entry or hub count if the number of pages changes.

## Verify the update

- Check that all supplied resources are included or that any existing duplicates are accounted for.
- Build Quartz by running `npm run quartz -- build` inside `quartzV4/`. Quartz reads the root-level `content/` folder and writes the site to `quartzV4/public/`. Verify that internal links and section anchors resolve and all entries are reachable from Home.
- Briefly report which entries were created or updated, where the resources were placed, their main connections, and any verification limitations.

Leave the changes in the working tree for review. Commit or publish only when explicitly requested.

## Links to add

<!-- Paste the URLs here. -->
