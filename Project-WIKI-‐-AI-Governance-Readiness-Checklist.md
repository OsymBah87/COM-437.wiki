# QuickCheck AI Final Project Outline

Benton Barr

Saint Leo University

COM-437-OL01 Mobile Application Development

Professor Marwan Omar

October 18, 2026

## I. Project Description

A. QuickCheck AI is a Java-based Android educational prototype for an initial, structured review of an artificial intelligence system.

1. The application organizes draft questions into six areas: security, privacy, fairness, transparency, accountability, and human oversight.

2. It summarizes user responses with category and overall readiness scores and rule-based recommendations.

B. The course version is a single-user, local-first prototype intended to support learning and structured discussion.

1. Potential users include students, developers, cybersecurity professionals, project owners, and governance personnel. These are intended audiences, not validated customer segments.

2. The project represents my coursework and developing knowledge of AI governance. It is not a commercial product or validated assessment instrument.

## II. Problem Addressed

A. A learner or project owner may need a structured starting point for discussing AI governance topics across technical and organizational areas.

B. QuickCheck AI guides a user through a consistent question set and organizes the responses into a preliminary review summary.

C. The summary can identify topics for further review. It does not determine whether an AI system is safe, lawful, compliant, or ready for deployment.

## III. Development Platform

A. The target platform is Android mobile devices.

B. The application is developed in Java using Android Studio and the Android SDK.

C. Git and GitHub are used for source control and project documentation.

D. The current test evidence includes Android emulator testing. Final physical-device testing remains to be confirmed.

## IV. Front-End and Back-End Support

A. Front end.

1. Five Android Activities provide the implemented flow: Welcome, Assessment Setup, Questions, Results, and Saved Assessments.

2. The interface uses XML layouts, form controls, buttons, radio-button responses, progress feedback, and the approved logo and color palette.

3. The six-screen wireframe separates Results and Recommendations. In the Android implementation, recommendations appear with Results. Saved Assessments retains wireframe screen number 6.

B. Local data storage.

1. SQLite through Android's SQLiteOpenHelper stores completed assessments on the device.

2. The prototype can save, list, and reopen records. Update, delete, search, and export functions are not implemented.

C. Application logic.

1. Java classes validate required input and responses, calculate scores, assign preliminary readiness labels, and select category-based recommendations.

D. Privacy and security considerations.

1. The local-first design avoids cloud synchronization in the course prototype. This reduces data flows but does not by itself establish that the application has passed a security assessment.

2. Demonstrations should use fictional information.

## V. Functionality

A. Assessment setup collects basic information about the AI system or project and requires key fields before the user proceeds.

B. The question bank contains 18 student-created draft questions, with three questions in each of the six governance areas. Each question has a provisional mapping to relevant NIST AI RMF 1.0 Core outcomes.

C. The response options are Yes, Partly, Not Sure, and No. The preliminary scoring assigns 3, 2, 1, and 0 points respectively.

D. The application calculates category and overall percentages. It labels scores of 75% or higher Higher Readiness, scores from 50% through 74% Developing Readiness, and scores below 50% Needs Attention. It provides a recommendation for each category below 75%.

E. These questions and thresholds are educational design choices. They have not been validated as risk, legal, or compliance measures, and NIST has not endorsed the question mappings.

F. The recorded connected Android test run passed seven tests on the Pixel 7 API 36 emulator. A mixed-response test produced 56% overall and category scores, a Developing Readiness label, and recommendations for all six categories. This does not establish complete release readiness.

## VI. Design and Wireframes

A. The digital wireframes document six screens: Welcome, Assessment Setup, Governance Question, Results, Recommendations, and Saved Assessments.

B. The design follows the approved red background, green heading treatment, white buttons, consistent readable text, and QuickCheck AI logo. The logo is prominent on Welcome and smaller on the remaining screens.

C. The GitHub repository contains the wireframe PDF, editable Justinmind project, screen previews, and current Android screenshots.

D. The wireframes help me plan screen content, navigation, progress, response options, and recommendations before or during implementation. Assistive-technology testing remains open.

## VII. Framework and Version Changelog

A. Framework.

1. I selected NIST AI RMF 1.0 as the course framework baseline (Tabassi, 2023). The question-to-Core mappings are student-created and provisional. NIST states that AI RMF 1.0 is being revised, so I will check its official source before any later project revision (National Institute of Standards and Technology, n.d.).

B. Previous version.

1. The earlier project included the approved outline, six digital wireframes, five Android Activities, the initial branded interface, and a provisional question bank. Earlier repository updates included pull request #2.

C. Current version.

1. The prototype includes setup validation, 18 mapped question drafts, preliminary scoring, category results, recommendations, SQLite save/list/reopen, and emulator tests. Pull requests #3 and #4 were merged as 09d66094 and 463b3acc; PR #4 merged October 17, 2026.

D. Future version.

1. Remaining work includes final verification, a current APK and source ZIP, an APK QR code, updated README and Wiki documentation, and final portfolio submission. Physical-device, process-death, assistive-technology, and LMS checks remain open or unconfirmed.

## VIII. GitHub Documentation and Final Submission

A. GitHub project files: [Repository](https://github.com/OsymBah87/COM-437) | [README.md](https://github.com/OsymBah87/COM-437/blob/main/README.md). A downloadable README copy is available [here](https://raw.githubusercontent.com/OsymBah87/COM-437/main/README.md).

B. GitHub Wiki: The final outline is published on the [QuickCheck AI project Wiki](https://github.com/OsymBah87/COM-437/wiki/Project-WIKI-%E2%80%90-AI-Governance-Readiness-Checklist).

C. The investor-style presentation is limited to 10 slides and describes the project, workflow, design, evidence, limitations, and next steps.

## IX. Conclusion

QuickCheck AI demonstrates my current Android development work and developing knowledge of AI governance. The prototype has a structured local assessment flow, while its questions, mappings, and scoring remain unvalidated. It is not a formal risk or compliance assessment.

## References

Tabassi, E. (2023). Artificial intelligence risk management framework (AI RMF 1.0) (NIST AI 100-1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.100-1

National Institute of Standards and Technology. (n.d.). AI Risk Management Framework. Retrieved October 18, 2026, from https://www.nist.gov/itl/ai-risk-management-framework