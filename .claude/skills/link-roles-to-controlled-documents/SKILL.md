---
name: link-roles-to-controlled-documents
description: Maintain role links between controlled QMP, QMA, SOP, and Policy pages and the Role Catalogue. Use when asked to add, link, or synchronize document-role relations. Routes QMP/QMA in QMS scope to QMS Roles, ISMS SOPs to SOP- Training required for  1, and ISMS Policies to Policy - Training for. Updates relation properties only and links only Approved roles.
---

# Link roles to controlled documents

Source: Notion skill page https://app.notion.com/p/semdatex/Link-roles-to-controlled-documents-c2c01aea292982b38b510135babbf3f7

## Purpose

Maintain role links between controlled QMP, QMA, SOP, or Policy pages and the Role Catalogue (ISMS & QMS) (https://app.notion.com/p/32a01aea29298035906afa187d35a756, data source `collection://32a01aea-2929-81bb-aa5c-000b342b36ac`). Update relation properties only. Do not edit document content, role descriptions, Role Type, status, version, or approvals.

## Before updating

1. Load the target page and its data source schema. Read the document type, scope, existing relations, and the procedure's role assignments. For QMS or ISMS records, follow the ISMS & QMS Database Playbook (https://app.notion.com/p/5f94d803102b4f7a83ac66d9be9cf108).
2. Link only roles with a clear responsibility or required role-based training in the document. Do not treat generic groups such as "squad," "performer," or "verifier" as individual catalogue roles unless the document identifies a specific role.
3. Resolve each role to an exact matching record in the Role Catalogue. Use only records with status `Approved`. Never create a role, change its status, or link an ambiguous or unapproved record. The only exception is the placeholder role `n/a` (https://app.notion.com/p/41901aea292980d5afd3c1c7f769ea68), used as described below. Ask the user to resolve gaps before linking.

## Choose the document relation

Use the exact property name from the loaded schema. Do not create a missing property or change the database schema.

1. For a QMP or QMA whose Scope includes QMS, link the assigned roles in `QMS Roles`. Also link `n/a` in both `SOP- Training required for  1` and `Policy - Training for`.
2. For an ISMS SOP, link the assigned roles in `SOP- Training required for  1`. Preserve the two spaces before `1`.
3. For an ISMS Policy, link the assigned roles in `Policy - Training for`.

If the document type or scope does not match these cases, or its scope is missing or mixed, ask which relation to use before writing.

## Update and verify

1. Preserve existing valid links and add the missing approved roles without duplicates. A request to add roles does not authorize removing existing links. Remove links only when the user explicitly asks to remove them or to replace the full relation set.
2. Update only the selected relation property on the document. Do not edit the page body or the Role Catalogue's `Role Type` property.
3. Verify the relation and its paired Role Catalogue property where available. `QMS Roles` pairs with `QMPs`, `SOP- Training required for  1` pairs with `Relevant SOPs `, and `Policy - Training for` pairs with `Policies`. Avoid writing the same two-way relation twice.
4. Confirm which relation was updated. If a role is missing, ambiguous, or not Approved, do not add it; state what needs confirmation.

## References

- Role-management reference: QMP-FAD-04 Role Management (https://app.notion.com/p/14a01aea292980888f14c017e0f1911b)
- [Published] QMS & ISMS Documentation and Records (https://app.notion.com/p/30501aea2929802a9ef9d8e24552536d)
- Role Catalogue (ISMS & QMS) (https://app.notion.com/p/32a01aea29298035906afa187d35a756)
