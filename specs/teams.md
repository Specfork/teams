# Teams

**Status:** Draft · **Prefix:** TEAM

## Purpose

Users group into teams with roles; apps attach their own resources and permissions to a team.

## Data model

| Entity | Field | Type | Required | Limits |
|---|---|---|---|---|
| Team | id, name, slug, private, time_zone, require_2fa | id, text, text, bool, text, bool | yes | name 1–100; slug `[a-z0-9-]` 2–64, unique with usernames, not reserved; private default false; time_zone IANA, default the creator's; require_2fa default false |
| Team | logo, bio | url, text | no | bio ≤ 500 chars |
| Membership | user, team, role, accepted, joined_at | id, id, enum, bool, time | yes | `(user, team)` unique; role `viewer`, `member`, `admin`, `owner`; accepted default false; joined_at set on accept |
| Invite | id, team, email, role, sender, token_hash, expires_at | id, id, text, enum, id, text, time | yes | one open invite per `(team, email)`; token ≥ 128 random bits, single use, only a hash stored; expires after 7 days |
| HeldSlug | slug, until | text, time | yes | 30 days after a team is deleted |

## Requirements

| ID | Requirement | Verified by |
|---|---|---|
| TEAM-1 | Team: `id`, `name` (1–100), `slug` (`[a-z0-9-]`, 2–64, unique across teams and usernames, in both directions), `logo?`, `bio?`, `private` (default false: member list visible on the public page). | given a user named `acme`, when a team asks for slug `acme`, then the answer is `taken`; given team `acme`, when someone signs up as `acme`, then `taken` |
| TEAM-2 | Membership `(user, team)` unique: `role`: `viewer` < `member` < `admin` < `owner`, `accepted` (bool). Unaccepted memberships grant nothing and count for nothing: not as a member, not as an owner. | given an invite to `ben` not yet accepted, when `ben` reads the team, then the answer is 403 |
| TEAM-3 | Any verified user can create a team and becomes its `owner`, accepted. | given verified user `ann`, when she creates team `acme`, then her role is `owner` and `accepted` is true |
| TEAM-4 | Admins invite by email with a role ≤ their own; invite = single-use token valid 7 days; re-inviting replaces the token and the role. Inviting someone who is already an accepted member → `already_member`. | given admin `ann`, when she invites `ben@x.test` as `owner`, then the answer is 403 |
| TEAM-5 | Accepting: a signed-in user with the invited email accepts; a new person signs up via the link (email counts as verified) and joins on signup. Wrong email → refused. | given an invite for `ben@x.test`, when `cat@x.test` opens the link signed in, then the answer is `wrong_email` and no membership changes |
| TEAM-6 | Permissions: read team and members: viewer+; update team, invite, remove members (below own role): admin+; change roles, transfer ownership, delete team: owner. | given `ben` and `cat` both `member`, when `ben` removes `cat`, then the answer is 403 |
| TEAM-7 | A team always has ≥ 1 accepted owner: the last accepted owner can't leave, be removed or be demoted (`last_owner`), whatever invitations are pending. | given sole owner `ann` and a pending owner invite for `ben`, when `ann` leaves, then the answer is `last_owner` |
| TEAM-8 | Members can leave; removal or leaving ends access immediately. | given `ben` removed from `acme` with session `s1` open, when `s1` reads the team, then the answer is 403 |
| TEAM-9 | Deleting a team deletes its resources; deleting a user removes their memberships (refused while they're a sole accepted owner). | given `ann` the only accepted owner of `acme`, when she deletes her account, then the answer is `last_owner` |
| TEAM-10 | Apps extend TEAM-6 with their own resource rows (resource, action, minimum role); the default for unlisted actions is admin+; a row's minimum role may be `viewer` only for reading or for actions the requiring spec names as viewer-safe (e.g. commenting). | given a requiring spec with no row for action `export`, when a `member` exports, then the answer is 403; when an `admin` does, then it succeeds |
| TEAM-11 | `viewer` never creates, updates or deletes team resources unless a TEAM-10 row explicitly allows that action for viewers. | given `viewer` `vic`, when he edits a team record, then the answer is 403 |
| TEAM-12 | `[@specfork/auth 2fa: on]` Team setting `require_2fa` (default false): only an owner who has 2FA on themselves can turn it on. Members without 2FA (`@specfork/auth:AUTH-9`) then get 403 `2fa_required` on every team resource until they enable it; they can still leave the team. | given `require_2fa` on and `ben` without 2FA, when `ben` reads a team record, then the answer is 403 `2fa_required`; given owner `ann` without 2FA, when she turns the setting on, then `2fa_required` |
| TEAM-13 | Team `time_zone` (IANA), default the creating owner's; requiring specs use it as the default for team resources. | given owner `ann` in `Europe/Berlin`, when she creates a team, then its `time_zone` is `Europe/Berlin` |
| TEAM-14 | Moving a resource to another team needs admin+ in both teams; members of the old team lose access at once. | given `ann` admin of `acme` and only `member` of `beta`, when she moves a record from `acme` to `beta`, then the answer is 403 |
| TEAM-15 | When a membership ends, every requiring spec's on-member-removed rules (e.g. unassign) run before access ends, in the same operation. | given `ben` assigned to 2 records, when he is removed, then both records have no assignee |
| TEAM-16 | Reserved slugs (`app`, `api`, `admin`, `login`, `signup`, `settings`, `static`, `www`, plus any a requiring spec adds) are refused; a deleted team's slug is held for 30 days against both new teams and new usernames, as a deleted user's username is (`@specfork/auth:AUTH-16`). | given slug `api`, when a team asks for it, then the answer is `reserved`; given team `acme` deleted 29 days ago, when a team or user asks for `acme`, then `taken` |
| TEAM-17 | A `viewer` can't be made responsible for a resource (assignee, owner, lead) in any requiring spec; demoting a member to viewer clears those roles as in TEAM-15. | given `viewer` `vic`, when a record is assigned to him, then the answer is `viewer_not_assignable` |
| TEAM-18 | An invitation is worth no more than the person who sent it. When an invite is accepted, the sender must still be an accepted member whose role is ≥ the invited role; otherwise the invite is void (`invite_void`) and must be sent again by someone who may. | given admin `ann` invited `ben` as `admin` and was then demoted to `member`, when `ben` accepts, then the answer is `invite_void` and `ben` is not a member |
| TEAM-19 | Two changes at the same moment cannot do together what neither may do alone. Role changes, removals, leaving and accepting in one team take effect one at a time; each is checked against the state the previous one left. | given owners `ann` and `ben` and no others, when each demotes the other at the same moment, then exactly one succeeds and the other gets `last_owner` |
| TEAM-20 | A team is not stuck when its owners are locked out of the instance. If every accepted owner is locked (`@specfork/auth:AUTH-22`), an instance admin may make the longest-standing accepted admin an owner, or the longest-standing member when there is no admin; the locked owners keep their role. | given sole owner `ann` locked and admin `ben`, when an instance admin promotes for `acme`, then `ben` is `owner` |

## Invariants

| ID | Always true | Attacked by |
|---|---|---|
| TEAM-I1 | A team that exists has at least one accepted owner. | no-ownerless-team |
| TEAM-I2 | A membership that was never accepted gives no access and no vote in any rule. | pending-grants-nothing |
| TEAM-I3 | Nobody holds a role higher than the role of the member who invited or promoted them had at that moment. | stale-invite-is-void |
| TEAM-I4 | After a membership ends, that person can do nothing in the team. | removed-means-out |

## Operations

Used by the scenarios in [checks/teams.yaml](../checks/teams.yaml). Accounts come from `@specfork/auth` operations.

| Operation | Inputs | Result | Errors |
|---|---|---|---|
| create_team | name, slug | team_id | `taken`, `reserved` |
| invite | team_id, email, role | invite | 403, `already_member` |
| accept_invite | invite | none | `wrong_email`, `invite_void`, `token_expired` |
| leave | team_id | none | `last_owner` |
| remove_member | team_id, user | none | 403, `last_owner` |
| set_role | team_id, user, role | none | 403, `last_owner` |
| read_team | team_id | name, members | 403 |

## Examples

- sole owner invites a second owner, then leaves before it is accepted → `last_owner`
- pending invitee reads the team → 403
- admin invites as `owner` → 403
- admin invites as `admin`, is demoted, invite accepted → `invite_void`
- two owners demote each other at once → one succeeds, one `last_owner`
- slug `api` → `reserved`; slug of a team deleted 29 days ago → `taken`

## Out of scope

- Organizations with sub-teams and domain auto-join, custom roles, SCIM.

## Decisions

- Mostly designed here: the source (Cal.diy, enterprise code removed) kept only roles, membership and invite redemption.
- Slugs share one namespace with usernames so `/{slug}` URLs never clash.
- 0.2 adds `viewer` (read-only, the source's view-only and guest roles) but keeps fixed roles; per-resource access belongs to the requiring spec.
- 0.4: "owner" in TEAM-7 and TEAM-9 means an accepted owner. A model of TEAM-2..9 for three users found the sequence "the only owner invites a second owner, then leaves": every row's own check passed, and the team had nobody who could act as owner. Counting only accepted owners holds in all 217 states of that model.
- 0.4: an invite depends on its sender at the moment it is accepted (TEAM-18). Otherwise a demoted or removed admin leaves behind keys that still open the door at their old level.
- 0.4: only an owner who has 2FA can require it (TEAM-12), so the setting cannot lock out the one person able to turn it off.
- One area file holds all rows although it is over the cheap-buildable size limit (FMT-13): splitting would change IDs that other specs cite.
