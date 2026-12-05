# Content, privacy and ethics

## Content inventory (kk, ru, en)
All required sections of the personal portfolio website are authored and maintained consistently across three languages: Kazakh (`kk`), Russian (`ru`), and English (`en`). Every visual element and external asset is either self-created or sourced under verified open licenses (tracked in `LICENSES.md`).

| Section (`data-section`) | Content Summary | Languages | Asset / Media Used | Source & Owner |
| :--- | :--- | :--- | :--- | :--- |
| `intro` | Full name, KBTU student role, concise welcome bio, and primary language switcher (`kk` / `ru` / `en`). | `kk`, `ru`, `en` | Custom inline SVG monogram / avatar placeholder | Self-authored by student |
| `education` | Kazakh-British Technical University (KBTU), degree major (`[Your Major]`), study years, and previous high school (`[Your High School]`). | `kk`, `ru`, `en` | None (clean semantic typography) | Student's own academic background |
| `subjects` | Completed university courses (Software Engineering, Algorithms & Data Structures, Web Technologies, Databases) with factual descriptions. | `kk`, `ru`, `en` | None | Based on KBTU course syllabus |
| `activities` | Hobbies, academic/sports achievements, and extracurricular student club activities. | `kk`, `ru`, `en` | Custom inline SVG icons | Self-authored by student |
| `projects` | Selected software engineering projects with tech stack tags and safe public GitHub links. | `kk`, `ru`, `en` | Custom inline SVG project badges | Self-authored repositories |
| `plans` | Short-term internship objectives and long-term software engineering career and study plans. | `kk`, `ru`, `en` | None | Self-authored by student |
| `contact` | Public GitHub profile link, professional LinkedIn/contact link, and safe public alias email. | `kk`, `ru`, `en` | Inline SVG icons | Self-authored / MIT-licensed icons |
| `privacy` | Concise privacy notice stating that the static website collects zero cookies, uses no trackers, and stores no visitor personal data. | `kk`, `ru`, `en` | None | Self-authored by student |

## Public / private / omitted
Before drafting any content, every personal attribute was classified to prevent unintended exposure of Personally Identifiable Information (PII):

| Data Item | Classification | Rationale & Handling |
| :--- | :--- | :--- |
| Full Name & Student Role | **Public** | Standard professional identifier suitable for an academic portfolio. |
| University (KBTU), Major & Previous High School | **Public** | Explicitly required by the project brief and safe to share publicly. |
| Completed Subjects & Public GitHub Repositories | **Public** | Demonstrates coursework and engineering skills without exposing private code. |
| Hobbies, Achievements & Future Career Plans | **Public** | Provides holistic academic context without revealing sensitive identifiers. |
| Public GitHub & Professional Contact Link | **Public** | Safe communication channels separated from private personal accounts. |
| Personal Mobile Phone Number | **Omitted** | Excluded to prevent spam, unwanted calls, and identity correlation. |
| Home / Dormitory Street Address | **Omitted** | Excluded to protect physical privacy and personal safety. |
| Exact GPA, Transcripts, Grades & Student ID Scan | **Omitted** | Official academic records and identity documents are strictly omitted from public hosting. |
| Private Photos or Group Photos | **Omitted** | Excluded to avoid publishing sensitive personal imagery or unconsented third-party portraits. |
| Hosting / GitHub Credentials, Passwords & API Tokens | **Private (Never Committed)** | Kept strictly outside the codebase and Git history; never stored in `src/` or `docs/`. |

## Permissions
* **Self-Authored Content & Code:** All text, translations, HTML/CSS/JS code, and custom SVG illustrations are created personally by the student, granting full publishing rights.
* **Third-Party Identifiable Information & Photos:** No photographs, full names, or private details of classmates, instructors, or third parties are published on the website, so no external individual consent is required.
* **Open-Source Reuse:** Any third-party icon set or CSS utility used in the implementation is verified for permissive licensing (such as MIT or CC0) and documented with owner and license details in `LICENSES.md`.

## Risk assessment: oversharing, copyright, false claims, bias, account security
1. **Oversharing of Personal Identifiers (PII):**
   * *Risk:* Including a phone number, home address, IIN, or official transcript screenshot on a public URL creates permanent privacy exposure.
   * *Mitigation:* Strictly omit all sensitive identifiers, grades, and official documents; publish only high-level educational milestones and safe public links.
2. **Copyright & Licensing Violations:**
   * *Risk:* Reusing images, icons, or code snippets without verifying intellectual property rights can violate copyright rules.
   * *Mitigation:* Rely on self-written text, custom inline SVGs, and explicitly open-licensed assets recorded in `LICENSES.md`.
3. **False or Exaggerated Claims:**
   * *Risk:* AI-generated portfolio copy often hallucinates fake internships, awards, or inflated project metrics.
   * *Mitigation:* Audit every generated line manually across `kk`, `ru`, and `en` to ensure 100% truthful representation of KBTU coursework and projects.
4. **Bias & Tone Distortion in Generated Text:**
   * *Risk:* LLMs can introduce overly boastful marketing language or unnatural phrasing when translating into Kazakh and Russian.
   * *Mitigation:* Edit bios into a grounded, factual student tone and proofread all Kazakh and Russian strings manually.
5. **Account Security & Credential Leakage:**
   * *Risk:* Accidentally pushing InfinityFree FTP passwords, GitHub personal access tokens, or test credentials to a public repository.
   * *Mitigation:* Exclude login/authentication features (`has_auth: false`), keep the site purely static, and review `git diff` prior to every commit.

## Contact method
Visitors can initiate contact through the dedicated **Contact** section (`data-section="contact"`), which provides links to my public **GitHub profile** (`<https://github.com/Ne1vAlan>`) and a dedicated public academic/professional contact link, without exposing any personal phone number, phone-linked messenger handle, or physical address
