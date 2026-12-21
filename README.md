# Static Maintenance Page
This is the static maintenance page for https://student.worldcampus.psu.edu. It is
a fail-safe mechanism designed to be used at times when the application hosting
provider is not in a state capable of safely hosting the application. Examples
of times when this maintenance page should be used include the following:

## Active security incidents
If Penn State IT or the Office of Information Security deems it necessary to
disallow access to the hosting vendor's infrastructure, this page is to be
immediately configured to display.

## Prolonged vendor outages
Presently, this application is hosted by Acquia, which is based in the
US-East-1 Amazon Web Services region. The hosting contract does ***NOT***
include multi-region failover. In cases where Acquia, or the greater US-East-1
region is experiencing a prolonged outage, this maintenance page can be served
from alternative infrastructure (GitHub + Cloudflare).

## How to Enable
This maintenance page is enabled through Snippets within Cloudflare. To access
this snippet, sign in to the Cloudflare account and navigate to
`Rules -> Snippets`. Find the snippet named `wcprospect8_maintenance` and
enable it. This will ***immediately*** begin rewriting all traffic flowing into
https://student.worldcampus.psu.edu/* with the static page.

### Communication Protocols
When activating the maintenance page, there are certain organizational
protocols that must be followed depending on the nature of the situation.

#### Activation Criteria
The maintenance page should only be activated if:
- The Office of Information Security (OIS) directs Penn State IT to do so.
- The website has been compromised or defaced.
- World Campus Marketing requests activation.

#### Communication Procedures
1. If the on-call IT representative is not already involved, contact them
   first at **814-865-0050**.
2. Notify the designated Marketing contacts.
3. The on-call IT representative is responsible for establishing a
   Microsoft Teams war room.
4. Use the Teams war room to coordinate maintenance page activation,
   incident communications, and service restoration.

##### On-Call IT Representative (as of December 2026)
Parker <jhp131@psu.edu> is the designated on-call IT representative for this
holiday break.

##### Marketing Contacts (as of December 2026)
- Dave Housley
- Denny Connolly
- Kristin Terrill

##### War Room
The on-call IT representative shall create the Teams war room per incident.

## How to update
The maintenance page can be updated by opening pull requests to this
repository. Simple Markdown files are used in conjunction with Jekyll to
generate the static site. For the most part, simple content updates can be made
by editing the `index.md` file in the repository root.

### Who can request updates?
Presently, content update requests can be made by the following individuals:
- Dave Housley <ddh16@psu.edu>
- Denny Connolly <djc5014@psu.edu>
- Kristin Terrill <kmc278@psu.edu>

If an update request comes in from another source, immediately notify Dave and
Denny so they can validate the request before proceeding.

### Testing updates locally
To properly review pull requests, this repository can be built locally by
running the following commands (with Ruby installed):

```bash
bundle install
bundle exec jekyll serve
```

The console output will display the `Server address` to access the static site
locally.

### Who can approve updates?
For security purposes, at least one authorized reviewer must approve all
requests. For an up-to-date list of authorized reviewers, see the `CODEOWNERS`
file.
