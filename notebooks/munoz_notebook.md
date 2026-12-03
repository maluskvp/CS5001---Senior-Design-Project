<div align="center">

# Design Notebook for Sophia Munoz

Web-Based Interactive Model Visualizer · 3D Model Viewer owner

Abby Kraft · Veronica Malusky · Jake Martin · Sophia Munoz

Last updated 2026-12-02
</div>

---

## Work Entry Table

| Week | What Worked on | Decisions Made | Hours it Took | What Was Blocking You |
|---|---|---|---|---|
| 1 · *reconstructed* | Course overview and formed the team. | Joined a team with Abby, Veronica, and Jake. | 1 | No project topic or advisor yet. |
| 2 · *reconstructed* | Wrote my professional biography. | Created basic template for bios. | 3 | Waiting on teammates' bios to assemble the description. |
| 3 · *reconstructed* | Added team members, team name, and project topic to the project description. Restructured the repository (moved bios into `bios/`) and rewrote the README. Met Professor Seward (9/11) and Professor Tang (9/15). | Team name AVJS. | 3 | Choosing between two advisors' projects. |
| 4 · *reconstructed* | Team decision meeting (9/17). Toured Professor Tang's lab at Digital Futures (9/22). Constraints essay. | Chose Professor Tang as advisor and his project. | 5 | Project scope still broad ("volumetric data"). |
| 5 · *reconstructed* | Revised the project topic to an AI-assisted WebGL visualization tool. Contributed to User_Stories.md, including US-02 (mechanical engineer) and use case UC-01. | Four components with one owner each. I own the 3D Model Viewer. | 7 | Unclear how one uploaded image would produce separate layers. |
| 6 · *reconstructed* | D0 High-Level Design: block diagram, component table, interfaces, data flow. | A pipeline for generation, and a layered client-side viewer. GLB as the model format. | 6 | No rendering library chosen yet. |
| 7 · *reconstructed* | D1 Detailed Design: data model, core algorithms, API, technology choices. Advisor meeting (10/13). | Render on the client (no GPU servers). PostgreSQL with GLB files stored by URL. | 5 | Figuring out data model through team meetings. |
| 8 · *reconstructed* | D2 Detailed Design and peer design review: viewer state machine, interface, and edge cases EC-V-01 to EC-V-09; cleaned up formatting across all Markdown files. | Viewer interface `loadModel`/`setLayerVisibility`/`resetCamera`/`getDescription`/`dispose` with named error codes; 15 s load timeout; reject models over 50 MB or 2,000,000 triangles. | 8 | Layer generation still undefined in the other components. |
| 9 · *reconstructed* | Contributed to Tasklist.md and wrote the viewer tasks T16–T20. | T16 chooses the rendering library (three.js the leading candidate), viewer work technically starts in November. | 3 | Needed everyone's tasks before building the timeline. |
| 10 · *reconstructed* | Contributed to Milestones, timeline, effort matrix, and WBS. Requirements Document and Technical Specification. second peer review. advisor meeting on file and model types (10/29). | REQ-01–11, NFR-01–07, CON-01–03 with MoSCoW. Flagged REQ-07 (GLB import) as orphaned in the traceability matrix. | 9 | Open questions Q-02 to Q-04 on volumetric files. |
| 11 · *reconstructed* | Test and Validation Plan: wrote viewer test cases TC-060 to TC-088 and the measurable success criteria. advisor meeting (11/10) with slides on Gaussian splatting. | Measure load time with the viewer's `loadMs` value on a 25 Mbps throttled connection. usability target of 5 of 6 users toggling a layer in 30 s. | 6 | None |
| 12 · *reconstructed* | Ethics and Responsible-Use Statement. presentation draft. first rehearsal. | Use only CC0 or CC-BY sample models. attribute three.js, GLTFLoader, and Spark. | 3 | First run was over the 10-minute limit. |
| 13 · *reconstructed* | Advisor feedback record. revised the run sheet. final rehearsal (11/19). presented slides. | | 3 | None |
| 14 · *reconstructed* | Wrote my notebook, my team and self assessment, and the ABET teamwork survey. | | 2 | Traceability matrix still needs test case IDs. |

**Total hours** = 64 hours

## Summary

This semester I owned the 3D Model Viewer and kept the team's repository up to date, committing most of the weekly deliverables from the project description through the presentation. My largest design contribution was the viewer interface in D2: named error codes and fixed limits that turned directly into measurable requirements and 29 test cases. The biggest open risk I carry into the spring is how a single image becomes separate layers, which now depends on whether we adopt Gaussian splatting (update: will be used). I plan to test a segmentation method on a generated model during T17 in January.