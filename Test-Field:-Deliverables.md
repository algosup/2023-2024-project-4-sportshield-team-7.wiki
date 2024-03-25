### Content


<details><summary><ins><em>Click to show graph Overview...</em></ins></summary>

```mermaid

graph LR
    PPC(2 - Deliverables) --> PPC_FS(00 - Pre-Publication Check)
        PPC_FS --> FS(00 - Functional Specifications)
            FS --> FS_UC(00 - Compliance with Use cases)
            FS --> FS_Coherence(01 - Coherence)
            FS --> FS_Readability(02 - Readability)
            FS --> FS_GroupReading(03 - Group Reading)
            FS --> FS_SpellingCheck(04 - Spelling Check)
        PPC_FS --> TS(01 - Technical Specifications)
            TS --> TS_FSCompliance(00 - Compliance with Functional Specifications)
            TS --> TS_Coherence(01 - Coherence)
            TS --> TS_Readability(02 - Readability)
            TS --> TS_GroupReading(03 - Group Reading)
            TS --> TS_SpellingCheck(04 - Spelling Check)
        PPC_FS --> TP(02 - Test Plan)
            TP --> TP_Compliance(00 - Compliance with Other Documents)
            TP --> TP_Coherence(01 - Coherence)
            TP --> TP_Readability(02 - Readability)
            TP --> TP_GroupReading(03 - Group Reading)
            TP --> TP_SpellingCheck(04 - Spelling Check)
        PPC_FS --> UM(03 - User Manual)
            UM --> UM_Compliance(00 - Compliance with Other Documents)
            UM --> UM_Readability(01 - Readability)
            UM --> UM_Coherence(02 - Coherence)
            UM --> UM_GroupReading(03 - Group Reading)
            UM --> UM_SpellingCheck(04 - Spelling Check)
            UM --> UAT(05 - User Acceptance Testing)
                UAT --> UAT_A(A - A Skier)
                UAT --> UAT_B(B - A Ski rental shop owner)
                UAT --> UAT_C(C - A restaurant owner)
        PPC_FS --> README(04 - README)
            README --> README_Compliance(00 - Compliance)
            README --> README_Readability(01 - Readability/Accessibility)
            README --> README_Coherence(02 - Coherence)
            README --> README_GroupReading(03 - Group Reading)
            README --> README_SpellingCheck(04 - Spelling Check)
        PPC_FS --> Wiki(05 - Wiki)
            Wiki --> Wiki_Compliance(00 - Compliance)
            Wiki --> Wiki_Readability(01 - Readability/Accessibility)
            Wiki --> Wiki_Coherence(02 - Coherence)
            Wiki --> Wiki_GroupReading(03 - Group Reading)
            Wiki --> Wiki_SpellingCheck(04 - Spelling Check)

    classDef default fill:#AFEEEE,stroke:#5F9EA0,stroke-width:1px;


```


</details>