# Common Staffbase API Workflows

This document connects individual API specs into practical implementation tasks.

Use this file when a question is about building something real, not just looking up one endpoint.

Important: treat the YAML specs in `/specs` as the source of truth. This file is a workflow guide, not a substitute for the specs.

---

## 1. Create a user

### Goal
Create a user account in Staffbase.

### Likely API domain
- `users.yaml`

### Typical flow
1. Identify the user creation endpoint in the Users API
2. Prepare the required identity fields
3. Submit the create request
4. Capture the returned user ID
5. Optionally update profile fields or assign groups if those are separate concerns

### Inputs to think about
- first name
- last name
- primary email
- username or external ID if supported
- department, location, position, or profile attributes
- whether welcome email or activation behavior is configurable

### Output to capture
- created user ID
- any returned external identifier
- status or activation state if returned

### Common failure points
- missing required fields
- invalid field names
- unsupported custom profile fields
- assuming create also handles all access, permissions, or group membership
- inconsistent email or username constraints

### Implementation notes
- Do not assume custom fields behave like core fields
- If profile attributes are included, verify the exact accepted schema in the spec
- If group assignment is not part of create, treat it as a second step

---

## 2. Update a user

### Goal
Change an existing user’s profile or account data.

### Likely API domain
- `users.yaml`
- possibly `profile.yaml` depending on how profile data is separated

### Typical flow
1. Identify the user
2. Confirm which endpoint updates the target fields
3. Submit an update request with the correct body shape
4. Verify whether the API supports partial updates, full replacement, or both

### Common use cases
- update department
- update location
- update title or position
- set profile attributes used for segmentation
- activate or deactivate the user if supported

### Common failure points
- using the wrong user ID
- assuming patch semantics where the API expects a full object
- sending fields that are read-only
- mixing profile fields and core user fields incorrectly

### Implementation notes
- Check whether the endpoint expects path parameters
- Verify whether null values remove fields or are rejected
- Be careful with partial vs full update semantics

---

## 3. Create a group

### Goal
Create a group for targeting, access, membership, or content visibility.

### Likely API domain
- `groups.yaml`

### Typical flow
1. Create the group with its configuration
2. Set localization if required
3. Define admins, accessors, inclusions, or exclusions if supported
4. Save the returned group ID
5. Use that group ID in downstream workflows

### Common use cases
- audience targeting
- content visibility
- role-based segmentation
- administrative ownership

### Common failure points
- malformed localization object
- confusing group admins with members
- assuming inclusion rules work the same as explicit member assignment
- not understanding whether dynamic rules and manual membership can coexist

### Implementation notes
- Some group APIs are more configuration-heavy than they appear
- Read the schema carefully before treating groups as a simple list of users
- Group IDs often become important downstream inputs for pages, news, or notifications
- If group configuration depends on tags, validate the available tag values first instead of assuming the correct tag string

---

## 4. Add users to a group

### Goal
Associate users with a group after the group exists.

### Likely API domain
- `groups.yaml`
- possibly `users.yaml` if membership can also be managed there

### Typical flow
1. Create or locate the group
2. Collect the user IDs
3. Submit the membership update request
4. Verify the final membership state

### Inputs to capture
- group ID
- user IDs
- whether the endpoint supports add, replace, or remove semantics

### Common failure points
- mixing user IDs with external IDs
- assuming add semantics when the endpoint performs a replace
- sending users who are already included dynamically by rules
- confusing explicit membership with tag-based or rule-based targeting inputs

### Implementation notes
- Confirm whether the endpoint expects an array of user IDs or a more complex body
- If the API supports both rule-based and explicit membership, understand how they interact

---

## 5. Create a news post

### Goal
Create a news item that can later be updated, targeted, or published.

### Likely API domain
- `news.yaml`
- possibly `media.yaml` if an image is attached
- possibly `notifications.yaml` if distribution is separate

### Typical flow
1. Prepare the localized content object
2. Create the post
3. Capture the returned post ID
4. If needed, attach or reference media
5. If needed, publish or trigger notification behavior depending on the supported workflow

### Inputs to think about
- title
- teaser
- body content
- localization
- external ID
- image reference
- notification behavior
- target audience if supported

### Common failure points
- assuming create equals publish
- using HTML or rich content in the wrong field
- mixing media URLs with media IDs incorrectly
- unclear localization structure

### Implementation notes
- Verify whether image fields accept URLs, media IDs, or nested objects
- Verify whether the API supports draft vs published states
- Do not assume notification behavior is automatic

---

## 6. Update a news post

### Goal
Change or enrich an existing news item.

### Likely API domain
- `news.yaml`

### Typical flow
1. Identify the news item
2. Update the desired fields
3. Confirm whether the API expects a full content object or supports partial updates
4. Validate the final state

### Common use cases
- fix copy
- change teaser or title
- update localized content
- replace image reference
- update distribution-related metadata if supported

### Common failure points
- overwriting localization accidentally
- assuming partial updates preserve omitted fields
- confusing external ID with system ID

---

## 7. Create a page

### Goal
Create a page in a space and control who can read or administer it.

### Likely API domain
- `pages.yaml`
- `spaces.yaml`

### Typical flow
1. Identify the target space
2. Prepare localized title and content
3. Set visibility or reader access
4. Set admin access if required
5. Create the page
6. Capture the returned page ID

### Inputs to think about
- space ID
- title
- page body
- localized content
- published state
- reader IDs
- admin IDs

