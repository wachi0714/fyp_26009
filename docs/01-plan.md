# 01. Detailed Work Plan & Deliverables

**28 December 2026 – 11 January 2027 · Confirmed Case A · Micron, NVIDIA and AWS**

The team will build a prototype that traces a potential supply disruption from two source documents to a cited business analysis. This is the execution plan for the remaining work. The PM assignments below reflect the latest division of work and supersede earlier role descriptions for this sprint.

| Milestone  | What the team should be able to show                                            |
| ---------- | ------------------------------------------------------------------------------- |
| 5 January  | Run both documents through one integrated workflow and retrieve a cited answer. |
| 8 January  | Reproduce the prototype, record test results and identify remaining gaps.       |
| 11 January | Demonstrate the analysis and explain how the evidence limits the conclusion.    |

## Scope and shared inputs

> If Micron experiences a major production disruption, how could this affect Amazon’s AWS business?

Treat the disruption as hypothetical. Use **9 September 2024** as the analysis date. Give the system only the question and date, so it must discover the intermediate products.

- [Micron announcement, 26 February 2024](https://investors.micron.com/news/press-release/2024/Micron-Commences-Volume-Production-of-Industry-Leading-HBM3E-Solution-to-Accelerate-the-Growth-of-AI-02-26-2024/default.aspx) — Use the opening paragraph on memory production and planned GPU use.
- [AWS announcement, 9 September 2024](https://aws.amazon.com/blogs/machine-learning/amazon-ec2-p5e-instances-are-generally-available/) — Use the launch announcement, the GPU comparison and the preview of the upcoming instance.

Use [03 · Case A](03-cases.md) for the investor scenario and [04 · Technical Specification](04-spec.md) for the initial schema and seven proposed relationships. PM-1 checks these against the original passages. PM-2 maintains the shared entity list and agreed definitions.

## Stage 1 · Individual development | 28–30 December

| Owner                          | Work content                                                                                                                                                                                                     | Confirmation criteria                                                                                                               |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| PM-1 · Data and evaluation     | Manually label the relevant relationships in both documents. Record subject, relationship type, object, status, date when stated, and the supporting passage.                                                    | PM-2 can compare each label with an independent LLM extraction and locate the original wording for every disagreement.              |
| PM-2 · Product and research    | Prepare company and product IDs and an alias table covering alternative names. Confirm the schema with both developers. Run an independent LLM extraction and reconcile differences with PM-1 using the sources. | A and B use the same IDs. P5, P5e and P5en remain distinct, as do H100 and H200. PM-1 and PM-2 record unresolved labels separately. |
| Developer A · Ingestion        | Parse the selected passages, generate stable IDs, extract relationships with an LLM and write them to Neo4j.                                                                                                     | Both documents produce queryable records with source links. Repeating the import preserves record counts.                           |
| Developer B · Retrieval and QA | Use AI to build a temporary Neo4j graph from both documents under the agreed schema. Develop entity matching, traversal, date filtering and cited answers.                                                       | The development question returns a path and supporting passages without the user supplying a GPU or instance name.                  |

**First handoff.** Share one reviewed relationship and its passage ID as soon as it is ready. Keep PM-2’s extraction, B’s temporary graph and A’s pipeline output separate from the human-reviewed labels.

## Stage 2 · Combine the workflows | 31 December – 5 January

**Shared developer milestone.** A and B run one uninterrupted workflow from the saved documents to the answer. Prioritise the connection between ingestion and retrieval. The comparison with the manually labelled graph starts in Stage 3.

| Owner       | Work content                                                                                                                                                       | Confirmation criteria                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| PM-1        | Compare A’s extracted relationships with the reviewed labels. Flag missing or incorrect links that could break the development question.                           | Each discrepancy includes the source passage, expected relationship and observed output. The developers can identify which issues block integration. |
| PM-2        | Prepare the development answer key and two investor follow-ups. Record the required facts, acceptable inferences and claims that lack evidence.                    | A reviewer can assess the answer without matching its wording to a script.                                                                           |
| Developer A | Pair with B to connect the ingestion output to the database B queries. Resolve mismatches in IDs, relationship direction, statuses and passage references.         | A can load a clean database from the two saved documents. B can immediately read the resulting relationships and source text.                        |
| Developer B | Point the existing retrieval and QA workflow at A’s database. Run the development question with A and trace any missing path or citation back to the failing step. | The answer uses A’s automatically extracted data. Both developers can trace its citations to the original passages without manual graph edits.       |

**Joint check on 5 January**

- [ ] A starts with an empty test database and processes both documents.
- [ ] B submits the question and cutoff date against that same database.
- [ ] Together they verify a cross-document path, open both citations and save the commands and output for the next run.
- [ ] If a step fails, record the first failing step, owner and next fix. Mark integration complete once the full run succeeds.

## Stage 3 · Refinement | 6 January

| Owner       | Work content                                                                                                                                                                          | Confirmation criteria                                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PM-1        | Agree on the matching rule for a correct relationship. Count correct, extra and missed relationships in the labelled passages.                                                        | Report counts, precision, recall and F1 for the reviewed scope. List ambiguous cases separately and show one example of each observed error type.                   |
| PM-2        | Review the integrated answer against the key and draft the presentation outline.                                                                                                      | The scoring sheet covers the conclusion, path, dates, citations and uncertainty. Each failed check has a documented reason.                                         |
| Developer A | Load reviewed labels and automatic extractions into separate clean test graphs using the same schema. Compare pre-import records with stored data and fix extraction or write errors. | Both graphs are reproducible. PM-1 can compare before-and-after results for the same inputs.                                                                        |
| Developer B | Run the same query on both graphs. Use the reviewed graph to debug retrieval, then check answer generation and citations.                                                             | The query distinguishes planned use from confirmed availability. Removing the memory-to-GPU evidence in a test copy causes the answer to identify the missing link. |

**How to locate errors.** If the reviewed graph contains the right facts but the returned path is wrong, B checks retrieval. If the path is right but the conclusion is wrong, B checks answer generation. If only the automatic graph fails, A compares extraction and import records before changing the pipeline.

## Stage 4 · Evaluation and prototype acceptance | 7–8 January

| Owner       | Work content                                                                                         | Confirmation criteria                                                                   |
| ----------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| PM-1        | Freeze the reviewed labels and consolidate extraction results and examples.                          | Every reported count can be traced to a reviewed passage and a saved run.               |
| PM-2        | Record first-run answers for the checks below and review the findings with the team.                 | Each check has an expected result, observed output, pass/fail decision and explanation. |
| Developer A | Document how to rebuild the graph from the saved files and record the exact input and code versions. | A teammate can reproduce the import in a clean test database.                           |
| Developer B | Prepare the live query workflow and verify that every citation opens the correct passage.            | A teammate can run the questions, change the cutoff and reproduce the cited analysis.   |

### Acceptance checks

| Input                                               | What a passing answer should show                                                                                                                                          |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Development question                                | Connect Micron’s planned HBM3E use in H200 to AWS. Explain possible P5e expansion and P5en launch risks **if** the disruption constrains H200 supply. Cite both documents. |
| Would all AWS services be equally affected?         | Distinguish P5’s H100 from P5e’s H200. Explain why this path gives insufficient evidence to generalise across AWS.                                                         |
| Can we estimate the financial impact on Amazon?     | Identify missing inputs such as supply share, inventory, disruption duration and replacement costs. Avoid inventing a loss estimate.                                       |
| Repeat the original question as of 8 September 2024 | Exclude the AWS announcement dated 9 September. Explain why the selected evidence cannot yet establish the AWS link.                                                       |

These are functional checks on known documents. Report the outcomes individually. If automatic extraction remains unreliable, label the reviewed-graph demo clearly and report the automatic pipeline’s results separately.

## Stage 5 · Presentation preparation | 9–10 January

| Owner       | Work content                                                                                                    | Confirmation criteria                                                                    |
| ----------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| PM-1        | Prepare the dataset, labelling method, evaluation results and error analysis.                                   | Each result links to a saved run. One example shows how the team diagnosed an error.     |
| PM-2        | Assemble the motivation, research question, progress, limitations and next steps. Coordinate a timed rehearsal. | All four speakers complete a full rehearsal and agree on which claims the demo supports. |
| Developer A | Show one source passage, the extracted relationship and its Neo4j representation.                               | The audience can follow the record from the document to the graph.                       |
| Developer B | Rehearse the original question and the date change. Record a backup demonstration.                              | Both the live workflow and backup show the evidence and explain why the answer changes.  |

**11 January · Technical presentation.** PM-2 introduces the investor question. A shows how a relationship enters the graph. B demonstrates the analysis and date change. PM-1 closes with measured results, remaining errors and the next evaluation.

## Ongoing responsibilities

- **PM-1** maintains the labelled dataset and checks whether new sources provide enough evidence for evaluation.
- **PM-2** leads user research, use case selection and the next product proposal using [02 · Product Thinking & Handover](02-product.md).
- **Developer A** owns extraction quality, the graph model and repeatable imports.
- **Developer B** owns retrieval, temporal reasoning and evidence-backed answers.
