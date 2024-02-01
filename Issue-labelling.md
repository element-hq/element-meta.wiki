You can find the full list of project labels here for [web/desktop](https://github.com/vector-im/element-web/labels), [Android](https://github.com/vector-im/element-android/labels) and [iOS](https://github.com/vector-im/element-ios/labels).

We strive to completely cover all applicable issues with these core labels:

1. __Type__ — Every issue is assigned a type:
   * __T-Defect:__
     Bugs, crashes, hangs, vulnerabilities, or other reported problems ([web/desktop](https://github.com/vector-im/element-web/labels/T-Defect), [Android](https://github.com/vector-im/element-android/labels/T-Defect) and [iOS](https://github.com/vector-im/element-ios/labels/T-Defect))
   * __T-Enhancement:__
     New features, changes in functionality, performance boosts, user-facing
     improvements ([web/desktop](https://github.com/vector-im/element-web/labels/T-Enhancement))
   * __T-Task:__
     Refactoring, enabling or disabling functionality, other engineering tasks ([web/desktop](https://github.com/vector-im/element-web/labels/T-Task))
   * __T-Other:__ Questions, user support, anything else ([web/desktop](https://github.com/vector-im/element-web/labels/T-Other))

2. __Severity__ — Only issues labelled `T-Defect` are also assigned a severity, examples are provided for these (based off [usability standards](https://www.nngroup.com/articles/ten-usability-heuristics/)):
   * __S-Critical:__
     Prevents work, causes data loss and/or has no workaround ([web/desktop](https://github.com/vector-im/element-web/labels/S-Critical))
     * Example:
       * Users cannot fulfil a simple task
   * __S-Major:__
     Severely degrades major functionality or experience of the product, with no satisfactory workaround ([web/desktop](https://github.com/vector-im/element-web/labels/S-Major))
     * Examples:
       * Users aren’t in control and feel stuck (no emergency exits)
       * UI is not accessible ([guidelines](https://www.w3.org/TR/WCAG21/))
       * Users aren’t in control and feel stuck (no emergency exits)
       * Error prevention does not exist
   * __S-Minor:__
     Impairs non-critical functionality or suitable workarounds exist ([web/desktop](https://github.com/vector-im/element-web/labels/S-Minor))
     * Examples:
       * No visual consistency or symmetry
       * Information is not structured to fulfil users’ primary goals
       * Lack of visual feedback on system status (i.e: loading status)
       * Language is not clear or inconsistent
       * Cognitive load is heavy
   * __S-Tolerable:__
     Low/no impact on users ([web/desktop](https://github.com/vector-im/element-web/labels/S-Tolerable))
     * Examples:
       * Lack of Flexibility (personalisation, shortcuts and customisation)
       * Help & documentation is not easily accessible

3. __Occurrence__ — All issues labelled `T-Defect` are also assigned a prevalence:
   * __O-Frequent:__ Affects or can be seen by most users regularly or impacts most users' first experience ([web/desktop](https://github.com/vector-im/element-web/labels/O-Frequent))
   * __O-Occasional:__ Affects or can be seen by some users regularly or most users rarely ([web/desktop](https://github.com/vector-im/element-web/labels/O-Occasional))
   * __O-Uncommon:__ Most users are unlikely to come across this or unexpected workflow ([web/desktop](https://github.com/vector-im/element-web/labels/O-Uncommon))
 
   This label may also be used for other types of issues.

4. __Area__ — Most issues are assigned one or several "areas" using one of the
   many `A-` prefixed labels, e.g. `A-Composer` or `A-Spaces`. Each area label
   maps to a group of features or portion of the UI surface in the app. All A-*
   labels should have a description and the colour should be ```#bfd4f2``` unless
   it's a team label.

### Other common labels

We have a handful of other labels which are added on an as-needed basis, and not expected to be exhaustive:

* __Exceptions__ — Special flags for issues and pull requests:
  * __X-Needs-Info:__
    This issue is blocked pending further information from the reporter
    ([web/desktop](https://github.com/vector-im/element-web/labels/X-Needs-Info))
  * __X-Regression:__
    Denotes things breaking which previously worked
    ([web/desktop](https://github.com/vector-im/element-web/labels/X-Regression))
  * __X-Release-Blocker:__
    Issues which must be resolved before making a release
    ([web/desktop](https://github.com/vector-im/element-web/labels/X-Release-Blocker))

* __Good first issue__ / __Help
  wanted__ —
  Well-defined issues which are suitable for folks new to the codebase
  ([web/desktop](https://github.com/vector-im/element-web/issues?q=is%3Aopen+label%3A%22Good+first+issue%22%2C%22Help+wanted%22+))

* __A11y__ / __Meta__ / __I18n__ / __Privacy__ / __Security__ —
  Issues which fall under these conceptual themes (which apply to many software
  projects and are not specific to Element)

* __Sponsored__ —
  Used internally by Element to denote issues with external funding
  ([web/desktop](https://github.com/vector-im/element-web/labels/Sponsored))

### Ad hoc labels (`Z-`)

We have reserved the `Z-` prefix for ad hoc labels. Please use `#ededed` colour
for new `Z-` labels unless there is a good reason to use something else.

Any member of the core team is welcome to create labels beginning with `Z-` for
any purpose, such as tracking personal areas of interest or providing a common
way to label cross-repo initiatives. The prefix avoids interference with the
project's main labels.

### `Help Wanted` and `good first issue`

`Help Wanted` issues must be ready to develop. This means that 
- Product decision is made and clearly stated
- Design decision is made and designs are attached if needed (note that external people may not have access to Figma)
- This issue does not have any of the following labels:
  - `X-Blocked`
  - `X-Needs-Design`
  - `X-Needs-Info`
  - `X-Needs-Product`
  - `X-Won't-Fix`
- This issue is suitable for someone who is a competent coder but may not be familiar Element.
- If there are a number of technical approaches that could be taken, it is clear which approach we would expect.

`good first issue` must fulfil all the requirements for `Help Wanted` and:
- Be suitable for someone who is new to coding
- Have the `Help Wanted` label

### Labs labels

When you add any labels for features in labs, you need to update the automation for those:
* Web: [labelling](https://github.com/vector-im/element-web/blob/develop/.github/workflows/triage-labelled.yml#L12-L21) and [unlabelling](https://github.com/vector-im/element-web/blob/develop/.github/workflows/triage-unlabelled.yml#L41-L51)
* Android: [labelling](https://github.com/vector-im/element-android/blob/develop/.github/workflows/triage-labelled.yml#L12-L21) and [unlabelling](https://github.com/vector-im/element-android/blob/develop/.github/workflows/triage-unlabelled.yml#L42-L52)
* iOS: [labelling](https://github.com/vector-im/element-ios/blob/develop/.github/workflows/triage-move-labelled.yml#L12-L21) and [unlabelling](https://github.com/vector-im/element-ios/blob/develop/.github/workflows/triage-move-unlabelled.yml#L41-L51)

### Team labels

Teams at Element can chose have their own labels to assist with automation and triage. These should be in the format `Team: <name of team>` and should match that team's colours.

### Exceptions

You will see that some labels, such as `A11y`, `Security` and `Sponsored` do not fit with any of the labels above. Use them when their definitions are fulfilled by the issue. We will not rename these labels for now to ensure that they have high visibility.