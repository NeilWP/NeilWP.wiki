# Organizational Git Workflow and Repository Structure

This document outlines the standard Git workflow, repository categories, and governance policies emplyed.  
All current and future team members must adhere to these guidelines to ensure consistent documentation and version control management.

## 1. Overview: Local and Remote Repositories

Our workflow utilizes a standard Git model comprising **Local Repositories** (on individual workstations) and **Remote Repositories** (centralized servers).

* **Local Repositories:** Used for drafting, editing, and managing version history locally before synchronization.
* **Remote Repositories:** Central hubs used for collaboration, storage, and cross-department visibility according to the security classifications below.

## 2. Architecture & Workflow Diagram

The following diagram illustrates the interaction between local workstations, local code isolation, and the permitted remote repository structure without syntax errors:


```mermaid
graph TD
    subgraph OnPrem [Local Workstation]
        Arch[Architect Design & Modelling Workspace] -->|Drafting and Editing| LocalRepo[Local Repository]
        Req[Requirements Engineering Workspace] -->|Drafting and Editing| LocalRepo[Local Repository]
        Dev[Developer Workspace] -->|Drafting and Editing| LocalRepo[Local Repository]
        Test[End to End Workspace] -->|Test Plans and Test Execution| LocalRepo[Local Repository]
        QA[Quality Assurance Workspace] -->|preIS9001 Workspace| LocalRepo[Local Repository]
        
        subgraph ALT [Local & Code Boundary]
            LocalRepo -->|Code Isolation| CodeLocal[Code / Source Code]
        end
        
        LocalRepo -->|Allowed Docs Sync| SyncQueue[Push to Remote]
    end

    subgraph Remote [Remote Repositories]
        SyncQueue --> FO[Front Office Repo]
        SyncQueue --> BO[Back Office Repo]
        SyncQueue --> INT[Integration Repo]
        SyncQueue --> DM[Data Modelling Repo]
        SyncQueue --> SEC[Security and Compliance Repo]
    end

    style CodeLocal fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    style FO fill:#d4edda,stroke:#28a745,stroke-width:1px
    style BO fill:#d4edda,stroke:#28a745,stroke-width:1px
    style INT fill:#d4edda,stroke:#28a745,stroke-width:1px
    style DM fill:#d4edda,stroke:#28a745,stroke-width:1px
    style SEC fill:#d4edda,stroke:#28a745,stroke-width:1px

```

## 3. Repository Categories

Our environment is strictly restricted to the following designated repositories:

1. **Front Office**
2. **Back Office**
3. **Integration**
4. **Data Modelling**
5. **Security and Compliance**
6. **Code**

## 4. Core Policies and Rules

### The Code Restriction Policy
* **Code is NEVER delivered to remote repositories.**
* Remote repositories are strictly designated for documentation, tracking, and non-source-code assets. Any source code must remain local or be managed through alternative approved channels if applicable, ensuring remote environments remain clean of executable code.

### "Need to Know" Principle
* Default position  "**You** do not need to know this" 
* Mangaged via folders, naming conventions and .GitIgnore.
* Explicit review and migration to *Public* delivers the correct documents to public repositories.


### Target Audience & Accessibility
* **Technical & Non-Technical Collaboration:** Repositories outside of the source code restriction (such as Front Office, Back Office, Integration, Data Modelling, and Security and Compliance) are designed to host documentation accessible to both technical and non-technical users.
* Contributors should ensure that documentation within these repositories is clear, well-structured, and easy for cross-functional team members to read and understand.

## 5. Summary of Responsibilities

* **Writers and Contributors:** Keep documentation up to date within the respective approved remote repository category.
* **Reviewers:** Ensure no source code is accidentally pushed or committed to remote repositories.