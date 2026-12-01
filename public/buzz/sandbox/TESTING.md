# Buzz Custom Question Sandbox: Test Matrix

Record every run. Leave a cell blank until you have actually tested it.

**Result codes:** `PASS`, `FAIL`, `PARTIAL`, `N/P` (not possible yet; say why), `—` (not run)
**Evidence:** `OBS` (seen directly in Buzz), `EXP` (from a sandbox JSON export, attach the file name), `INF` (inferred; say from what)

Keep exports and screenshots free of student data. Use a test student account.

## Run log

| Run | Date | Tester | Buzz role(s) | Browser / OS | Sandbox version | Question definition variant | Notes |
|---|---|---|---|---|---|---|---|
| 1 | | | | | 0.1.0 | README example, with `a.` line | |
| 2 | | | | | 0.1.0 | without `a.` line | |

## Test 0: Protocol observation (run first)

Steps are in [README.md](README.md#testing-procedure-summary).

| Observation | Value |
|---|---|
| Any browser request to `print.mycode.run`? (yes/no) | |
| Request type (document / xhr / fetch / other) | |
| HTTP method and status | |
| Query string preserved as written in `Custom:`? | |
| What Buzz rendered (sandbox / raw text / error / blank) | |
| Exact Buzz error text, if any | |
| Buzz console output with `logCustomMessages = true` | |
| Sandbox "Hosting mode" | |
| Sandbox "Ancestor origins" | |
| Sandbox "frameElement" / sandboxed opaque origin | |
| Sandbox "CQ API" | |
| Sandbox "Non-standard globals" | |
| Messages received in the first 10 s (count, origin, keys) | |
| Iframe size Buzz gives the question (Viewport row) | |
| **Conclusion: H1 / H2 / H3 / H4 / H5** (see PROTOCOL.md §4) | |

## Integration tests

| # | Test | Procedure | Expected if the protocol works | Result | Evidence | Notes |
|---|---|---|---|---|---|---|
| 1 | Buzz loads the application | Preview the assessment as instructor, then open it as a test student. | Sandbox renders. `init: ready`. | | | |
| 2 | Custom configuration reaches the app | Compare Environment → *URL parameter names*, *Safe parameter values* and *Question configuration* with the definition. Check whether `MaxImages`/`Mode` from the `a.` line appear anywhere (messages, CQ info, globals). | `instance`, `mode`, `maxImages` visible. Note whether the `a.` line arrives by any channel. | | | |
| 3 | App can communicate with Buzz | Watch *messages received*. Press **Send ResetIdle** with `logCustomMessages` on in the top window. Check for a `CQ` API. | Some two-way channel identified, or recorded as absent. | | | |
| 4 | Short text response saves | Enter `Hello from Buzz! <run#>`, **Prepare**, **Submit** (if enabled), then use Buzz's own Save. Note the SHA-256. | Submit enabled (non-simulated adapter). No errors. | | | |
| 5 | Survives question navigation | Go to another question and back. **Load restored response.** | Restored SHA-256 = prepared SHA-256. | | | |
| 6 | Survives closing and reopening | Save & exit the assessment, close the tab, reopen. **Load restored response.** | Same SHA-256. | | | |
| 7 | Survives switching browser/computer | Reopen the in-progress attempt in a different browser or device. | Same SHA-256. | | | |
| 8 | Two instances keep independent state | Different text in instance 1 and instance 2. Reload both. | Each restores its own text and SHA-256. Badge shows the correct instance. | | | |
| 9 | Progressively larger payloads | See the capacity table below. | Largest size that saves without error is recorded. | | | |
| 10 | Restored checksums match | **Compare restored response with payloads** after each size. | `✓ sha match`, or a diagnosis (truncated / line endings / entity-encoded). | | | |
| 11 | Assessment with custom questions can be submitted | Submit the attempt as the test student. | Buzz accepts the submission. | | | |
| 12 | Appears in instructor grading queue | Instructor: open the gradebook or grading queue. | Attempt listed. Custom questions flagged for manual grading. | | | |
| 13 | Instructor can view the saved response | Open the student's attempt in grading. Note how the sandbox renders (hosting mode, read-only, restored response). | Response visible, with matching SHA-256. | | | |
| 14 | Student can review the submitted response | As the student, open the submitted attempt in review. | Response visible, matching SHA-256. | | | |
| 15 | Detects and respects read-only review | In tests 13 and 14, check *Editable or read-only* and whether Submit is disabled. | `read-only` detected and Submit disabled. Otherwise record what signal (if any) exists. | | | |
| 16 | Cannot access other responses | In an assessment with an Essay question plus both sandbox instances, check messages, the CQ info and globals for any other question's answer. | No other question's data visible. Record anything that leaks. | | | |

## Payload capacity

Only possible once a real submission path exists (Test 4 PASS). Use the same seed on every device. The seed defaults to `instance-<n>`. Run the **safe** charset first, then repeat any passing sizes with **stress** characters.

| Requested | Bytes | SHA-256 (first 16) | Charset | Submit result | Buzz error / message | Restored bytes | Restored SHA match | Diagnosis | Time to save (s) |
|---|---|---|---|---|---|---|---|---|---|
| 1 KiB | 1024 | | safe | | | | | | |
| 4 KiB | 4096 | | safe | | | | | | |
| 16 KiB | 16384 | | safe | | | | | | |
| 32 KiB | 32768 | | safe | | | | | | |
| 64 KiB | 65536 | | safe | | | | | | |
| 128 KiB | 131072 | | safe | | | | | | |
| 256 KiB | 262144 | | safe | | | | | | |
| 512 KiB | 524288 | | safe | | | | | | |
| 1 MiB | 1048576 | | safe | | | | | | |
| 2 MiB | 2097152 | | safe | | | | | | |
| 1 KiB | 1024 | | stress | | | | | | |
| 64 KiB | 65536 | | stress | | | | | | |

**Reference checksums** (sandbox v0.1.0, seed `instance-1`, safe charset; these should be reproducible on any device):

| Requested | SHA-256 prefix |
|---|---|
| 1 KiB | `e70355685ac1…` |
| 4 KiB | `14274da1d896…` |
| 16 KiB | `d7de4fc055a1…` |
| 32 KiB | `fbd1906cd028…` |
| 64 KiB | `e68294f0632e…` |
| 128 KiB | `2bf0428e8e01…` |
| 256 KiB | `e94a6dfda251…` |
| 512 KiB | `638c1c28331b…` |
| 1 MiB | `1ecabc3d0f9c…` |
| 2 MiB | `7a745654b6fa…` |

For reference when sizing the screenshot component: a typical 1–2 MB PNG code screenshot becomes about 1.4–2.7 MB as a base64 data URL. Four PPR sections at that size would need several MiB per assessment.

## Milestones

| Milestone | Criterion | Status | Date |
|---|---|---|---|
| 1 | Sandbox loads in a Buzz assessment and Test 0 identifies the loading model | | |
| 2 | Short text response saves and restores through Buzz (Tests 4–6) | | |
| 3 | Reliable payload capacity known, and instructor can retrieve responses (Tests 9–13) | | |