### Common failure points
- using the wrong space ID
- assuming page content is plain text when it expects HTML or structured content
- mixing reader IDs, admin IDs, and group IDs incorrectly
- assuming the page becomes visible immediately without publish state or navigation setup

### Implementation notes
- Confirm how page visibility is controlled
- Check whether navigation placement is a separate concern
- Verify whether publication is a simple boolean or a more complex workflow

---

## 8. Update a page

### Goal
Modify page content, access, or metadata.

### Likely API domain
- `pages.yaml`

### Typical flow
1. Identify the page
2. Update content and metadata
3. Verify access configuration
4. Save and confirm final state

### Common failure points
- replacing access rules accidentally
- overwriting localized content
- assuming omitted fields are preserved

---

## 9. Upload media and use it elsewhere

### Goal
Upload a file and use the resulting asset in content, pages, or other entities.

### Likely API domain
- `media.yaml`
- then a downstream API such as `news.yaml` or `pages.yaml`

### Typical flow
1. Upload the media asset using the media endpoint
2. Capture the returned media identifier or URL
3. Confirm whether the asset needs to be made public or transformed
4. Reference the media output in the downstream API request

### Common failure points
- trying to upload with JSON instead of multipart form data
- not capturing the right returned identifier
- assuming downstream APIs accept the same media representation
- forgetting a public URL conversion step if required

### Implementation notes
- Multipart endpoints should not be treated like normal JSON requests
- Check content type requirements carefully
- If there is a helper endpoint for public URLs, treat that as part of the workflow, not an optional afterthought

---

## 10. Send a notification

### Goal
Send a targeted notification to one or more recipients.

### Likely API domain
- `notifications.yaml`
- possibly `groups.yaml` if recipients are group-based

### Typical flow
1. Identify the recipient set
2. Build localized notification content
3. Send the notification
4. Verify supported recipient types and targeting rules

### Inputs to think about
- recipient user IDs
- group IDs
- title
- body
- deep link or route
- localization

### Common failure points
- unsupported recipient targeting format
- missing localization
- assuming notification delivery guarantees that are not documented
- confusing content creation with notification sending

### Implementation notes
- Verify whether notifications are standalone or tied to content entities
- Confirm whether links require relative routes, full URLs, or object references

---

## 11. Work with spaces

### Goal
Create, update, or reference spaces that are used by pages or other content structures.

### Likely API domain
- `spaces.yaml`

### Typical flow
1. Create or retrieve the space
2. capture the space ID
3. use the space ID in downstream page or content operations

### Common failure points
- trying to create pages without a valid space
- assuming titles or slugs can be used in place of IDs
- misunderstanding access inheritance

---

## 12. Make media URLs public

### Goal
Convert internal or raw media references into public URLs when supported.

### Likely API domain
- `media.yaml`

### Typical flow
1. collect one or more media URLs or references
2. call the public URL helper endpoint if documented
3. use returned public URLs in downstream content

### Common failure points
- assuming every returned media URL is already public
- using raw asset URLs in places that require public access
- confusing media ID with media URL

---

## 13. Use profile-related APIs

### Goal
Read or update profile structures or profile data, depending on what the API supports.

### Likely API domain
- `profile.yaml`
- possibly `users.yaml`

### Typical flow
1. determine whether the need is profile schema-related or user data-related
2. use the correct API domain
3. confirm whether the endpoint affects profile metadata, values, or configuration

### Common failure points
- assuming profile APIs are interchangeable with user APIs
- mixing profile field definitions with profile values
- assuming all profile fields are writable

---

## 14. Work with comments, chat, campaigns, quick links, and search settings

### Goal
Use smaller domain APIs correctly without over-assuming how they integrate with larger content workflows.

### Likely API domains
- `comments.yaml`
- `chat.yaml`
- `campaigns.yaml`
- `quick-links.yaml`
- `search-settings.yaml`

### Guidance
These domains are especially prone to over-assumption because they sound familiar. Do not assume conventional behavior from other platforms.

Before answering:
1. inspect the exact spec file
2. verify supported entity relationships
3. verify the request and response shapes
4. avoid guessing how these APIs connect to pages, news, or users unless the docs support that connection

---

## 15. Inspect available user tags

### Goal
Retrieve existing user tags that can be used for targeting and grouping users.

### Likely API domain
- `tags.yaml`

### Typical flow
1. Call the tags endpoint
2. Optionally filter by a specific tag value
3. Use pagination if more results exist
4. Review returned tag values before using them in downstream targeting or grouping logic

### Supported operation
- Retrieve tags only

### Query parameters to check
- `tag`
- `limit`
- `cursor`

### Important format note
If filtering by tag, the documented format is:

`profile:tagname:value`

Example:

`profile:city:berlin`

### Output to capture
- `total`
- `cursor`
- `tags[]`
- each tag's `id`
- each tag's `value`

### Common failure points
- assuming this API creates or updates tags
- sending the wrong tag filter format
- ignoring pagination when the result set is larger than one page
- confusing tag IDs with tag values

### Implementation notes
- This API is useful for lookup and validation
- Based on the documented spec, it should be treated as a read-only endpoint
- If a workflow requires tag assignment or mutation, verify that in another API rather than assuming it exists here

---

## General implementation checklist

Before giving a final answer, check:

- Am I relying on the YAML specs, not memory?
- Am I assuming create equals publish?
- Am I assuming JSON where the API expects multipart?
- Am I assuming partial update behavior without proof?
- Am I mixing internal IDs, external IDs, and URLs?
- Am I treating example payloads as authoritative?
- Am I being honest about unclear documentation?

If any answer is yes, tighten the response before proceeding.