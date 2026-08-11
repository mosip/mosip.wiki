# Full Example

Here's an example workflow for contributing to a MOSIP project repository hosted on GitHub, using the `id-repository` project currently on version `1.2.x`.

In this example, your GitHub username is `sasi` and you're submitting a basic bug fix.

## Preparing Your Fork

### 1. Fork the Repository

Click **Fork** on GitHub to create your own fork, for example:

```text
sasi/id-repository
````

Choose to **fork all the branches**.

### 2. Clone Your Fork

Clone the repository to your local machine:

```bash
git clone https://github.com/sasi/id-repository.git
cd id-repository
```

### 3. Add the MOSIP Repository as Upstream

Add the original MOSIP repository as the `upstream` remote:

```bash
git remote add upstream https://github.com/mosip/id-repository.git
```

### 4. Prevent Accidental Pushes to Upstream

To prevent accidentally pushing changes directly to the MOSIP repository, disable push access to the `upstream` remote:

```bash
git remote set-url upstream "Do not push"
```

Fetch the latest changes from the upstream repository:

```bash
git fetch upstream
```

### 5. Create a Branch

Create a new branch based on the version you're contributing to:

```bash
git branch <bugname-or-featurename> upstream/1.2.0
```

Switch to your new branch:

```bash
git checkout <bugname-or-featurename>
```

### 6. Set Up the Development Environment

Set up the project's development requirements:

```bash
mvn install -Dgpg.skip
```

You can use your preferred code editor or IDE.

## Making Your Changes

### 1. Add a Changelog Entry

Add an appropriate changelog entry and credit yourself for the contribution.

### 2. Write Tests

Write tests that demonstrate the expected or corrected functionality.

Make sure the tests **fail before your changes** and **pass after your changes**.

### 3. Make Your Changes

Implement the required changes:

```text
Hack, hack, hack!
```

### 4. Run the Tests

Run the test suite again and make sure:

* Your new tests pass.
* Existing tests continue to pass.
* Your changes do not introduce regressions.

### 5. Check Code Coverage

Ensure that Sonar code coverage is maintained.

Most MOSIP repositories require code coverage to remain above **80%**.

### 6. Commit Your Changes

Commit your changes with the relevant Jira issue number in the commit message.

For example:

```bash
git commit -m "[MOS-2346] Adding new upload feature in Pre-registration module for POA documents"
```

## Creating a Pull Request

### 1. Push Your Changes to Your Fork

Push your branch to your fork on GitHub:

```bash
git push origin <bugname-or-featurename>
```

### 2. Create a Pull Request

Go to your fork on GitHub.

GitHub will detect your new branch and provide a **Contribute** option. Click it and select **Open pull request**.

### 3. Describe Your Changes

In the pull request description:

* Mention the issue number if your contribution addresses an existing issue.
* If you're submitting a new bug fix or feature, describe the issue and your proposed fix.
* Provide enough context and details to help reviewers understand the change and your approach.

### 4. Submit the Pull Request

Review your changes and click **Submit pull request**.

Please be patient while the maintainers review your contribution. They will get back to you as soon as they can.

For urgent queries or to discuss your contribution with the community, visit the [[MOSIP Community Forum](https://community.mosip.io/)](https://community.mosip.io).

---

## Quick Workflow

In summary, the contribution workflow is:

**Fork → Clone → Add Upstream → Create Branch → Set Up → Make Changes → Test → Commit → Push → Create Pull Request → Review**

```
```