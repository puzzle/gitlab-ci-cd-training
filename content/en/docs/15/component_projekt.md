---
title: "15. CI/CD Component Project"
weight: 15
sectionnumber: 15
---

## CI/CD Component Project

A **CI/CD component project** is a dedicated Git repository that hosts one or more reusable CI/CD configuration units (components). Instead of duplicating YAML jobs across multiple repositories, you maintain the logic in one place and include it wherever needed.

### Why and When to Create One

Create a dedicated component project when:

* **Logic is repeated across multiple projects:** Build, test, lint, security scan, or deployment jobs are copied between repositories and drifting out of sync.
* **You want centralized maintenance:** A bug fix or tool upgrade should roll out cleanly via versioning (semantic tags like `1.0.0`, `1.1.0`) rather than manual edits in every repo.
* **You need a standardized organizational baseline:** Teams should consume vetted, compliant CI/CD templates without having to understand every underlying implementation detail.

For a single repository or a one-off job, a component project is usually overkill—keep that configuration local in `.gitlab-ci.yml` or a local template file.

### Component Project vs. Ready-Made Components


| Aspect | Custom Component Project | Ready-Made Components (CI/CD Catalog) |
| --- | --- | --- |
| **Ownership** | Maintained by your team or organization | Maintained by GitLab or the open-source community |
| **Customization** | Full control over scripts, images, and rules | Limited to the inputs exposed by the author |
| **Security & Compliance** | Tailored to internal policies, air-gapped registries, and compliance rules | Covers general best practices; may need extra hardening |
| **Setup Effort** | Higher upfront effort (repo, tests, releases) | Minimal—just include the component with inputs |
| **Best For** | Internal workflows, proprietary tools, standardized security baselines | Standard tasks (e.g., linting, Docker builds, basic SAST) |

*Rule of thumb:* Check if a maintained ready-made component already covers your needs before building and maintaining your own.

### Where to Create It

Create the component project in a **shared group or namespace** (for example, `your-org/ci-components/<component-name>`) with:

* **Read access** for all teams and projects that need to include the component (or public/internal visibility, depending on your security policy).
* **Restricted write/maintainer access** so changes go through merge requests and code review.

#### Standard Directory Structure

```text
my-component-project/
├── templates/
│   ├── security-scan.yml        # Individual reusable component
│   └── lint.yml                 # Optional additional component
├── .gitlab-ci.yml               # Pipeline to test and release the components
├── README.md                    # Detailed usage guide and input documentation
└── LICENSE                      # Required if you publish to the CI/CD Catalog
```

### How to Make Components More Dynamic

Use `spec:inputs` at the top of your component template (`templates/<component-name>.yml`) to parameterize behavior instead of hardcoding values:

* **Provide sensible defaults:** Set `default:` values for optional inputs so consumers only have to specify what differs from the standard case.
* **Validate inputs early:** Use `type:` (`string`, `number`, `boolean`, `array`), `options:` (allowed list of values), or `regex:` to catch misconfigurations before the pipeline runs.
* **Keep job names and stages flexible:** Expose inputs like `stage`, `job_name`, or `image_tag` so teams can plug the component into different pipeline layouts without conflicts.

{{< details title="show solution" mode-switcher="normalexpertmode" >}}

{{% readAndHighlight file="/manifests/15.0/deploy.yml" code="true" lang="yaml" highlight="hl_lines=1-14" %}}

{{< /details >}}

You use it just like the other components:
{{< details title="show solution" mode-switcher="normalexpertmode" >}}

{{% readAndHighlight file="/manifests/15.0/.gitlab-ci.yml" code="true" lang="yaml" highlight="hl_lines=20-22 " %}}

{{< /details >}}
### Important Notes (Don't Miss These)

+ **Always pin versions**: Consumers should reference a specific release tag (e.g., **@1.2.0**), not **@main** or **@~latest** in production, so breaking changes don't silently break pipelines.

+ **Avoid hardcoding secrets or project-specific variables**: Pass variable names or rely on CI/CD variables configured in the consuming project—never commit tokens into a component project.

+ **Test before releasing**: Never tag a release without running your component project's .gitlab-ci.yml against the actual component templates.

+ **Document breaking changes**: Treat your component like a library. If you rename an input or change a default behavior, bump the major version and document it clearly in README.md or a CHANGELOG.md.

+ **Keep components focused**: One component should do one clear job well. Avoid building massive "do-everything" templates that become hard to read, secure, and debug.
