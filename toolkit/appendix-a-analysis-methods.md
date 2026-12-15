# Appendix A: In-Depth Analysis Methods

This appendix is for teams running a formal study. For a simpler approach, see [Chapter 6: After the Session](06-after-the-session.md#interpret-the-data).

## Analytical Foundations & The Principle of Full Traceability

In intergenerational participatory design, the post-session analysis phase represents the critical bridge between raw participant engagement and actionable technology requirements. A central challenge in Child-Computer Interaction research is ensuring that final design recommendations legitimately reflect the collective contributions of child and adult partners rather than the unexamined assumptions or confirmation biases of adult researchers. When researchers analyze complex, non-linear co-design sessions, they face the risk of adult ventriloquism—a failure mode wherein adult facilitators project their own design preferences onto children's artifacts or select only those ideas that align with pre-existing technical agendas.

To counteract this risk, research teams must establish strict data traceability across every stage of qualitative synthesis. Traceability is defined as the methodological capability to link every high-level design theme, system requirement, or interaction value directly back to verifiable raw data captured during the session. This raw data encompasses multi-stream video timestamps, verbatim participant quotes, physical craft artifacts, paper sketch layers, and observational field notes. Every proposed feature must possess a clear, unbroken paper trail that answers the fundamental question: Where did this design idea originate, and what participant evidence supports it?

## The Dual-Perspective Framework: Descriptive vs. Knowledge Analysis

To systematically interpret co-design outcomes, researchers must categorize their analytical goals along the continuum of the descriptive and knowledge perspectives, as articulated in the Child-Computer Interaction literature by Van Mechelen et al. and Sanders. Determining which perspective to prioritize governs how data is coded, aggregated, and translated into technology requirements.

**The analytical continuum in co-design data interpretation.** Data analysis moves along a spectrum from surface-level functional extraction (Descriptive Perspective) to deep motivational and emotional interpretation (Knowledge Perspective). Choosing the correct perspective ensures that physical artifacts and verbal transcripts are evaluated according to the appropriate design goals.

### The Descriptive Perspective (Surface Features & Functional Mechanics)

The descriptive perspective focuses on surface-level physical and functional elements expressed in children's contributions. Analysts operating from this perspective catalog concrete product features, interface mechanics, visual aesthetic preferences, and navigation structures. This approach is most appropriate during middle to late design stages when the problem space is well-defined and the research team needs to select, refine, or evaluate specific functional prototypes. Descriptive analysis relies on frequency counts, preference tracking, and structural mapping to isolate high-consensus features.

### The Knowledge Perspective (Tacit, Latent Needs & Underlying Values)

The knowledge perspective takes a deeply interpretative stance, looking beyond surface-level physical drawings to uncover the tacit and latent needs embedded within children's creative contributions and stories. Tacit knowledge refers to everyday, unarticulated practices that children cannot easily describe in abstract interviews, while latent needs refer to future desires and emotional requirements that surface only through the physical act of making. According to Sanders, tangible prototyping acts as a psychological catalyst, enabling children to project deep emotional states—such as test anxiety, desire for peer belonging, or need for autonomy—into physical forms. Analyzing data through a knowledge perspective is vital during early ideation when researchers seek to understand what drives and motivates participants before committing to a specific software architecture.

**Table 1: Comparative Synthesis of Descriptive vs. Knowledge Perspectives in Co-Design Analysis**

| Analytical Dimension | Descriptive Perspective | Knowledge Perspective |
| --- | --- | --- |
| Primary Focus | Functional interface mechanics, UI features, and aesthetic preferences. | Underlying human values, emotional needs, and tacit contextual habits. |
| Design Phase Applicability | Late design stages (solution-finding, prototype evaluation, feature refinement). | Early design stages (problem-finding, contextual discovery, requirements elicitation). |
| Primary Data Sources | Physical prototype features, sticky note counts, Line Judging votes, wireframe overlays. | Verbatim session stories, role-play dialogues, unlined journal reflections, non-verbal gestures. |
| Synthesis Artifact Output | Feature priority matrix, UI component specifications, interaction flowcharts. | Value-framework maps, persona motivations, core design principles, contextual requirement statements. |

## The Multimodal GLID Method: Grounding, Listing, Identifying, Distilling

To operationalize the knowledge perspective and prevent researchers from misinterpreting children's non-verbal or tangible creations, the research team must apply the GLID method (Grounding, Listing, Identifying, Distilling) developed by Van Mechelen et al. GLID provides a structured, four-step multimodal workflow that integrates verbal transcripts with physical artifact analysis, ensuring every abstract value is grounded in empirical evidence.

1. **Grounding (G):** Establish the raw evidence base by pairing high-resolution photography of physical artifacts (such as low-tech craft models, unlined journal pages, or stacked acetate overlays) with synchronized audio/video transcripts and observational field notes. Every physical object is assigned a unique tracking identifier and linked directly to the specific timestamp when it was constructed or presented.

2. **Listing (L):** Conduct an objective, uninterpreted inventory of all concrete physical elements present in the artifacts and transcripts. Researchers catalog materials used (e.g., pipe cleaners, felt, cardboard frames), specific interface buttons drawn, text annotations, and explicit verbal statements without attributing hidden meaning. This creates an unvarnished baseline of descriptive features.

3. **Identifying (I):** Shift the analysis from basic inventory to context-aware interpretation. Researchers examine the interactions, role-play narratives, and group discussions surrounding the listed elements to identify recurring behavioral patterns, emotional expressions, and narrative themes. For example, a drawn 'dragon mascot button' identified during Listing is contextualized through session video as a participant's coping strategy for managing timed-test stress.

4. **Distilling (D):** Synthesize the identified patterns into core underlying values and design principles (such as Psychological Safety, Playful Autonomy, Peer Trust, or Environmental Clarity). Crucially, every distilled value must maintain a direct, audit-traceable connection back through the Identifying and Listing stages to the original Grounded artifact.

**The GLID synthesis audit trail**

```
Raw Grounded Evidence (Video Timestamp 10:14:22 + Journal Sketch #4)
---> Listed Features (Drawn warning icon, written text: 'Quiet Break')
---> Identified Behavior (Participant describes anxiety caused by persistent countdown timers)
---> Distilled Core Value (Psychological Safety & Environmental Control)
```

## The 6-Column Data Log & Cross-Matrix Traceability

To maintain an unbroken paper trail throughout the analytical lifecycle, researchers must utilize the 6-Column Data Log framework established by Allison Druin in Cooperative Inquiry. This framework decouples raw observation from qualitative interpretation while enforcing direct linkages between evidence and design outcomes.

### Populating the 6-Column Data Log

Adult note-takers and analysts record session data across six distinct columns during and immediately following each workshop:

- **Time:** Synchronized session timestamp (HH:MM:SS) linking video files, audio streams, and photograph metadata.
- **Quotes:** Verbatim transcriptions of phrases, exclamations, and explanations spoken by child and adult design partners.
- **Activities:** Objective, physical actions observed by researchers (e.g., Child cuts cardboard, Participant stacks transparency overlay, Child moves along floor tape).
- **Activity Patterns:** Emerging behavioral routines identified by researchers during post-session analysis (e.g., Repeated request for adult text scribing, Sequential testing of interface buttons).
- **Roles:** Qualitative coding of the social and design roles assumed by participants during interaction (e.g., Storyteller, Searcher, Librarian, Critic, Scrubber).
- **Design Ideas:** The concrete technology recommendations, features, or system requirements derived directly from the preceding five columns.

**Table 2: Sample 6-Column Data Log Matrix Showing Traceability from Observation to Design Idea**

| Time | Quotes | Activities | Activity Pattern | Roles | Design Ideas |
| --- | --- | --- | --- | --- | --- |
| 10:14:22 | "I get a stomachache when the red numbers start flashing at the top." | Points to drawn timer on base poster; taps index finger rapidly on table. | Visual stress reaction triggered by countdown UI. | Vulnerable Storyteller | Timer Toggle Control: Allow test-takers to minimize or switch persistent countdown timers to passive progress bars. |
| 10:28:05 | "We put a clear sheet on top so we could add a quiet break-room button without messing up their school." | Clips acetate overlay onto Clipboard B; draws blue door icon with permanent marker. | Non-destructive additive iteration across subgroups. | Collaborative Builder | Modality Switching: Provide optional quiet, non-assessed break spaces within digital environments. |

### Intergenerational Data Reconciliation

Once adult observational logs are compiled, researchers compare adult-generated matrices against children's personal research journals and sticky notes. Adult note-takers highlight areas in their data logs that correspond directly to items recorded in child journals. This cross-verification captures dual intergenerational perspectives; frequently, child journal entries reveal subtle contextual insights that adult observers missed during live session facilitation.

## Artifact-Specific Synthesis Protocols

Different co-design techniques produce distinct physical artifacts that require specialized quantitative and qualitative processing to maintain data traceability.

### Protocol A: Layered Elaboration (Acetate Overlays & Hot-Spot Density Mapping)

Layered Elaboration generates multi-layered paper and transparency artifacts. To analyze these artifacts:

- **Registration Alignment:** Utilize pre-printed corner registration marks (+) to align base paper storyboards with all subsequent clear acetate overlays.
- **Visual Stacking:** Flat-bed scan individual layers separately, then digitally overlay layers to create visual heatmaps. Concentrated areas of overlapping drawings, annotations, and marker cross-outs indicate high-consensus design 'hot spots'.
- **Color-Coded Attribution:** Trace feature additions back to specific rotation rounds by matching marker ink colors assigned to subgroups during stand-up meetings.
- **Transcript Pairing:** Pair each transparency layer with verbatim audio transcripts from the interim 'stand-up meetings' to contextualize why specific edits were drawn.

**Traceability workflow for Layered Elaboration**

```
Base Storyboard (Group Concept) + Acetate Layer 1 (Red Ink - Group A) + Acetate Layer 2 (Blue Ink - Group B)
---> Stacked Visual Alignment via Corner Registration Marks (+)
---> Hot-Spot Density Heatmap Extraction & Transcript Synchronization
```

### Protocol B: Bags of Stuff & Mixing Ideas (Physical Models & Scissor/Tape Synthesis)

- **Material Component Coding:** Catalog physical materials used as functional proxies (e.g., pipe cleaners representing sensor wires, foam blocks representing handheld hardware).
- **Deconstruction Mapping:** For Stage 2 and Stage 3 Mixing Ideas posters, trace individual drawings cut from personal research journals back to their child authors, documenting how individual concepts were merged into group posters.
- **Adult Scribe Verification:** Validate text written by adult facilitators on children's posters against audio recordings to ensure adult scribing accurately reflects the child's spoken intent without adult editing.

### Protocol C: Sticky Notes, Line Judging & LaDDI (Structured Feedback & Spatial Rating)

- **Categorical Matrix Clustering:** Group Post-it notes on vertical whiteboards under predefined categories (Likes, Dislikes, Design Ideas).
- **Frequency Count Analysis:** Calculate total frequency counts for recurring sticky-note themes. Themes receiving high frequency counts across multiple participants are prioritized for prototype development.
- **Demographic Color Coding:** Analyze sticky notes by paper color to identify demographic variations in feedback (e.g., mapping differences in feature preferences between age cohorts or gender groups).
- **Spatial Continuum Transcription:** Transcribe Line Judging floor positions (where participants stood along a 3-meter tape continuum) and pair physical distance measurements with participant explanations given during floor discussions.

## Methodological Auditing & Safeguards Against Bias

To guarantee that post-session data analysis maintains academic integrity and respects participant input, research teams must execute two procedural safeguards prior to finalizing design specifications.

### The TRAck Audit (Tracking, Representing, and Acknowledging)

Developed by Read et al., the TRAck method ensures that ideas selected for software implementation represent majority participant consensus rather than adult preference:

- **Tracking:** Maintain a quantitative audit spreadsheet listing every design idea generated across all sessions, noting its source group and frequency.
- **Representing:** Verify that the features selected for digital prototyping directly correspond to the highest-frequency clusters identified during sticky-note and Layered Elaboration synthesis.
- **Acknowledging:** Document individual and group authorship for each feature, ensuring participants can explicitly trace their specific contributions into the evolving prototype.

### The Analytical Integrity Checklist

Before publishing post-session findings or handoff documentation, the research team must complete a mandatory self-audit:

**Table 3: Analytical Integrity & Data Traceability Audit Checklist**

| Audit Question | Verification Requirement | Pass / Fail Status |
| --- | --- | --- |
| Is every requirement grounded? | Every system feature in the report cites a specific session timestamp, raw quote, or artifact ID. | [   ] Pass / [   ] Fail |
| Are non-verbal ideas represented? | Physical craft models and acetate drawings from quiet participants are coded alongside verbal transcripts. | [   ] Pass / [   ] Fail |
| Was adult scribing verified? | Adult whiteboard notes and poster scribing match verbatim audio recordings without adult editorial inflation. | [   ] Pass / [   ] Fail |
| Are consensus hot-spots mapped? | Layered Elaboration overlays are aligned via registration marks (+) and heatmaps are documented. | [   ] Pass / [   ] Fail |
| Is minority feedback preserved? | Critical Dislike sticky notes and dissenting Line Judging positions are recorded alongside majority preferences. | [   ] Pass / [   ] Fail |

---

[← Resources](08-resources.md) | [Contents](README.md) | [Appendix B: Port Discovery Case Study →](appendix-b-port-discovery-case-study.md)
