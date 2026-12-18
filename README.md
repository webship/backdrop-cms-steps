<p align="center"><img src="https://raw.githubusercontent.com/webship/backdrop-cms-steps/2.0.x/assets/logo.png" alt="Backdrop CMS logo" width="96"></p>

# backdrop-cms-steps

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship-js/backdrop-cms-steps) · [GitHub](https://github.com/webship/backdrop-cms-steps) · [Issues](https://github.com/webship/backdrop-cms-steps/issues) · [Releases](https://github.com/webship/backdrop-cms-steps/releases) · [Docs](https://webship.co/docs/webship-js/2.0.x/backdrop-cms-step-definitions) · [Webship-js](https://webship.co/docs/webship-js/2.0.x)
<!-- links:end -->

Cucumber step definitions for testing Backdrop CMS sites with
[webship-js](https://webship.co/docs/webship-js/2.0.x), a BDD browser automation
harness built on Playwright and Cucumber-js.

`@webship-js/backdrop-cms-steps` covers what Backdrop CMS itself renders,
whatever the theme: logging in and out and the session, the administration bar
and its menu search, the administration pages by name, content (create, edit,
publish, save as a draft, schedule, delete), the content, file and account
listings with their filters, sorting, operations and bulk actions, the rich text
editor (CKEditor 5), images and files, terms and tags, menus and menu links, the
layout editor (regions, blocks, moving blocks with the keyboard, visibility
conditions, save and cancel), accounts, roles and permissions, messages and form
errors, the status report, cron, the configuration manager, and the front-end
landmarks (primary navigation, breadcrumb, pager, search, teasers, blocks).

The steps are written against the markup of Backdrop CMS 1.35 with the standard
install profile (the Basis theme, the Seven administration theme). The pack
stands on its own: it needs webship-js and nothing else.

CI builds a real Backdrop CMS site with [DDEV](https://ddev.com) and runs the
whole suite against it, twice, on every push and pull request; see
[`.github/workflows/test.yml`](.github/workflows/test.yml).

## From nothing to a green run

What the machine needs: Docker, [DDEV](https://ddev.com), git, python3, and
Node.js 24 or later with npm. PHP and the database run in DDEV's containers;
the Bee command line comes as a DDEV add-on.

**1. The Backdrop CMS site.** The pack's own build script (the one CI runs)
installs the current Backdrop CMS with the standard profile in a DDEV project,
creates the accounts of [Test users](#test-users) and the content the features
name, and runs cron for the search index; it takes about a minute.

```bash
git clone https://github.com/webship/backdrop-cms-steps.git
SITE_DIR="$PWD/backdrop-site" backdrop-cms-steps/.github/scripts/build-ddev-backdrop-cms.sh
```

The site answers at `https://backdropcmssteps.ddev.site` (`PROJECT_NAME=<name>`
gives another project and `https://<name>.ddev.site`). The download of core
asks the GitHub API; with `GITHUB_TOKEN` (or `GH_TOKEN`) set, the build does not
depend on the anonymous limit of sixty requests an hour.

In the [Webship Workspace](https://github.com/webship/workspace), its Backdrop
CMS plugin builds the site instead, in a sites folder of the workspace (`test/`
here; `dev/`, `sandboxes/` and `demos/` work the same):

```bash
bash core/scripts/plugins.sh --require backdrop-cms --with-needs
bash core/scripts/plugins.sh --activate backdrop-cms --with-needs
bash core/scripts/plugins.sh --install backdrop-cms
bash test/cmd-backdrop-cms-project.sh mysite --install --add-users
```

That site answers at `https://mysite.ddev.site`. Its accounts are the plugin's
(`administrator`, `editor` and `member`, each with the password
`dD.123123ddd`; step 3 names them), and it has none of the content the pack's
script seeds: the first feature below needs none, the features of
[`tests/features/`](tests/features/) do. The script's seed file adds it, run
from the site's folder (`test/mysite`); the features then pass there too, but
for two lines that name the script's accounts (the account "admin" on the
administration bar, three rows in the account listing):

```bash
curl -sO https://raw.githubusercontent.com/webship/backdrop-cms-steps/2.0.x/.github/scripts/seed-site.php
ddev bee php-script seed-site.php && rm seed-site.php && ddev bee cron
```

**2. A test project.**

```bash
mkdir backdrop-tests && cd backdrop-tests
npm init -y
npm install --save-dev webship-js @webship-js/backdrop-cms-steps
npx init-webship-js
```

`npx init-webship-js` writes `cucumber.js`, `playwright.config.ts`, the
`tests/` folders with a first feature and the `npm test` scripts, and installs
Chromium. npm usually runs it already when it installs webship-js; a second
run changes nothing.

**3. `cucumber.js`.** Replace the file with the wiring of the pack: the step
files of webship-js and of the pack, the address of the site, and the accounts
(the JSON of [Test users](#test-users)).

```javascript
module.exports = {
  default: {
    requireModule: ['tsx/cjs'],
    require: [
      'node_modules/webship-js/tests/step-definitions/**/*.js',
      'node_modules/@webship-js/backdrop-cms-steps/tests/step-definitions/*.js',
      'tests/step-definitions/**/*.js',
    ],
    paths: ['tests/features/**/*.feature'],
    format: ['@cucumber/pretty-formatter', 'json:tests/reports/cucumber_report.json'],
    worldParameters: {
      launchUrl: process.env.LAUNCH_URL || 'https://backdropcmssteps.ddev.site',
      // The waits webship-js adds around each page, scenario and step (milliseconds).
      minWaitTime: { page: 3000, before_scenario: 0, after_scenario: 0, before_step: 0, after_step: 0 },
      // Chromium's note about the unload handler of Backdrop's own scripts is not an error of the site.
      javascript: { ignore: 'Permissions policy violation: unload is not allowed' },
      users: {
        admin: { username: 'admin', password: 'Admin123456789!' },
        editor: { username: 'editor', password: 'Editor123456789!' },
        member: { username: 'member', password: 'Member123456789!' },
      },
    },
  },
};
```

On a site from the Webship Workspace (step 1), the accounts are the plugin's:
`admin: { username: 'administrator', password: 'dD.123123ddd' }`, and `editor`
and `member` with the same password. Its address goes in `LAUNCH_URL` (step 5).

**4. A first feature**, `tests/features/first-run.feature`:

```gherkin
Feature: First run
  Scenario: The editor logs in and gets the administration bar
    Given I am logged in as "editor"
    Then I should see the administration bar

  Scenario: A visitor opens a page from the primary navigation
    Given I am an anonymous user
    When I click "About" in the primary navigation
    Then the page heading should be "About"
```

**5. Run it.**

```bash
npm test
```

(`LAUNCH_URL=https://mysite.ddev.site npm test` for a site at another address.)
A green first run prints every step, then the summary (the starter feature of
`npx init-webship-js` and the two scenarios above, passed) and the HTML report
it wrote:

```
3 scenarios (3 passed)
7 steps (7 passed)
0m06.000s (executing steps: 0m05.900s)
[webship-js] HTML report → …/tests/reports/cucumber_report.html
```

From there, copy the features of [`tests/features/`](tests/features/) (they
also ship in the package, under
`node_modules/@webship-js/backdrop-cms-steps/tests/features/`): together they
use every step of the pack. The suite runs twice in a row in CI on every change
and leaves the site as it found it; what it does not test is listed under
[What is not covered](#what-is-not-covered).

## Requirements

- Node.js 24 or later
- A webship-js 2.0 test project (webship-js 2.0.10 or later)
- A Backdrop CMS 1.x site to test

## Install

```bash
npm install --save-dev webship-js @webship-js/backdrop-cms-steps
```

Then add its steps to `cucumber.js`, after those of webship-js, as in [From nothing to a green run](#from-nothing-to-a-green-run).

In the [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x) (container-based, DDEV by default), the [`@webship.co/workspace-backdrop-cms`](https://webship.co/docs/webship-workspace/1.0.x/plugins/backdrop-cms) plugin builds a site and wires this pack into its tests: see [its Install section](https://github.com/webship/workspace-backdrop-cms#install).

## Quick start

1. Add the step files to the `require` list of your webship-js `cucumber.js`:

   ```javascript
   require: [
     'node_modules/webship-js/tests/step-definitions/**/*.js',
     'node_modules/@webship-js/backdrop-cms-steps/tests/step-definitions/*.js',
     'tests/step-definitions/**/*.js',
   ],
   ```

2. Point `launchUrl` at the site and name the accounts the suite logs in with
   (see [Accounts](#accounts)):

   ```javascript
   worldParameters: {
     launchUrl: process.env.LAUNCH_URL || 'https://your-site.example',
     users: {
       admin: { username: 'admin', password: process.env.SITE_ADMIN_PASSWORD },
       editor: { username: 'editor', password: process.env.SITE_EDITOR_PASSWORD },
     },
   },
   ```

3. Copy a feature file from [`tests/features/`](tests/features/) into your
   project and adjust the titles, menu links and search terms to the content of
   your site.

4. Run the suite:

   ```bash
   npx cucumber-js
   ```

## What is included

| Path | Purpose |
| --- | --- |
| `tests/step-definitions/backdrop.steps.js` | Session and front end: logging in and out, the session cookie, password reset, messages and their "Dismiss" link, form errors, the primary navigation and its toggle, the account menu of the header, breadcrumb, page heading, page tabs and the active tab, action links, pager, search, teasers, tags, images, blocks, the layout template and the theme of a page, "Access denied" and "Page not found", access to a path. |
| `tests/step-definitions/backdrop-admin.steps.js` | Administration: the administration bar (menus, menu search, account, flush caches, log out, also when the bar folds them away on a narrow window), pages by name, listings (filters, sorting, rows, operations, bulk actions), the dialog, confirmation forms, accounts, roles and permissions, the status report, cron, the configuration manager. |
| `tests/step-definitions/backdrop-content.steps.js` | Content: starting a piece of content, fields by their label, the rich text editor, publishing options (published, draft, scheduled, promoted, sticky), vertical tabs and collapsible fieldsets, saving, finding content by its title, files in fields and in the file listing, terms, autocomplete fields, menu links. |
| `tests/step-definitions/backdrop-layout.steps.js` | Layouts: the layout editor, regions and blocks (add, configure, move, disable, remove), the block list and its search, visibility conditions (in the dialog and under the block), save and cancel, the list of layouts. |
| `tests/step-definitions/backdrop-helpers.js` | Shared plumbing. It registers no step. |
| `tests/features/*.feature` | Reference features for a standard site with the seeded content. |
| `tests/fixtures/pixel.png` | The image the upload scenarios use. |
| `tests/check-examples.js` | Checks every `Example #n:` line and every feature step against the step patterns (`npm run test:examples`). |
| `tests/check-paths.js` | Checks that a feature or a scenario named on the command line runs alone (`npm run test:paths`). |
| `.github/scripts/build-ddev-backdrop-cms.sh` | Builds the site with DDEV, the test accounts and the seeded content (`seed-site.php`). |

## Users and roles

The accounts this suite signs in as, each with a real role of Backdrop CMS (the build makes them with its own tools).

| User | Role in Backdrop CMS | What they can do |
| --- | --- | --- |
| `admin` | administrator | Everything |
| `editor` | editor | Creates and edits content |
| `member` | (authenticated) | Own account only |

Roles as Backdrop CMS documents them: https://docs.backdropcms.org/documentation/users-roles-and-permissions

## Accounts

A feature never creates or deletes an account. The accounts are configuration:
they are created once when the site is built and named in
`worldParameters.users` of `cucumber.js`, by a handle the steps use
(`Given I am logged in as "editor"`).

| Handle | Role | Used for |
| --- | --- | --- |
| `admin` | Administrator | Layouts, menus, accounts, permissions, the status report, configuration. |
| `editor` | Editor (the stock role of the standard profile) | Content, tags and files; no layouts, menus, accounts or configuration. |
| `member` | Authenticated only | A signed-in user without any administration. |

For your own site, create the accounts with the tool you already use and give
their passwords through environment variables (`SITE_ADMIN_PASSWORD`,
`SITE_EDITOR_PASSWORD`, `SITE_MEMBER_PASSWORD`); never commit a real password.

## Test users

The accounts this repository's suite logs in as, exactly as `cucumber.js` lists
them in `worldParameters.users` (the default values; each one can be replaced
through `SITE_<HANDLE>_USER` and `SITE_<HANDLE>_PASSWORD`).
[`.github/scripts/build-ddev-backdrop-cms.sh`](.github/scripts/build-ddev-backdrop-cms.sh)
creates them on the local test site, and CI does the same on the runner: the
installer creates `admin`, the build script `editor` (with the stock Editor role)
and `member`. They are placeholder credentials of that throwaway site, not of
any real one.

```json
{
  "admin": { "username": "admin", "password": "Admin123456789!" },
  "editor": { "username": "editor", "password": "Editor123456789!" },
  "member": { "username": "member", "password": "Member123456789!" }
}
```

## Running the suite again and again

The site counts failed log ins and password reset requests and refuses the next
one after five for one account in six hours, or fifty from one address in an
hour. The reference features log in with a wrong password and ask for a
password reset on every run, so a site that is tested often reaches that count.
The site build script lifts the two limits (`flood_user_limit` and
`flood_ip_limit` of the `user.flood` configuration); do the same on your own
test site, never on a live one. When the limit is reached all the same,
`When I ask for a password reset for "..."` fails with the answer of the site
and this advice.

## Steps

One phrasing per step is listed here; every step has at least five in the JSDoc
block above its definition. Assertions read both ways (`should` and
`should not`), and the pronoun (`I`, `we`) is optional.

### `backdrop.steps.js`

**Logging in and out**

- `Given I am logged in as "admin"`
- `When I log in as "admin"`
- `When I submit the log in form with the username "admin" and the password "wrong"`
- `When I log out of the site`
- `Then I should be logged in as "editor"`
- `Then I should be logged out`
- `Then I should have a session cookie`
- `When I ask for a password reset for "editor"`

**Messages**

- `Then the status message should contain "has been created"`
- `Then there should be no error messages`
- `When I dismiss the status message`
- `Then the "Title" field should be marked as an error`

**Primary navigation**

- `Then the primary navigation should list "Home"`
- `When I click "About" in the primary navigation`
- `Then the primary navigation should mark "Home" as the current page`
- `When I toggle the primary navigation`
- `Then the primary navigation should be open`

**Account menu**

- `Then the account menu should list "Log out"`
- `When I click "My account" in the account menu`

**Breadcrumb, heading, tabs, action links**

- `Then the breadcrumb trail should be "Home"`
- `Then the page heading should be "Field note 12"`
- `Then I should see the "Edit" page tab`
- `When I open the "Edit" page tab`
- `Then the "View" page tab should be active`
- `When I follow the "Add content" action link`

**Pager**

- `Then I should see a pager`
- `When I go to the next page of the pager`
- `Then the pager should be on page 1`

**Search**

- `When I search the site for "apiary"`
- `Then the search results should list "Visit the apiary"`
- `Then the search should find 2 results`

**Content on the front end**

- `Then I should see the teaser "Field note 12"`
- `When I open the teaser "Field note 12"`
- `Then the content on the page should be published`
- `Then the content on the page should be tagged "Hives"`
- `Then the content on the page should show the image "pixel.png"`

**Blocks, layout template and theme of a page**

- `Then I should see the block titled "Search"`
- `Then the page should use the "Boxton" layout template`
- `Then the page should use the "basis" theme`

**Access denied, page not found**

- `Then the page should be an access denied page`
- `Then I should have access to "admin/content"`
- `When I open my account page`

### `backdrop-admin.steps.js`

**The administration bar**

- `Then I should see the administration bar`
- `Then the administration bar should list "Content"`
- `When I open "Structure > Layouts" from the administration bar`
- `Then the administration bar should fold its tasks`
- `When I search the administration bar for "Layouts"`
- `Then the administration bar search should suggest "Structure: Layouts"`
- `When I choose "Structure: Layouts" from the administration bar search`
- `Then the administration bar should show the account "editor"`
- `When I flush all caches from the administration bar`
- `When I log out from the administration bar`

**Administration pages by name**

- `Given I am on the "content" administration page`
- `When I go to the "content" administration page`

**Listings**

- `When I filter the listing by "Type" with "Post"`
- `When I sort the listing by "Title"`
- `Then the listing should list "Field note 01"`
- `Then the listing should start with "Field note 01"`
- `Then the listing should have 3 rows`
- `When I select the row "Field note 01" of the listing`
- `When I apply the "Unpublish content" action to the selected rows`
- `When I choose the "Edit" operation of the "Field note 01" row`
- `Then the "Field note 01" row should offer the "Edit" operation`

**The dialog**

- `Then I should see the dialog "Add block"`
- `When I press "Add block" in the dialog`
- `When I close the dialog`

**Confirmation forms**

- `Then I should be asked to confirm "Are you sure you want to delete"`
- `When I confirm with "Delete"`
- `When I cancel the confirmation`

**Accounts, roles and permissions**

- `Then the "Editor" role should have the permission "Access the content overview page"`
- `Then the account "editor" should have the "Editor" role`
- `Then the account "editor" should be active`
- `Then the site should have the role "Editor"`

**Status report, cron, configuration**

- `Then the status report should not show errors`
- `Then the status report entry "PHP" should contain "8."`
- `Then the status report entry "PHP" should be ok`
- `When I run cron`
- `When I export the configuration "system.core" of the group "System configuration"`
- `Then the exported configuration should contain "site_name"`
- `Then the configuration should not have staged changes`

### `backdrop-content.steps.js`
- `When I start a new "Post"`
- `When I save the content form`

**Fields by their label**

- `When I enter "A note from the suite" in the "Title" field`
- `When I pick "System configuration" in the "Configuration group" field`
- `Then the "Title" field should have the value "Field note 01"`

**The rich text editor**

- `When I write "<p>Hello <strong>bees</strong></p>" in the "Body" editor`
- `When I type "bold words" into the "Body" editor`
- `When I press the "Bold" button of the "Body" editor`
- `Then the "Body" editor should have the "Bold" button`
- `Then the "Body" editor should contain "<strong>bold words</strong>"`

**Publishing options**

- `When I set the content to be published`
- `When I set the content to be promoted`
- `When I schedule the content for "2031-05-01" at "09:30"`
- `When I give the content the menu link "Hive tour"`

**Vertical tabs and collapsible fieldsets**

- `When I switch to the "URL settings" vertical tab`
- `Then I should see the "Menu settings" vertical tab`
- `Then the "Publishing options" vertical tab summary should contain "Published"`
- `When I expand the "Formatting options" fieldset`

**Finding content by its title**

- `When I view the content "Field note 12"`
- `When I delete the content "A note from the suite"`
- `Given the content "A note from the suite" does not exist`
- `Then the content "Field note 01" should exist`
- `Then the content "Field note 01" should have the status "Published"`
- `When I upload the file "pixel.png" to the "Image" field`
- `Then the "Image" field should hold the file "pixel.png"`
- `When I remove the file of the "Image" field`
- `Given the file "pixel.png" does not exist`
- `Then the file "pixel.png" should exist`

**Terms**

- `When I add the term "Wax" to the "Tags" vocabulary`
- `When I delete the term "Wax" from the "Tags" vocabulary`
- `Given the term "Wax" does not exist in the "Tags" vocabulary`
- `Then the "Tags" vocabulary should have the term "Bees"`
- `When I type "Hon" into the "Tags" field and pick the suggestion "Honey"`

**Menu links**

- `When I add the link "Notes" to "about" in the "Primary navigation" menu`
- `When I delete the link "Notes" from the "Primary navigation" menu`
- `Given the link "Notes" does not exist in the "Primary navigation" menu`
- `When I disable the link "Notes" of the "Primary navigation" menu`
- `Then the "Primary navigation" menu should have the link "Home"`

### `backdrop-layout.steps.js`
- `Given I am editing the "Default Layout" layout`
- `Given the "Default Layout" layout has no unsaved changes`
- `When I save the layout changes`
- `When I cancel the layout changes`
- `Then the layout should have unsaved changes`

**Regions and blocks**

- `Then the layout should have the "Sidebar" region`
- `When I open the block list of the "Sidebar" region`
- `When I search the block list for "Search"`
- `Then the block list should offer "Search form"`
- `When I choose "Syndicate" from the block list`
- `When I add the "Syndicate" block to the "Sidebar" region`
- `When I configure the "Syndicate" block of the "Sidebar" region`
- `When I remove the "Syndicate" block from the "Sidebar" region`
- `When I disable the "Syndicate" block of the "Sidebar" region`
- `Then the "Syndicate" block of the "Sidebar" region should be disabled`
- `When I move the "Syndicate" block of the "Sidebar" region to the "Footer" region`
- `When I move the "Syndicate" block of the "Sidebar" region up`
- `Then the "Sidebar" region should have the "Syndicate" block`
- `Then the "Sidebar" region should have 0 blocks`
- `Then the "Syndicate" block of the "Sidebar" region should have a condition containing "Editor"`
- `Then the "Header block" block should come before the "Primary navigation" block in the "Header" region`

**Visibility conditions**

- `When I start the visibility condition "User account: Role" in the dialog`
- `Then the dialog should list a visibility condition containing "Editor"`

**The list of layouts**

- `Then the "Default Layout" layout should use the "Moscone Flipped" template`
- `Then the "Dashboard" layout should have a condition containing "Access Dashboard"`
- `Then the "Home page" layout should apply to the path "home"`

## Composing with webship-js

The pack adds what the platform needs and leaves the rest to webship-js. A few
built-in steps the reference features use next to the pack's own:

```gherkin
Given I am an anonymous user
Given I am viewing the site on a "xs" device
When I press "Save"
When I check "Editor"
Then I should see "Not published" in the "Unpublished field note" row
Then the response status code should be 403
Then the page should have exactly one h1
```

Two things to know when you mix them:

- A required field prints a star inside its label, so the label reads
  "Title \*". webship-js looks a label up exactly: `I fill in "Title *" with ...`
  finds the field and `I fill in "Title" with ...` does not. The pack adds
  `I enter "..." in the "Title" field`, which takes the label without the star
  and also reads "Body (Edit summary)" as "Body".
- The forms carry no browser validation (no `required` attribute): an empty
  required field is refused by the site with an error message, so a scenario
  needs no step to switch browser validation off.
- The administration bar measures the window. When its items do not fit, the
  search, the account link and "Log out" fold behind "More tasks" (for an
  administrator at 1400 pixels and below), and on a narrower window the menu
  folds behind "Menu". The steps of the bar open the folded part themselves;
  `Then the administration bar should fold its tasks` states which case a
  scenario covers.
- Pages for visitors are cached by the site and, for a few minutes, by the
  browser. After a change that should show at once to visitors (a saved
  layout), flush the caches and reload:
  `When I flush all caches from the administration bar`, then
  `When I reload the page` on the page a visitor opens.

## Run this repository's suite

```bash
npm install
npx playwright install chromium

# A standard site in DDEV (project "backdropcmssteps"), with the accounts and content:
SITE_DIR="$PWD/site" .github/scripts/build-ddev-backdrop-cms.sh

npm run test:examples        # examples and feature steps against the patterns
npm run test:paths           # a feature named on the command line runs alone
npx cucumber-js --dry-run    # no undefined or ambiguous step
npm test                     # the whole suite, against https://backdropcmssteps.ddev.site
```

`LAUNCH_URL` points the suite at another site, `FEATURES` runs a subset
(`FEATURES=tests/features/layouts.feature npm test`) and `CUCUMBER_TAGS` a lane
(`CUCUMBER_TAGS=@critical npm test`). A feature named on the command line runs
alone (`npx cucumber-js tests/features/layouts.feature`), and so does one
scenario (`npx cucumber-js tests/features/layouts.feature:<line>`, the line of
its `Scenario:`). The suite leaves the site as it found it:
content, terms, links, files and layout changes a scenario makes, it removes.
Remove the site with `ddev delete -Oy` in `site/`.

## What is not covered

- Comments, revisions, URL redirects, translation and multilingual sites.
- Creating views, content types, fields, vocabularies, menus, roles or accounts
  (the suite never changes the structure or the configuration of the site).
- Layouts with flexible templates, layout contexts and relationships, and
  dragging blocks with the mouse (blocks are moved with the keyboard, the way
  the editor supports it).
- Importing configuration, updates of core and modules, maintenance mode.
- Themes other than Basis and Seven: the steps use the classes core prints, but
  only the stock themes were run.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.

## License

MIT. See [LICENSE](LICENSE).

## Logo

The Backdrop CMS logo in this README is the logo in the Backdrop CMS repository (`core/themes/seven/logo.png`) and belongs to the Backdrop CMS project. The Backdrop CMS name and logo are trademarks of their owner; this pack is not affiliated with or endorsed by them.
