# n8n Merge Request Approval Router

This n8n workflow routes a Merge Request (MR) review notification to different Slack users based on the repository name extracted from the MR link.

It is useful when different repositories require review from different sets of approvers.

---

## What it does

* Accepts an MR link as input
* Extracts the repository name from the link
* Uses a Switch node to determine which reviewer group should be notified
* Sends Slack direct messages to the mapped reviewers for that repository group

---

## Example behavior

* If the MR belongs to `repo-group-a1`, `repo-group-a2`, or similar repositories, the workflow sends the message to one reviewer group
* If the MR belongs to `repo-group-b1` or `repo-group-b2`, it sends the message to a different reviewer group
* If the MR does not match either group, it is routed to a default reviewer group

---

## Input format

This workflow expects an MR URL as chat input.

Example:

```
https://gitlab.example.com/group/repo-group-a1/-/merge_requests/123
```

The workflow extracts the repository name using:

```
$json.chatInput.split('/')[4]
```

Make sure your MR links follow a URL structure where the repository name is located at index `4` after splitting by `/`.

---

## Workflow structure

### 1. Chat Trigger

The workflow starts when a chat message is received.

### 2. Switch Node

The Switch node checks the repository name from the MR URL and routes execution into one of the following groups:

* `team_a`
* `team_b`
* `team_c`

### 3. Slack Nodes

Each branch contains multiple Slack nodes that send direct messages to the configured reviewers.

---

## Slack message format

Each reviewer receives a message like:

```
Hi Dev A,
Please review the MR: <mr-link>
```

---

## Configuration

Before using this workflow, update the following placeholders in the exported JSON:

### Slack user IDs

Replace placeholder values such as:

```
SLACK_USER_ID_DEV_A
```

with real Slack user IDs from your workspace.

### Slack credentials

Replace the placeholder credential reference:

```
SLACK_CREDENTIAL_ID
```

with your configured n8n Slack credential.

### Repository groups

Update the repository lists in the Switch node conditions:

```
['repo-group-a1', 'repo-group-a2', 'repo-group-a3']
```

to match your actual repository names.

### Message text

You can customize the Slack message text in each Slack node if needed.

---

## Prerequisites

* n8n instance
* Slack app / Slack OAuth credentials configured in n8n
* Permission to send direct messages to the target Slack users
* MR links following a consistent URL pattern

---

## How to use

1. Import the workflow JSON into n8n
2. Configure the Slack OAuth credential
3. Replace placeholder Slack user IDs with real ones
4. Update repository names in the Switch node
5. Test with a sample MR link
6. Activate the workflow if needed

---

## Notes

* This repository contains a sanitized version of the workflow intended for reuse
* Personal identifiers, internal repository names, workflow IDs, webhook IDs, and credential references have been replaced with placeholders
* The current workflow logic has been preserved as-is and has not been converted into a generic template structure

---

## Limitations

* Repository detection depends on a fixed MR URL structure
* Reviewer mappings are hardcoded in the workflow
* Adding or changing reviewers requires editing the workflow JSON

---

## Security and privacy

Before publishing your own version, verify that you have removed or replaced:

* Real names
* Slack user IDs
* OAuth credential IDs or names
* Webhook IDs
* Workflow instance metadata
* Internal repository names
* Any organization-specific wording

---

## License

You can choose any license appropriate for your repository, such as MIT.

---

## Contributing

Feel free to fork this workflow and adapt the reviewer mappings for your own repositories and teams.
