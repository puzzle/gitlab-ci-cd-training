---
title: "13. Parallel Matrix Jobs"
weight: 13
sectionnumber: 13
---

## Parallel Matrix Jobs (`parallel:matrix`)

The `parallel:matrix` keyword lets you run the same job configuration **multiple times in parallel** within a single pipeline, with different variable values for each instance. GitLab automatically generates a separate job for every combination in the matrix.

### Why and When to Use `parallel:matrix`

Use `parallel:matrix` when you want to execute the **exact same script and setup** across multiple variations, such as:

* **Multiple runtime or language versions:** Testing an application against Node.js 18, 20, and 22, or Python 3.11 and 3.12.
* **Multiple operating systems or architectures:** Building binaries for `linux/amd64`, `linux/arm64`, and `darwin/amd64`.
* **Multiple environments or targets:** Deploying or running smoke tests across different regions, stacks, or microservices (`PROVIDER`/`STACK` combinations).


### Syntax and Example

Define `parallel:matrix` inside a job as a list of variable maps. Each variable accepts a **single value** or a **list of values**.

{{< details title="show solution" mode-switcher="normalexpertmode" >}}

{{% readAndHighlight file="/manifests/13.0/.gitlab-ci.yml" code="true" lang="yaml" highlight="hl_lines=62-72" %}}

{{< /details >}}

GitLab expands this into **6 parallel jobs** in the `test` stage, automatically named using the variable values:

* `test_app: [18, alpine]`
* `test_app: [18, bookworm]`
* `test_app: [20, alpine]`
* `test_app: [20, bookworm]`
* `test_app: [22, alpine]`
* `test_app: [22, bookworm]`

#### Multiple Matrix Entries (Avoiding Unwanted Combinations)

If you want to exclude invalid combinations, split the matrix into **multiple list items** instead of putting everything into one block:

{{< details title="show solution" mode-switcher="normalexpertmode" >}}

{{% readAndHighlight file="/manifests/13.0/.gitlab-ci.yml" code="true" lang="yaml" highlight="hl_lines=74-83" %}}

{{< /details >}}

This creates **5 jobs** instead of 10—`aws` only runs with its own stacks, and `gcp` only runs with its own.

### `parallel:matrix` vs. Separate Jobs / Templates in the Same Stage

Putting multiple jobs in the **same stage** (either written separately or reusing a hidden template with `extends`) makes them run in parallel too—just like `parallel:matrix`. The key difference is **how much the jobs differ** and how cleanly you maintain them.

| Aspect| `parallel:matrix`| Separate Jobs / `extends` in the Same Stage|
| --- | --- | --- |
| **Execution**| Runs all generated jobs in parallel in the same stage            | Runs all defined jobs in parallel in the same stage                           |
| **YAML Size & Maintenance**| Very compact—one job definition generates all combinations       | Grows quickly as every combination needs its own job name                     |
| **Job Logic / Scripts**    | Identical script, image structure, and rules (only variables change) | Each job can override `script`, `image`, `rules`, `artifacts`, or `tags`   |
| **Job Naming**| Auto-generated (`job_name: [val1, val2]`)                        | Fully custom, human-readable job names                                        |
| **Downstream References**  | Must reference the whole matrix or exact generated name in `needs:` | Easy to target individual jobs with `needs:` or `dependencies:`             |
| **Best For**| Testing/building across versions, OSs, or uniform targets        | Jobs that share a stage or base template but need distinct steps or conditions |

*Rule of thumb:*

* Use **`parallel:matrix`** when the job logic is identical and only **variables** change.
* Use **separate jobs with `extends` (or a YAML anchor)** in the same stage when jobs need different scripts, custom `rules`, different `artifacts`, or individual `needs:` relationships.

### Advantages of `parallel:matrix`

* **DRY (Don't Repeat Yourself):** Eliminates copy-pasted job definitions for version or platform testing.
* **Faster feedback:** All combinations run simultaneously (as long as enough runners are available).
* **Easy to scale:** Adding a new version or target is a one-word change in the array.
* **Cleaner pipelines:** Grouped visually in the GitLab pipeline UI under the parent job name.

### Important Notes (Don't Miss These)

* **Maximum job limit:** GitLab allows up to **200** parallel job instances per matrix job by default (exact limit may vary by instance configuration). Keep combinations focused so you do not overload your runners.
* **Job name length and `needs:`:** When referencing a specific matrix job from a later stage using `needs:parallel:matrix`, you must match the exact variable names and values. Keep variable values short and readable.
* **Artifact collisions:** Every parallel instance uploads its own artifacts. If you pass artifacts to a later job, make sure artifact paths or filenames include the matrix variables (for example, `build-$OS-$ARCH.tar.gz`) so they do not overwrite each other.
* **Not for unique job logic:** Do not force `parallel:matrix` with long `if/else` chains inside `script:` just to avoid writing two jobs—use `extends` in the same stage instead.
* **Works with `rules`:** You can combine `parallel:matrix` with `rules:` and `variables:`, and even reference matrix variables inside `image:`, `tags:`, or `cache:key` (for example, `key: "$NODE_VERSION-npm"`).
* **Combine with `CI_NODE_INDEX` / `CI_NODE_TOTAL`:** If you simply want to split one large test suite into `N` identical chunks without custom variable combinations, use `parallel: 4` (numeric) instead of `parallel:matrix`.
