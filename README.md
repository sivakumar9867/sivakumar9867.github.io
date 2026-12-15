# Siva Kumar — Portfolio 2026

Personal portfolio for **Derangula Siva Kumar**, a Computer Science & Engineering student specializing in Artificial Intelligence at Parul University.

🌐 **Portfolio:** [sivakumar.tech](https://sivakumar.tech)

## Introduction

The homepage introduces Siva Kumar as a developer focused on building scalable applications and automating workflows to turn ideas into execution. The visual direction is an **engineering fieldbook**: warm paper surfaces, graphite typography, restrained oxide-copper accents, numbered notes and evidence-led project storytelling. The hero includes an eight-slide, manually navigable field-note carousel covering the six selected projects, the ongoing LeetCode / DSA practice feature and AWS practical work. Its slide counter is fixed in a consistent footer position.

## Portfolio sections

- About, education, professional interests and an Experience timeline covering five internship experiences
- Six selected projects, each with its own internal project-detail page, repository link and README link
- LeetCode / DSA practice feature linking to a C++ repository with problem-wise solutions, topic-wise practice and a progress dashboard
- Skills across programming, development, tools, AI/ML and AWS cloud technologies
- AWS Labs: two vertically stacked featured field notes (VPC Peering and AWS & DevOps practical work), 17 individual AWS task detail pages, previews, technical steps, learning outcomes and evidence PDFs
- Certificates, including internship credentials, the SAP Generative AI Developer certification, the NPTEL Elite Introduction to Internet of Things certificate and the EWB AWS With DevOps Internship Completion Certificate
- Additional certificates with previews and source documents
- Academic Honors & Scholarships, including the Yuva Unstoppable Merit Scholarship
- Contact links, resume and cover-letter document-viewer links, and a document viewer for PDFs and certificate images

## Selected projects

1. [SAP Generative AI-Based Customer Feedback Analysis and Issue Prioritization System](https://github.com/sivakumar9867/sap-generative-ai-feedback-analyzer) — documentation and evidence for a SAP AI Launchpad Prompt Editor workflow exploring sentiment, categories, references, multi-issue structures, prioritization and resolution-point suggestions. It is not an executable application, deployed support service, automated JSON validator or router. The SAP detail gallery includes the six canonical screenshots plus six additional unique Prompt Editor captures (08–13). Source files 07 and 14 are byte-identical to 01 and 13 respectively, so they are not repeated as duplicate gallery cards. The three-model qualitative comparison is limited to the captured delivery-confusion scenario. No winner or formal benchmark is claimed.
2. [Secret Santa, Sorted](https://github.com/sivakumar9867/secret-santa-sorted) — browser-based gift-exchange app with Python 3.13 Lambda, API Gateway and DynamoDB, with a private S3 frontend served through CloudFront OAC; AWS SAM / CloudFormation define infrastructure and CloudWatch receives Lambda logs. Organisers create exchanges, register participants, generate one-to-one assignments and manually share private participant links for viewing recipients and managing gift preferences. Email delivery and participant accounts are not implemented. The dedicated case study at [`project.html?project=secret-santa-sorted`](project.html?project=secret-santa-sorted) includes all 18 original, historical application and AWS screenshots from `assets/secret-santa-sorted/`; owner-confirmed expired participant links are shown only as historical evidence, and no current deployment is implied.
3. [Employee Salary Prediction](https://github.com/sivakumar9867/Employee-Salary-Prediction) — educational Adult Census binary income classification (≤$50K vs >$50K), not exact salary prediction. Using all 48,842 records with a stratified 80/20 split (random_state=42), preprocessing is fit on training data only: median imputation and standardization for numerical features; `?` treated as missing, most-frequent imputation and one-hot encoding for categorical features. Updated results are KNN 83.88% accuracy / 64.33% >$50K F1 / 85.57% ROC-AUC; Logistic Regression 85.23% / 65.80% / 90.36%; MLP 85.83% / 67.62% / 91.04%. It must not be used for actual hiring, employment or compensation decisions. Older 82.69%, 82.73% and 85.18% figures describe only the historical baseline.
4. [Mana Cinema — Telugu Movie Recommendation System](https://github.com/sivakumar9867/movie-recommendation-system) — Flask app for searching/browsing 500 curated Telugu films, a 12-film Pawan Kalyan Fan Shelf and movie-, genre- or combined content-based recommendations using TF-IDF and cosine similarity. Local posters have generated SVG fallbacks; there are no accounts, ratings or history. The project detail page includes all nine repository screenshots, including the Pawan Kalyan Fan Shelf.
5. [Marks Lab Studio — Marks Calculator Web Application](https://github.com/sivakumar9867/marks-calculator) — APSSDC Flask app for Python, C and DSA with live totals/averages, browser/server validation, 35 marks minimum in each subject, PASS / NEEDS ATTENTION states, accessible announcements and focus, print-friendly output and no persistence. The current-main workflow has 23 passing tests across Python 3.10, 3.11 and 3.12.
6. [AWS & DevOps Internship Portfolio](https://github.com/sivakumar9867/AWS-DevOps-Internship) — documented Amazon Linux 2023 / EC2 work, SSH and security-group access, WinSCP/SFTP, Elastic IP, Apache custom-page browser verification, VPC work and EC2 User Data. Git/GitHub, CI/CD and Docker are learning-note topics only; no automated pipeline is claimed. The project detail page includes 10 EC2 practical evidence screenshots and all 40 VPC Peering Mini Project 1 evidence screenshots in separate galleries. The portfolio detail page presents two selectable projects—EC2 Web-Server and File-Transfer Practical, and Mini Project 1 — AWS VPC Peering—each opening its own screenshot page. The Mini Project 1 page also links to the source VPC Peering report PDF. The VPC Peering report opens in the portfolio's document viewer with the same PDF controls as the resume and cover letter.

Each project case study opens at `project.html?project=<project-id>` in the **same browser tab**. The SAP case study remains the default when no query is supplied, and the legacy `project.html?project=portfolio` route remains available. The Secret Santa route is `project.html?project=secret-santa-sorted`; the DevOps detail route is `project.html?project=aws-devops`. Pages retain the Fieldbook navigation and Back to Projects / Back to Portfolio controls.

### Secret Santa, Sorted architecture and evidence

The browser frontend is hosted in a private Amazon S3 bucket and delivered by CloudFront through Origin Access Control. Browser API requests go to API Gateway, which invokes a Python 3.13 Lambda function; Lambda stores exchange, participant, assignment and token-access records in DynamoDB, and CloudWatch receives its logs. AWS SAM / CloudFormation define the resources. The stack deployment and frontend upload are separate operations.

The project-detail route presents all 18 original PNG screenshots copied from the source repository into `assets/secret-santa-sorted/`: CloudFormation and AWS service configuration, exchange and participant workflows, validation states, CloudWatch logs and the CloudFront-hosted frontend. Images are linked through the existing document viewer. They are historical evidence only and do not establish current deployment; the owner confirmed that participant links visible in the old captures have expired.

## DSA practice

The [LeetCode Solutions repository](https://github.com/sivakumar9867/leetcode-solutions) is presented as a half-width project-style card within the selected-work grid, using the same visual panel and content layout as the other cards. It contains C++ problem-wise solutions, topic-wise practice and an automatically maintained progress dashboard. The card links to the repository, the progress dashboard and the root README; live practice statistics remain in the repository dashboard rather than being hardcoded on the website.

## Experience and certificates

The Experience timeline presents five internship experiences, including **AWS Intern — EWB Edutech Private Limited** and a separate **AWS & DevOps Internship** entry for November–December 2026. Practical EC2/web-server and VPC/automation work is distinguished from CI/CD and Docker learning topics; no automated pipeline is represented. The NPTEL **Introduction to Internet of Things** certificate remains featured separately. The 12-week course ran from July–October 2026 and was completed with an Elite certificate, a 62% consolidated score, 25/25 in online assignments, 36.75/75 in the proctored exam and 4 recommended credits. A DevOps certificate preview is explicitly labeled as a demo placeholder and is not an actual credential.

## AWS hands-on work

The AWS section retains the original item 01 VPC Peering featured card and adds a matching, vertically stacked DevOps item 02. Supporting cards are numbered 03 Networking, 04 Infrastructure and 05 Cloud Services. The DevOps card documents actual EC2/Apache/User Data practicals separately from Git/GitHub, CI/CD and Docker learning topics, and does not depict an automated pipeline. The VPC Peering case study includes its observed-lab architecture, configuration notes, test outcomes and 17 individually explained evidence screenshots; the evidence is historical and does not imply resources remain deployed. The two recorded CIDRs (`28.0.0.0/16` and `28.200.0.0/16`) are outside RFC1918 private-use space; new networks should use suitable non-overlapping RFC1918 ranges after checking conflicts. VPC 1 had a public IPv4 during SSH tests and VPC 2 had none in supplied evidence. Later forward and reverse pings succeeded after an earlier ICMP failure whose cause is unknown; no pre-peering ping or SSH baseline was captured. Screenshot 04 is an additional capture of VPC 1's public route table, not a third route table. The target architecture PNG remains as an illustrative asset and is not used as the observed inventory diagram. The other 17 hands-on task records remain grouped into networking and security; compute, storage and hosting; and identity, data and monitoring. Each task opens `aws-project.html?task=<number>`; the VPC page is `aws-project.html?type=vpc-peering`, and the DevOps detail page is `project.html?project=aws-devops`.

## Document viewer

The updated resume and cover letter are available at `assets/documents/Siva_Kumar_Resume.pdf` and `assets/documents/Siva_Kumar_Cover_Letter.pdf`; local resume, certificate and AWS evidence links open through `document.html`. The previous `assets/Siva_Kumar_Resume.pdf` remains preserved. The viewer provides Back and Download actions, an embedded PDF viewer, and an image viewer with fit, zoom, 100%, download and print controls. All internal navigation stays in the current tab; GitHub, LinkedIn and Credly are external destinations and also open in the current tab.

## Folder structure

```text
.
├── assets/
│   ├── secret-santa-sorted/  # All 18 original Secret Santa application and AWS screenshots
│   ├── aws-vpc-peering/    # VPC Peering evidence screenshots
│   ├── aws-vpc-peering-architecture.svg
│   ├── aws-vpc-peering-project-report.pdf
│   ├── aws-vpc-peering-target-architecture.png  # Preserved illustrative asset; not observed inventory
│   ├── aws-previews/       # AWS task preview images
│   ├── aws-proofs/         # Individual AWS evidence PDFs
│   ├── certificates/      # Certificate originals and selected previews
│   ├── documents/          # Updated resume and cover letter PDFs
│   ├── previews/           # Optimized WebP thumbnails and other certificate previews
│   │   └── devops-certificate-placeholder.svg
│   ├── aws-devops-workflow.svg
│   └── Siva_Kumar_Resume.pdf  # Preserved original resume
├── CNAME
├── index.html
├── project.html
├── aws-project.html
├── document.html
├── human-centered-ai-resume.html
└── README.md
```

## Deployment

Static HTML, CSS and JavaScript site intended for GitHub Pages. Keep the complete `assets/` folder beside all five HTML files, including `human-centered-ai-resume.html`, so relative image, certificate, resume and evidence links continue to work.

## Contact

- Email: sivakumar986@outlook.com
- LinkedIn: https://linkedin.com/in/sivakumar986
- GitHub: https://github.com/sivakumar9867

## Crafted by

Designed, developed and crafted by **Derangula Siva Kumar**. The portfolio's content, implementation, page structure and custom refinements were created for this personal website.

## Image assets and optimization

The site uses lightweight WebP thumbnails for images that appear in the page layout:

- `assets/previews/siva-kumar-profile.webp` — the 36 × 36 px navigation portrait used across the homepage, project details, AWS details and document viewer.
- `assets/previews/ewb-aws-internship-completion.webp` — AWS internship certificate card preview.
- `assets/previews/sap-certified-generative-ai-developer.webp` — SAP certification card preview.
- `assets/previews/nptel-introduction-to-internet-of-things.webp` — NPTEL IoT certificate card preview.

The original profile PNG and certificate PNG/PDF files are retained. The original profile image remains available for social-preview metadata, while the original certificate documents are opened in the document viewer for full-quality viewing and download. The four WebP thumbnails total 115,556 bytes, compared with 4,519,195 bytes for the corresponding original PNGs (approximately 97.4% less image data for these four page thumbnails).

## Accessibility and loading

The six original featured certificate previews load eagerly; the demo placeholder and the 15 previews in Additional Certifications use native lazy loading with asynchronous decoding. This prioritizes the existing certificates and defers the lower gallery images until visitors approach that section. The 21 original previews total approximately 2.12 MB; the new placeholder is a small SVG. Original certificate PDFs and image files remain unchanged.

- Main pages include a keyboard-accessible “Skip to main content” link and a focusable main landmark.
- The shared muted text colour was darkened to improve contrast against the site's paper and card backgrounds.
- Google Fonts use stylesheet links with preconnect hints rather than CSS `@import`.
- Featured certificate-card previews load eagerly; Additional Certifications previews use native lazy loading and asynchronous decoding. Reduced-motion preferences and visible keyboard focus styles are retained.

## Latest visual refinements

- The navigation brand uses the optimized Siva Kumar WebP portrait at the same 36 × 36 px footprint as the former SK stamp.
- The About section keeps the introduction and the Education, Target Roles and Goals panels without a duplicate profile card.
