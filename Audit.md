# Audit and security checks

The factory can audit a repo, and it checks each change against OWASP ASVS 5.0.
Go back to [Home](Home).

## Security review of each change

The `security-reviewer` checks each diff against ASVS 5.0 level 1 and level 2.
It reads the plugin file `asvs.md`. This file holds the section IDs, the requirement IDs of level 1 and 2, and hints of the factory.
It holds no ASVS text.
Each finding of the security reviewer names its ASVS ID.

## Audit the repo

Run `/factory:audit [part]`.
Without a part, the auditor reads the full repo. With a part, it reads only that folder of the repo.

1. The `auditor` agent writes `.factory/audit/audit.md`.
   The findings are in three sections: `Must fix`, `Should fix`, and `Nice to have`.
2. The skill shows each numbered finding with its section.
3. You pick the findings to queue, by number (for example "2 and 5") or by section (for example "all must fix").
4. The skill searches for duplicates with `issue_search`. A duplicate gets no new issue.
5. `issue_create` makes one factory issue for each other pick.

## Audit the repo against ASVS

Run `/factory:audit security [part]`.

1. The auditor checks the repo against ASVS level 1 and level 2.
   It writes `.factory/audit/security.md`.
   The `## Checklist` has one row for each requirement, with `pass`, `open`, or `n/a`.
   The `## Open` section has one numbered finding for each open requirement.
2. The skill shows the counts of `pass`, `open`, and `n/a`.
   Then it shows the open findings with the section ID and the level. Level 1 comes first.
3. You pick by number, by section, or by level, for example "all L1".
4. The skill searches for duplicates with the section ID and some key words.
5. `issue_create` makes one issue for each other pick, with the label `security`. L1 picks come first.
6. The `security_md` tool writes the checklist into `SECURITY.md`, between `<!-- factory:asvs:start -->` and `<!-- factory:asvs:end -->`.
   It changes no other text in the file. It also runs when you pick no requirement.
7. Commit `SECURITY.md` yourself.

## Limits

- The audit creates an issue only for a finding that you pick.
- The audit files in `.factory/audit/` stay until the next audit writes them again.
- ASVS level 3 is not checked.

## Changes
- #160: check each diff against OWASP ASVS 5.0 level 1 and 2.
- #161: audit the repo against ASVS, and open one issue for each open requirement that you pick.
