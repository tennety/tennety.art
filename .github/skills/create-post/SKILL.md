---
name: create-post
description: 'Create a new artwork, illustration, or comic post for tennety.art. Use when asked to add, write, or publish a portfolio post with images and metadata.'
argument-hint: 'Artwork title, image paths, and any post details'
---

# Create a Portfolio Post

Create a new Markdown post and organize its images using this repository's conventions. Leave the existing admin interface unchanged.

## Offline-only boundary

- Perform this workflow using local files and local tools only. Do not upload, transmit, sync, push, deploy, publish, or send artwork, post content, or other local files to any remote service. Do not use web, remote repository, cloud storage, image-generation, or network-dependent tools, or install dependencies.
- Do not open or inspect image contents with tools that send the image to the model or any remote service. Use local filesystem checks and local copying instead. Do not print file contents, image data, or sensitive local information in tool output.
- A skill is an instruction, not a network sandbox. Chat messages, prompts, and tool outputs may be processed by the assistant service. Do not promise that this workflow or the assistant is fully offline or that information already provided in chat remains local. If strict offline privacy is required, stop and explain that an offline/local model and network isolation are needed.
- Do not perform network operations even if requested during this workflow. If a necessary local tool or dependency is unavailable, stop and explain the limitation instead of accessing the network.

## Gather details

1. Use details the user has already supplied. Ask for the title and the local paths to at least one artwork image if missing. Confirm gallery order when it is ambiguous.
2. Ask for the date, tags, description, thumbnail, and optional shop link as needed. Offer today's date, an empty tag list, an empty description, and the first gallery image as the thumbnail as defaults; do not assume facts about the artwork. Reuse existing tags where appropriate, but accept new ones.
3. Ask the user to confirm a proposed slug and any defaults that affect the post. A post in `content/posts/` is included in the next build and deployment; it is not a private draft. Do not claim it has been published until it is actually deployed.

## Create the post

1. Derive a slug from the title using the rules in `src/lib/validation.ts`: lowercase ASCII letters and digits separated by single hyphens. Check that the slug is nonempty, valid, and does not collide with an existing post or image directory. If there is a collision, agree on a different slug; never overwrite existing content.
2. Copy the supplied image files into `public/images/posts/<slug>/`. Keep the originals and avoid overwriting destination files; resolve duplicate filenames before copying. Preserve the supplied image format and quality. Include a separate thumbnail only if supplied, otherwise reuse the selected gallery image. Do not fabricate artwork or crop images without permission.
3. Create `content/posts/<slug>.md` with frontmatter matching existing posts. Use literal root-relative paths such as `/images/posts/<slug>/<filename>` in `images` and `thumb`. Preserve the requested gallery order. Set `title` and `date` as strings, `tags` and `images` as arrays of strings, and `thumb` as a string. Add `shop-link` and `orientation` only when supplied or confirmed. Use a valid `YYYY-MM-DD` date and escape user-provided values correctly; JSON frontmatter between `---` delimiters is supported by `gray-matter`.
4. Put the user's description in the Markdown body, using an existing post as a style reference. Preserve their meaning and voice; ask before inventing or substantially rewriting copy. An empty body is acceptable when the user chooses no description.

## Verify and report

1. Parse the new post with the project's `gray-matter` dependency and check that required fields have the expected types, the gallery is nonempty, and every local image and thumbnail reference resolves under `public/`. Check the selected date and slug are valid. Do not report a successful check unless it ran.
2. Run `npm run build` only if dependencies are already installed and network access is blocked for the build process and its children. Disable telemetry and do not install or fetch anything. If network isolation is unavailable, skip the build and explain why. Report any failure; do not change unrelated files to fix pre-existing problems.
3. Summarize the new post, image locations, gallery order, thumbnail, and verification results. Provide the post route for review. Do not commit unless explicitly requested; never push or deploy as part of this offline workflow.