## Submission

These are the guidelines to be followed when delivering deliverables for milestone and/or final payment requests.
_Details of this submission process are still being fine tuned and will be added to this document when they are complete._

### Content

The submission should contain the following information:

- **Name of the grant project**
- **Link to the open-source code/delivery**
- **[License](#license)**
- **[Documentation](#documentation)**
- **[Formatted code](#formatted-code), according to a set of guidelines**
- **[Testing Guide](#testing-guide)**
- **Any [additional information](#additional-information)**

### License

In order to successfully receive grant funding for your application it is necessary for the project to have open source code.
We prefer Apache 2.0, but MIT or Unlicense are also acceptable. If your delivery comprises multiple repositories, make sure to include the license for each of them.

### Documentation

We value high-quality open source code, but even the most performant code is of little use if it lacks proper documentation.

We require that you document (where applicable):

- API calls
- Architecture overview and individual component details
- Algorithms and protocols that are core to your project
- Any other fundamental building blocks to your technology

All documentation must be public and part of the grant-related code repository. This will make it easier for the community to use or adapt your project.

**Note**: Only focus on your **own** contributions. Do not write detailed explanations of already existing components, e.g. IPFS.

### Formatted code

A codebase that is easy to read is also easy to use. We suggest adopting one style from Day 1 and adhering to it across the entire team.
This helps to keep the commit history clean and facilitates any reviews of the introduced changes.

For **Clarity**, we strongly recommend formatting your code according to the [official guidelines](https://github.com/clarity-lang/reference/blob/master/reference.md) and [Clarity Book](https://book.clarity-lang.org/ch13-01-coding-style.html).

For **Rust**, we encourage formatting any additional support libraries or helpers by following the [Style Guidelines](https://doc.rust-lang.org/1.0.0/style/README.html).

For **any other** deliveries, please commit to a particular style & let us know which official guidelines you adopt.

### Testing Guide

We require that each milestone delivery includes a comprehensive test suite, consisting of:

#### A step-by-step guide demonstrating how your code achieves the milestones

Please provide documentation on how to install, compile, run and test the deliverable(s). Make sure to include all necessary prerequisites. Common issues while replicating test results involve, among others, undocumented dependencies, version numbers, local database setups, breaking changes in the main branch since delivery, OS- and browser-specific incompatibilities.

Depending on the deliverable, this could include (but is not limited to)

- how to embed your library in another application,
- how to make example API calls to your service,
- running your web app, and
- steps to complete some desired action in your mobile app.

#### Unit Tests

As with any quality software project, each logical code component should be testable.

#### Integration Tests

We prefer dockerfiles to avoid problems with versions and dependencies.

### Additional Information

Provide any addition information you see fit at the bottom of your deliverable.

**Note**: If you are not delivering code as part of your project, such a test suite is not applicable. This mainly applies to projects centering on design, research or hardware. If that is the case, please provide detailed instructions on how else we can test/run/replicate your deliverable.</br>

<br/>

## Continue to:
[Funding Stream Details](https://github.com/stacksgov/Stacks-Grant-Launchpad/wiki/Funding-Stream-Details)