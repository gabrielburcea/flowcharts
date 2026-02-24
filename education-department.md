# Education Department — AI-Powered Reporting Pipeline

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#FF3621"
    primaryTextColor: "#FFFFFF"
    primaryBorderColor: "#CC2A1A"
    secondaryColor: "#00A972"
    secondaryTextColor: "#FFFFFF"
    secondaryBorderColor: "#008A5C"
    tertiaryColor: "#1B3139"
    tertiaryTextColor: "#FFFFFF"
    tertiaryBorderColor: "#0F1F25"
    lineColor: "#5A6872"
    fontFamily: "Segoe UI, Roboto, sans-serif"
    fontSize: "14px"
---

flowchart TB

    %% ════════════════════════════════════════════
    %% SCHEDULE TRIGGER
    %% ════════════════════════════════════════════
    TRIGGER["⏰ <b>Scheduled Trigger</b><br/>────────────────<br/>Weekly · Monthly · Termly<br/>Databricks Workflows"]

    %% ════════════════════════════════════════════
    %% DATABRICKS PLATFORM
    %% ════════════════════════════════════════════
    subgraph DATABRICKS["  DATABRICKS PLATFORM  "]
        direction TB

        subgraph GOVERNANCE["  🔒 Governance  "]
            UC["<b>Unity Catalog</b><br/>───────────────<br/>Access Control<br/>Column Masking<br/>Audit Logging<br/>Data Lineage"]
        end

        subgraph DATA["  🗄️ Data Warehouse — Raw Tables  "]
            direction LR
            T_STUDENTS["<b>students</b><br/>───────────<br/>student_id<br/>school_id<br/>enrollment_year<br/>enrollment_status"]
            T_EXAMS["<b>exam_results</b><br/>───────────<br/>student_id<br/>subject<br/>exam_type<br/>grade · score<br/>grade_passed"]
            T_ATTEND["<b>attendance</b><br/>───────────<br/>student_id<br/>school_id<br/>term<br/>total_sessions<br/>attended_sessions"]
            T_SCHOOLS["<b>school_metadata</b><br/>───────────<br/>school_id<br/>school_name<br/>region<br/>school_type<br/>ofsted_rating"]
            T_DEMO["<b>demographics</b><br/>───────────<br/>student_id<br/>ethnicity<br/>gender<br/>free_school_meals"]
        end

        subgraph COMPUTE["  ⚡ Compute  "]
            SQLW["<b>Serverless SQL Warehouse</b><br/>───────────────<br/>Executes aggregation queries<br/>against raw tables on demand"]
        end

        subgraph AGENT["  🤖 AI Agent  "]
            direction TB
            AGENT_CORE["<b>Mosaic AI Agent</b><br/>───────────────<br/>Receives pre-defined task<br/>Plans which tools to call<br/>Chains multiple queries<br/>Composes final report"]

            subgraph TOOLS["  🔧 Pre-Built Tools  "]
                direction LR
                TOOL1["<b>get_pass_rates</b><br/>SQL → exam_results"]
                TOOL2["<b>get_enrollment</b><br/>SQL → students"]
                TOOL3["<b>get_attendance</b><br/>SQL → attendance"]
                TOOL4["<b>get_demographics</b><br/>SQL → demographics"]
                TOOL5["<b>get_yoy_comparison</b><br/>SQL → multiple tables"]
            end

            LLM["<b>Foundation Model</b><br/>───────────────<br/>DBRX / Llama 3 / GPT-4<br/>Turns raw numbers into<br/>readable report narrative"]
        end

        subgraph SERVING["  📡 Serving  "]
            MS["<b>Model Serving Endpoint</b><br/>───────────────<br/>REST API<br/>Delivers finished report<br/>to website backend"]
        end

        subgraph ARTIFACTS["  📦 Report Storage  "]
            VOL["<b>Unity Catalog Volumes</b><br/>───────────────<br/>/reports/<br/>  weekly_gcse_2025.json<br/>  monthly_attendance.json<br/>  annual_enrollment.json"]
        end

    end

    %% ════════════════════════════════════════════
    %% INTEGRATION
    %% ════════════════════════════════════════════
    subgraph INTEGRATION["  🔗 Secure Integration  "]
        direction LR
        GW["<b>API Gateway</b><br/>───────────────<br/>Authentication<br/>Rate Limiting<br/>HTTPS"]
        WH["<b>Webhook</b><br/>───────────────<br/>Automated push<br/>New report ready<br/>notification"]
    end

    %% ════════════════════════════════════════════
    %% EXISTING WEBSITE
    %% ════════════════════════════════════════════
    subgraph WEBSITE["  🌐 Existing Website  "]
        direction TB
        BE["<b>Website Backend</b><br/>───────────────<br/>Receives report<br/>Stores in CMS / DB"]
        CACHE["<b>Cache Layer</b><br/>───────────────<br/>Redis<br/>Avoids redundant calls"]
        CMS["<b>CMS / Database</b><br/>───────────────<br/>Stores published<br/>report content"]

        subgraph PAGES["  📄 Published Report Pages  "]
            direction LR
            P1["📊 <b>GCSE Performance</b><br/>Pass rates by region<br/>Subject breakdowns<br/>Grade distributions"]
            P2["📈 <b>Attendance Summary</b><br/>Attendance rates<br/>Unauthorised absences<br/>Term comparisons"]
            P3["📉 <b>Enrollment Trends</b><br/>Total enrolled<br/>New vs withdrawals<br/>School type splits"]
            P4["📋 <b>Demographic Report</b><br/>Equity analysis<br/>FSM gaps<br/>Gender breakdowns"]
        end
    end

    %% ════════════════════════════════════════════
    %% CONSUMERS
    %% ════════════════════════════════════════════
    subgraph USERS["  👥 Report Consumers  "]
        direction LR
        U1["🧑‍🏫 <b>Education<br/>Analysts</b>"]
        U2["🏛️ <b>Policy<br/>Makers</b>"]
        U3["🏫 <b>School<br/>Administrators</b>"]
        U4["👨‍👩‍👧 <b>General<br/>Public</b>"]
    end

    %% ════════════════════════════════════════════
    %% CONNECTIONS — THE FLOW
    %% ════════════════════════════════════════════

    %% Step 1: Schedule triggers the workflow
    TRIGGER -->|"<b>1.</b> Triggers on schedule<br/>(e.g. Monday 7am)"| AGENT_CORE

    %% Step 2: Governance secures everything
    UC -.->|"secures all<br/>data access"| DATA

    %% Step 3: Agent calls tools
    AGENT_CORE -->|"<b>2.</b> Calls pre-built<br/>tool functions"| TOOLS

    %% Step 4: Tools query SQL Warehouse
    TOOL1 & TOOL2 & TOOL3 & TOOL4 & TOOL5 -->|"<b>3.</b> Execute SQL<br/>aggregations"| SQLW

    %% Step 5: SQL Warehouse reads raw tables
    SQLW -->|"<b>4.</b> Reads raw<br/>tables"| T_STUDENTS & T_EXAMS & T_ATTEND & T_SCHOOLS & T_DEMO

    %% Step 6: Agent uses LLM to compose text
    AGENT_CORE <-->|"<b>5.</b> Compose report<br/>narrative from<br/>statistics"| LLM

    %% Step 7: Report saved to volumes
    AGENT_CORE -->|"<b>6.</b> Save report<br/>artifact"| VOL

    %% Step 8: Report delivered via serving + webhook
    AGENT_CORE -->|"<b>7.</b> Finished report"| MS
    MS -->|"<b>8.</b> REST API"| GW
    VOL -->|"<b>8.</b> New report<br/>notification"| WH

    %% Step 9: Website receives report
    GW -->|"<b>9.</b> Report JSON"| BE
    WH -->|"<b>9.</b> Webhook POST"| BE
    BE --> CACHE
    BE -->|"<b>10.</b> Store report<br/>content"| CMS

    %% Step 10: Pages are updated
    CMS -->|"<b>11.</b> Publish as<br/>static content"| P1 & P2 & P3 & P4

    %% Step 11: Users read the reports
    P1 & P2 & P3 & P4 -->|"<b>12.</b> Read published<br/>reports"| U1 & U2 & U3 & U4

    %% ════════════════════════════════════════════
    %% STYLES — Databricks-inspired palette
    %% ════════════════════════════════════════════

    style DATABRICKS fill:#1B3139,stroke:#FF3621,stroke-width:2px,color:#FFFFFF
    style GOVERNANCE fill:#2A4550,stroke:#00A972,stroke-width:2px,color:#FFFFFF
    style DATA fill:#1E3A44,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style COMPUTE fill:#1E3A44,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style AGENT fill:#2C1810,stroke:#FF3621,stroke-width:2px,color:#FFFFFF
    style TOOLS fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF
    style SERVING fill:#1E3A44,stroke:#00A972,stroke-width:1px,color:#FFFFFF
    style ARTIFACTS fill:#1E3A44,stroke:#5A6872,stroke-width:1px,color:#FFFFFF

    style INTEGRATION fill:#3D2415,stroke:#FF6B4A,stroke-width:2px,color:#FFFFFF
    style WEBSITE fill:#0D2B36,stroke:#00A972,stroke-width:2px,color:#FFFFFF
    style PAGES fill:#133540,stroke:#00A972,stroke-width:1px,color:#FFFFFF
    style USERS fill:#1B3139,stroke:#5A6872,stroke-width:1px,color:#FFFFFF

    style TRIGGER fill:#FF3621,stroke:#CC2A1A,stroke-width:2px,color:#FFFFFF

    style UC fill:#00A972,stroke:#008A5C,stroke-width:1px,color:#FFFFFF
    style SQLW fill:#FF6B4A,stroke:#CC5238,stroke-width:1px,color:#FFFFFF
    style AGENT_CORE fill:#FF3621,stroke:#CC2A1A,stroke-width:1px,color:#FFFFFF
    style LLM fill:#FF8C42,stroke:#CC6F35,stroke-width:1px,color:#FFFFFF
    style MS fill:#00A972,stroke:#008A5C,stroke-width:1px,color:#FFFFFF
    style VOL fill:#5A6872,stroke:#47535B,stroke-width:1px,color:#FFFFFF

    style GW fill:#FF6B4A,stroke:#CC5238,stroke-width:1px,color:#FFFFFF
    style WH fill:#FF6B4A,stroke:#CC5238,stroke-width:1px,color:#FFFFFF

    style BE fill:#00A972,stroke:#008A5C,stroke-width:1px,color:#FFFFFF
    style CACHE fill:#5A6872,stroke:#47535B,stroke-width:1px,color:#FFFFFF
    style CMS fill:#00A972,stroke:#008A5C,stroke-width:1px,color:#FFFFFF

    style P1 fill:#133540,stroke:#00D4AA,stroke-width:1px,color:#FFFFFF
    style P2 fill:#133540,stroke:#00D4AA,stroke-width:1px,color:#FFFFFF
    style P3 fill:#133540,stroke:#00D4AA,stroke-width:1px,color:#FFFFFF
    style P4 fill:#133540,stroke:#00D4AA,stroke-width:1px,color:#FFFFFF

    style T_STUDENTS fill:#2A4550,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style T_EXAMS fill:#2A4550,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style T_ATTEND fill:#2A4550,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style T_SCHOOLS fill:#2A4550,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style T_DEMO fill:#2A4550,stroke:#5A6872,stroke-width:1px,color:#FFFFFF

    style TOOL1 fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF
    style TOOL2 fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF
    style TOOL3 fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF
    style TOOL4 fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF
    style TOOL5 fill:#3D2415,stroke:#FF6B4A,stroke-width:1px,color:#FFFFFF

    style U1 fill:#1B3139,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style U2 fill:#1B3139,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style U3 fill:#1B3139,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
    style U4 fill:#1B3139,stroke:#5A6872,stroke-width:1px,color:#FFFFFF
```