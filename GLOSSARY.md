# Glossary

**Project**: a body of work registered with the service, such as porting nv-rs. It owns one Backlog and declares its own Done Rule.

**Backlog**: the set of Work Items a Project has registered.

**Work Item**: one unit of work a Contributor can claim. It has a kind, such as a function to port or a pull request to review. _Avoid_: ticket, task.

**Claim**: one Contributor's exclusive, time-limited hold on one or more Work Items, taken all at once or not at all. It is a lease: it lasts only while the Contributor renews it, and it ends as released, expired, retired or resolved. A new Claim must show life within a short start window, or it expires unstarted. Every Claim is kept in history. _Avoid_: lock, reservation.

**Fencing Token**: a number that only ever increases and is issued with each Claim. Every write about that Claim must present it, so a holder whose Claim already expired cannot change anything.

**Canary**: a Work Item with a known answer, handed out like any other, so models can be measured honestly.

**Contributor**: a person allowed to claim in a Project, identified by their GitHub account. A Contributor may work from several machines and with many models.

**Access Rule**: a Project's rule for who is a Contributor. For nv-rs, that means organisation members, collaborators and anyone with a merged commit.

**Done Rule**: the check a Project declares to decide that a Work Item is done. For nv-rs, a function is done when it is typed on the default branch. The service never takes "done" from a Contributor's word.

**Sync**: a Project sending its full list of Work Items to the service. Each item carries a stable key, a priority and what blocks it. Items missing from a Sync are retired.

**Attempt**: one model's try at the Work Items of a Claim, reported with the model-gateway's record of the model that served it, the route and the cost. Each Attempt is judged accepted or wrong by the Project's Gate, or marked not judged (model unavailable, timeout, infrastructure, or a Project with no Gate).

**Gate**: the check a Project declares for judging an Attempt, identified by its hash. The Contributor's client runs it.

**Resolution Rate**: a model's accepted Attempts divided by its judged Attempts. It is shown apart from the Done Rate, which counts Work Items that met the Done Rule.

**Related Issue**: a GitHub issue or pull request linked to a Work Item. When a Work Item is claimed, its Related Issue is claimed too: the agent assigns and comments, and the service's GitHub App identity does it as a fallback.
