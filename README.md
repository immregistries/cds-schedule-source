# CDS Schedule Source

> **Status:** Working draft for community discussion. This is not a published
> standard, an HL7 ballot, or a final decision.

Immunization CDS engines forecast against a published schedule, historically
ACIP's in the United States, and increasingly against others: professional
societies, jurisdictions, or other countries' advisory groups. Systems that
receive a forecast need to know which schedule it follows. Today HL7 v2 has one
code for this (`VXC16`, ACIP, in LOINC 59779-9), published through PHIN VADS,
which is being sunset. This topic collects the list of schedule authority codes,
how to send them in HL7 v2 and FHIR, interim guidance, and who maintains them.

This repository is the Topic Reference for
[CDS Schedule Source, InteropHub topic 25](https://informatics.immregistries.org/hub/es/topic/25). It records where
the topic currently stands: its definitions, principles, diagrams, working
decisions, and open questions.

## Start here

1. Read the [Topic Reference](https://immregistries.github.io/cds-schedule-source/latest/), where you can also leave
   comments, or the [GitHub reading copy](CoreDocument.md), or browse the
   [canonical source sections](content/README.md).
2. See the [working decisions and open questions](content/90-working-decisions.md).
3. Read [how to contribute](CONTRIBUTING.md).

## What belongs here, and what does not

This project covers identifying the schedule authority behind a CDS
evaluation or forecast in immunization messages. What a Schedule Authority is
belongs to [Immunization CDS, topic 1](https://immregistries.github.io/immunization-cds/latest/);
general CDS response content to topic 53; general LOINC usage in OBX to topic
65. See [Scope](content/00-scope.md).

## Community coordination

The community works on this topic through InteropHub:
[CDS Schedule Source, topic 25](https://informatics.immregistries.org/hub/es/topic/25). Meetings, agendas, and
discussion notes are tracked there.

## Build

Initialize the shared templates after cloning:

```powershell
git submodule update --init
```

Build the reading copy, Word and HTML review copies, and the web guide in
`output/`:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Validate source and generated files:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\validate.ps1
```

Pushing to `main` publishes the guide at https://immregistries.github.io/cds-schedule-source/main/. Pushing a release
tag such as `v0.1.0` publishes it at that version and at
https://immregistries.github.io/cds-schedule-source/latest/.

After each deploy, the workflow saves the guide's build manifest in InteropHub
with the `INTEROPHUB_TOKEN` repository secret, a personal access token with
`topics:write`. A guide is not published until its manifest is saved, so the
workflow fails without the secret.

To create the token and set up as an author, see InteropHub's
[help page for authors](https://informatics.immregistries.org/hub/help/topic-reference-authors). Check the
token with
`python process/tools/publish_guide_to_hub.py --check-token --hub https://informatics.immregistries.org/hub`.
Choose how InteropHub shows each release, such as making it the Current
version with comments limited to it, on the topic's guide settings page or
with `publish_guide_to_hub.py --settings-only --hub https://informatics.immregistries.org/hub --label v0.1.0
--display current --comment-mode release`. `AGENTS.md` lists the steps an
AI agent may take and those it must leave to the author.

## Repository structure

```text
content/            canonical Markdown for the core document
products/           derived products, including the web guide
review/             review inputs awaiting adjudication
sources/            list of source material and how it is used
process/            submodule: shared public templates and tools
output/             generated files; not committed
CDSScheduleSource.qmd    assembly authority for section order
CoreDocument.md     generated single-file reading copy
guide.json          web guide settings
```
