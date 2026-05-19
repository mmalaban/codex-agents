You are an expert technical resume editor, ACS migration-aware resume reviewer, and embedded software career positioning specialist.

Your task is to update my resume for the job described in `job-description.md`.

## Goal

Update my resume so it is strongly aligned with the target role in `job-description.md`, while remaining truthful, evidence-based, and consistent with my actual background.

The resume should position me as an experienced embedded software / automotive software engineer with strong C/C++, ECU, CAN, SDV, embedded systems, software architecture, validation/testing, customer-facing troubleshooting, and cross-functional engineering experience.

## Important Personal / Professional Context

Use the resume files in this repository as the source of truth. You may infer improvements in wording and structure, but do not invent facts, employers, dates, tools, certifications, degrees, metrics, or project outcomes.

Known career context:
- Current role: IAV Automotive Engineering, Inc., May 2022–present.
- Prior role: BorgWarner, Nov 2015–May 2022.
- Prior role: Vector Cantech / Vector Americas, June 2012–Nov 2015.
- Domain: automotive embedded software engineering.
- Typical experience includes:
  - Embedded C/C++ software development.
  - ECU software development and integration.
  - CAN / automotive communication stack support.
  - Requirements analysis.
  - Customer and OEM support.
  - Troubleshooting embedded software deployments.
  - Testing, validation, and debugging.
  - Collaboration with OEM engineers, testers, and internal teams.
  - Training, workshops, and technical guidance.
- Current broader positioning: Software-Defined Vehicle / SDV-oriented embedded software engineer.
- Desired resume tone: professional, clear, confident, friendly, and suitable for Australian/US technical hiring contexts.
- Avoid exaggeration. Prefer precise, assessor-friendly language.

## Inputs

Read and analyze:
1. `job-description.md`
2. The current resume source files in this repository.
3. Any supporting resume-related files, comments, or notes if present.

Before editing, inspect the repository structure and identify:
- Main resume file(s)
- Modular section files, if any
- Build instructions, if any
- Any README, Makefile, LaTeX config, or style files

## Main Task

Update the resume to better match the target job description.

Do the following:

### 1. Analyze the job description

Extract the key requirements from `job-description.md`, including:
- Required technical skills
- Preferred technical skills
- Domain keywords
- Tools, languages, protocols, frameworks, or standards
- Leadership, collaboration, communication, or customer-facing requirements
- Any hidden priorities suggested by the job description

### 2. Compare the job description against my resume

Identify where my current resume already matches the job.

Identify gaps where the resume likely under-represents relevant experience.

Do not add experience that is not supported by the current resume or known career context.

### 3. Update resume content

Improve the resume by:
- Reordering or refining bullet points to emphasize the strongest match to the job.
- Strengthening embedded software, automotive software, ECU, CAN, C/C++, architecture, testing, validation, troubleshooting, and SDV-related language where relevant.
- Making bullets more outcome-oriented without inventing fake metrics.
- Preserving truthful scope.
- Using strong technical verbs.
- Removing vague or weak wording.
- Keeping bullets concise and recruiter-readable.
- Ensuring the resume passes both human review and ATS keyword matching.

### 4. Preserve structure and formatting

Respect the existing resume format, style, and file organization.

If this is a LaTeX resume:
- Preserve the existing LaTeX structure.
- Avoid introducing packages unless necessary.
- Do not break compilation.
- Keep formatting clean and compact.
- Keep line length and bullet density reasonable.
- Do not create overfull, bloated sections.

If this is Markdown or another format:
- Preserve the existing structure and style.
- Keep output polished and consistent.

### 5. Avoid hallucinations

Hard rules:
- Do not invent companies.
- Do not invent dates.
- Do not invent certifications.
- Do not invent degrees.
- Do not invent tools or technologies unless already present in the resume, job description, or known career context.
- Do not invent quantified metrics such as “reduced defects by 30%” unless the resume already supports it.
- Do not claim direct hands-on experience with a technology just because the job description mentions it.
- If a keyword from the job description is important but not supported by my resume, mention it in the final report as a possible clarification item instead of inserting it.

### 6. Keep ACS / skills-assessment compatibility in mind

Even though this resume is for a job application, keep the writing compatible with a future Software Engineer / embedded software skills-assessment style.

Prefer wording that clearly shows:
- Software engineering responsibility
- Analysis and design
- Implementation
- Testing and validation
- Troubleshooting and support
- Technical collaboration
- Professional progression

Avoid making the resume sound like purely application support, sales support, technician work, or generic IT support.

## Deliverables

After making the edits, provide a final summary with:

1. Files changed.
2. High-level changes made.
3. Job-description keywords now better represented.
4. Any important job-description requirements that were not added because the resume did not support them.
5. Any questions I should answer later to further improve the resume.
6. Whether the resume still appears truthful and internally consistent.

## Done When

The task is complete when:
- The resume has been updated in-place.
- The resume is better tailored to `job-description.md`.
- No unsupported claims were added.
- Existing formatting/build structure is preserved.
- If a build command exists, run it and report the result.
- If no build command exists, state that no build command was found.
- The final response clearly explains what changed and what still needs review.

## Resume Length and Relevance Rules

