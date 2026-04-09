# Endpoint Index

This file is a quick navigation guide for the API specs in this repository.

Use it to identify which spec file to inspect for a given task.

Important: this is only an index. Always verify details in the YAML spec files.

---

## Users

**Spec file:** `specs/users.yaml`

Use this file for tasks like:

- create a user
- update a user
- retrieve a user
- activate or deactivate a user if supported
- manage core user data
- work with user identity fields

Common prompt examples:

- How do I create a new user?
- How do I update department and location for a user?
- What fields are required to create a user?

---

## Profile

**Spec file:** `specs/profile.yaml`

Use this file for tasks like:

- inspect profile-related endpoints
- understand profile structures or fields
- determine whether profile data is managed separately from core users

Common prompt examples:

- Are custom profile fields handled here or in the Users API?
- How do profile-related fields work?

---

## Groups

**Spec file:** `specs/groups.yaml`

Use this file for tasks like:

- create a group
- update a group
- add or remove group members
- configure admins, accessors, inclusions, or exclusions
- use groups for targeting or access control

Common prompt examples:

- How do I create a group?
- How do I add users to a group?
- Can I manage dynamic membership rules?

---

## Tags

**Spec file:** `specs/tags.yaml`

Use this file for tasks like:

- retrieve existing user tags
- inspect tag values used for targeting or grouping users
- validate whether a tag exists before referencing it elsewhere
- paginate through available tags

Common prompt examples:

- What tags are available in this tenant?
- How do I filter tags by value?
- What is the correct format for the `tag` query parameter?
- Does the Tags API let me create or update tags?

Important note:

- Based on the documented spec in this repo, the Tags API should be treated as a read-only lookup API, not a tag management API

---

## Spaces

**Spec file:** `specs/spaces.yaml`

Use this file for tasks like:

- create or manage spaces
- retrieve space IDs needed by other APIs
- understand space-related configuration

Common prompt examples:

- How do I create a space?
- What do I need before creating a page inside a space?

---

## Pages

**Spec file:** `specs/pages.yaml`

Use this file for tasks like:

- create a page
- update page content
- manage page visibility
- assign readers or admins
- work with page content in a space

Common prompt examples:

- How do I create a page in a specific space?
- How do I update page content and access?

---

## Page Templates

**Spec file:** `specs/page-templates.yaml`

Use this file for tasks like:

- understand page template APIs
- work with reusable page structures if supported
- determine how templates relate to page creation

Common prompt examples:

- Are templates available for page creation?
- How do page templates work?

---

## News

**Spec file:** `specs/news.yaml`

Use this file for tasks like:

- create a news post
- update a news post
- inspect content structure
- understand notification-related settings if present in the News API

Common prompt examples:

- How do I create a news post?
- Can I attach an image to a news item?
- Does the create call also publish the post?

---

## Comments

**Spec file:** `specs/comments.yaml`

Use this file for tasks like:

- work with comments related to content if supported
- create, retrieve, or manage comment entities

Common prompt examples:

- How do comments work in the API?
- Can I create or moderate comments?

---

## Media

**Spec file:** `specs/media.yaml`

Use this file for tasks like:

- upload files or images
- retrieve media metadata
- work with media URLs
- make media URLs public if supported

Common prompt examples:

- How do I upload an image?
- Does media upload use multipart form data?
- How do I get a public URL for an uploaded asset?

---

## File Management

**Spec file:** `specs/file-management.yaml`

Use this file for tasks like:

- inspect file-related endpoints outside the Media API
- understand how file handling differs from media handling

Common prompt examples:

- What is the difference between file management and media?
- Which API should I use for this asset workflow?

---

## Notifications

**Spec file:** `specs/notifications.yaml`

Use this file for tasks like:

- send notifications
- inspect notification payloads
- understand recipient targeting and message content

Common prompt examples:

- How do I send a notification?
- Can I notify a group?
- What fields are required in a notification payload?

---

## Campaigns

**Spec file:** `specs/campaigns.yaml`

Use this file for tasks like:

- inspect campaign-related APIs
- understand campaign objects and their supported actions

Common prompt examples:

- What campaign endpoints are available?
- How do campaigns relate to content or notifications?

---

## Chat

**Spec file:** `specs/chat.yaml`

Use this file for tasks like:

- inspect chat-related endpoints
- understand supported chat operations

Common prompt examples:

- What does the Chat API support?
- Can I send or manage chat content through the API?

---

## Quick Links

**Spec file:** `specs/quick-links.yaml`

Use this file for tasks like:

- create or manage quick links if supported
- understand navigation shortcut objects

Common prompt examples:

- How do I create a quick link?
- How are quick links structured?

---

## Search Settings

**Spec file:** `specs/search-settings.yaml`

Use this file for tasks like:

- inspect search configuration endpoints
- understand search-related settings and controls

Common prompt examples:

- What search settings can be managed via API?
- Can search behavior be configured programmatically?

---

## Installation

**Spec file:** `specs/installation.yaml`

Use this file for tasks like:

- inspect installation or setup-related endpoints
- understand tenant or instance-level setup behavior if documented

Common prompt examples:

- What does the Installation API cover?
- Is there an API for environment or instance setup?

---

## Analytics

**Spec file:** `specs/analytics.yaml`

Use this file for tasks like:

- inspect analytics endpoints
- retrieve metrics or reporting data if supported
- understand analytics request filters and responses

Common prompt examples:

- What analytics endpoints are available?
- How do I pull reporting data?
- What dimensions or filters are supported?

---

## Cross-domain workflow examples

Use multiple spec files when the task spans more than one domain.

Examples:

### Create a user and assign them to a group
- `specs/users.yaml`
- `specs/groups.yaml`

### Upload an image and use it in a news post
- `specs/media.yaml`
- `specs/news.yaml`

### Create a page inside a space
- `specs/spaces.yaml`
- `specs/pages.yaml`

### Send a notification to a group after content is created
- `specs/news.yaml`
- `specs/notifications.yaml`
- `specs/groups.yaml`

### Validate tag values before using them in grouping or targeting logic
- `specs/tags.yaml`
- `specs/groups.yaml`
- possibly `specs/users.yaml` or `specs/profile.yaml` depending on the workflow

---

## Final reminder

This index is for navigation only.

Before answering any real implementation question:
1. inspect the relevant YAML spec file
2. confirm the exact method and path
3. verify field names and body shape
4. do not rely on assumptions from similar APIs