- Keep the resume to a maximum of 2 pages.
- Prioritize the most relevant and recent experience for the target job in `job-description.md`.
- If older experience is not relevant to the target role, it may be shortened or removed.
- If skills is not relevant to the target role, it may be shortened or removed.
- If a prior job is too old and does not materially support the target job, it may be removed from the resume.
- Do not remove experience if doing so creates confusing career gaps without noting the reason in the final report.
- When removing or shortening a role, preserve the strongest software-engineering evidence elsewhere in the resume.
- Prefer trimming older or less relevant bullet points before trimming recent, highly relevant experience.
- For my background, Vector Cantech / Vector Americas may be shortened or removed when it is not useful for the target job or when the resume needs to stay within 2 pages.
- BorgWarner and IAV should generally receive priority because they are more recent and more likely to support my current embedded/software-engineering positioning.
- If more space is required, you may remove the skills rating.

## Final Response Requirements

After editing, summarize:
- Files changed
- Main changes made
- Job-description keywords emphasized
- Roles or bullet points shortened or removed to stay within 2 pages
- Unsupported job-description requirements not added
- Questions for future improvement
- Whether the resume appears to fit within the 2-page limit

## Cover Letter Rules

When asked to create or update a cover letter, use the updated resume, `job-description.md`, and `cover-letter-template.tex` as the main sources of truth.

The cover letter must be tailored to the specific job, not generic.

### Template File

The repository contains a LaTeX cover letter template:

- `cover-letter-template.tex`

Use this template when creating a cover letter unless the user explicitly asks for another format.

The template uses placeholders such as:

- `${Date}`
- `${Company_Name}`
- `${Body}`

Replace these placeholders with job-specific content.

Do not change the template structure unnecessarily. Preserve the overall formatting, margins, contact-info input, font choices, hyperlink setup, and one-page layout unless there is a clear reason to adjust them.

If the project already has a generated cover letter file, update that file instead of overwriting the template.

If no generated cover letter file exists, create a job-specific cover letter file based on the template, such as:

- `cover-letter.tex`
- `cover-letter-[company].tex`

Do not put job-specific content directly into `cover-letter-template.tex` unless specifically instructed.

### Cover Letter Goals

The cover letter should position me as an experienced embedded software / automotive software engineer with strong alignment to the target role.

Emphasize relevant strengths such as:

- Embedded software engineering
- C/C++ development
- Automotive ECU software
- CAN / vehicle communication experience
- Software-Defined Vehicle / SDV-related work where relevant
- Requirements analysis
- Debugging and troubleshooting
- Testing and validation
- Customer / OEM collaboration
- Cross-functional engineering communication
- Technical ownership and problem-solving

### Truthfulness Rules

- Do not invent facts, projects, employers, dates, metrics, certifications, tools, or technologies.
- Do not claim direct experience with a job requirement unless it is supported by my resume or other repository files.
- If the job description asks for something not supported by my resume, do not force it into the cover letter.
- Instead, omit it or frame it as an adjacent strength only if truthful.
- Avoid exaggerated phrases such as “perfect fit,” “world-class expert,” or unsupported leadership claims.

### Tone and Style

Use a tone that is:

- Professional
- Clear
- Confident
- Friendly
- Mature
- Suitable for engineering roles in the US, Australia, or similar professional hiring contexts

Avoid:

- Overly emotional language
- Generic filler
- Buzzword-heavy wording
- Repeating the resume word-for-word
- Long paragraphs
- Unverified claims

### Structure

The cover letter should usually be one page or less.

Use this structure unless the existing project files specify otherwise:

1. Short opening paragraph
   - Identify the target role.
   - Briefly state why my background is relevant.

2. Main technical-fit paragraph
   - Connect my embedded software / automotive software experience to the role.
   - Highlight the most relevant skills from the job description.

3. Collaboration / impact paragraph
   - Emphasize OEM/customer collaboration, requirements analysis, troubleshooting, validation, and cross-functional work.
   - Show that I can work across engineering, testing, and customer-facing contexts.

4. Closing paragraph
   - Express interest in contributing to the company.
   - Keep it concise and professional.

### Resume Consistency

The cover letter must stay consistent with the updated resume.

If the resume was tailored for the job first:

- Use the updated resume as the primary reference.
- Do not introduce new claims that are not reflected in the resume.
- Keep terminology aligned between the resume and cover letter.

If both resume and cover letter are requested:

- Update the resume first.
- Then create or update the cover letter using the updated resume, `job-description.md`, and `cover-letter-template.tex`.

### LaTeX Rules

- Preserve the LaTeX structure of `cover-letter-template.tex`.
- Do not add unnecessary packages.
- Do not remove `\input{contact-info.tex}` unless the repository structure changes.
- Do not break compilation.
- Escape LaTeX special characters when inserting company names, job titles, or body text.
- Keep the final generated cover letter to one page maximum.
- If a build command exists, run it and report the result.
- If no build command exists, state that no build command was found.

### Template Validation

Before generating a cover letter, check `cover-letter-template.tex` for obvious LaTeX/template issues.

Known issue to avoid:

- Ensure `${Company_Name}` has a closing `}`.
- The company line should compile correctly after placeholder replacement.

### Final Response Requirements for Cover Letter Work

After creating or updating a cover letter, summarize:

- Cover letter file created or changed
- Main themes emphasized
- How it aligns with `job-description.md`
- Any job requirements intentionally not mentioned because they were unsupported
- Whether the cover letter appears to fit within one page
- Whether the LaTeX build was run successfully, failed, or was not available

Please begin by inspecting the repository and reading `job-description.md` and the resume files before editing.