<div align="center">

# Lacerte Tax: Professional Return Preparation & E-Filing Suite for Windows 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://Bella-code-gif.github.io/lacerte-tax/)

[![installs](https://img.shields.io/badge/INSTALLS-127K-e11d48?style=plastic&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/LICENCE-MPL--2.0-f43f5e?style=plastic&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WINDOWS_10_%2F_11-be123c?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-SCRIPT-9f1239?style=plastic&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-PRODUCTION-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Lacerte Tax is a native Windows 10/11 desktop application that consolidates individual, partnership, corporate, S-corporation, and estate/trust return preparation into a single client-tree workflow. It ingests prior-year data through a carryforward import utility, applies a diagnostics engine that validates federal and state rules before submission, and routes returns through an integrated e-file transport with per-form acknowledgement tracking. A helper CLI exposes update staging, database backup, headless diagnostics, and log extraction for scripted multi-seat deployments. Administrators and preparers can review caching paths, role-based access, keyboard workflows, and configuration defaults in the sections that follow.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Prior-Year Data Import**: Transfers client records from Lacerte databases, automatically mapping carryforward fields into the current-year return structure to reduce manual re-entry.

- **Diagnostics Engine**: Executes a full federal and state validation pass across each return, surfacing errors, warnings, and overrides prior to e-file submission.

- **Multi-Entity Return Preparation**: Supports 1040, 1065, 1120, 1120S, and 1041 return types within a unified client tree, enabling preparers to manage individual, partnership, corporate, and estate filings from a single workspace.

- **E-File Transport**: Submits federal and state returns through the integrated e-file pipeline with per-form acknowledgement tracking and submission status reporting.

- **Batch Print and PDF Export**: Generates completed returns as PDFs with configurable firm letterhead templates and supports batch output across multiple clients.

- **Client Data Backup**: Captures scheduled snapshots of the return database to a configurable archive path, with adjustable intervals for firm-level retention policies.

- **Role-Based Access Control**: Segments preparer, reviewer, and administrator functions within a shared firm database, enforcing per-role permissions across workstations.

- **Helper CLI**: Provides scripted access to update staging, database backup, and diagnostic log extraction for automated deployment and support workflows.

- **Concurrent Multi-User Access**: Allows multiple preparers to work against the same shared client database, with per-return locking to prevent simultaneous edits to a single return.

- **Versioned Form Sets**: Delivers federal and state form revisions through the update channel, with automatic re-validation of queued returns against revised forms before submission.

## How It Works

Lacerte Tax operates as a single desktop environment that unifies return preparation, diagnostics, and electronic filing within one client tree. The workflow is organized around a shared firm database, a versioned form-set engine, and a transport layer that handles federal and state submissions. Each component runs against the same underlying return records, so changes made in preparation are immediately visible to the diagnostics engine and the e-file queue without any manual export or re-import step between them.

**Data Intake and Prior-Year Carryforward**

The application opens returns either by creating a new client record or by importing a prior-year database through the import utility. During import, the mapping layer reads carryforward fields from the previous season and writes them into the corresponding fields, preserving client identity, dependent records, and basis information. Imported returns are staged in the shared database path rather than in a user profile, which keeps client data available across workstations that point to the same server location.

**Return Construction**

Return types 1040, 1065, 1120, 1120S, and 1041 share a common form engine but load type-specific form sets. As preparers enter data, the engine maintains a live dependency graph across forms, schedules, and worksheets, recalculating affected fields on each change. The form list pane and tabbed navigation expose the active form set, and toolbar state is persisted per user so layout preferences survive restarts.

**Diagnostics Review**

Before any submission, the diagnostics engine runs a validation pass against federal and state rule sets. Findings are classified as errors, warnings, or overrides, and each finding links back to the field that triggered it. Diagnostics can be run interactively from the interface or headlessly against a specific client identifier through the helper CLI, which allows batch review across a firm's client list. A return cannot enter the e-file queue until its error-class findings are resolved or explicitly overridden.

**Electronic Filing Transport**

The transport component packages validated returns, submits them to the filing endpoints, and tracks acknowledgement status per form and per jurisdiction. Each submission produces an acknowledgement record retrievable by identifier, so administrators can audit which returns were accepted, which are pending, and which were rejected. Auto-submit remains off by default and is intended to be enabled only after a diagnostics review has been signed off.

**Batch Output and Backup**

Completed returns can be exported to PDF in batch using firm letterhead templates, and the current form can be printed directly from the active tab. A backup service snapshots the shared return database to a configurable archive path on a schedule, with the interval adjustable between fifteen and four hours. Backup and log extraction are both exposed as CLI operations, allowing scheduled tasks or deployment scripts to run them without user interaction.

**Access Control and Concurrency**

The shared database supports concurrent access from multiple workstations, with locking applied at the return level rather than the database level. Role-based accounts separate preparer, reviewer, and administrator functions, so review and sign-off steps cannot be performed by the same account that prepared the return. Cache and configuration live under per-user paths, while the return database, form sets, and e-file queue remain in the shared program data location, keeping firm-wide state consistent regardless of which workstation a preparer uses.

**Update and Form-Set Lifecycle**

Form sets and application updates are versioned and delivered through a staged update channel. When a revision ships, the helper CLI stages the package, and the next launch loads the revised forms. Returns already in the e-file queue are re-validated against the updated rule set before transport, so mid-season form changes do not bypass the diagnostics gate.

## Compatibility

Lacerte Tax is validated for deployment on 64-bit Windows 10 (version 21H2 or later) and 64-bit Windows 11 (version 23H2 or later). The desktop client requires an x64 processor at 2.0 GHz minimum, 8 GB of RAM, and 20 GB of available space on the system volume for the application, form sets, and local return cache. Firms preparing high volumes of returns or running concurrent diagnostic passes should provision 16 GB of RAM, an SSD-backed data volume, and a wired network connection to the e-file transport endpoints.

The application interoperates with the Windows printing subsystem for batch output and PDF export, supports scaling configurations from 100% to 150% on displays of 1366x768 or higher, and honors per-user display preferences stored in the roaming configuration path. Shared firm databases hosted on a network share require consistent SMB access from every workstation and are locked per-return, allowing multiple preparers to work across different clients simultaneously without contention.

Prior-year import reads Lacerte databases directly, whether stored locally or on a mapped network path, and maps carryforward fields into the corresponding return types: 1040, 1065, 1120, 1120S, and 1041. The diagnostics engine validates returns against the currently staged federal and state form sets, and the e-file transport component submits federal and state returns with per-form acknowledgement tracking. All components update through the versioned update channel, so form revisions staged mid-season are applied on the next launch without reinstalling the suite.

Administrators should confirm that workstations meet the recommended profile before rolling out multi-seat deployments, and should verify write access to the program data path for the updater and backup services. Workstations that fall below the minimum display or storage thresholds can still run the application, but batch PDF export and cached return retention may be limited.

## FAQ

### Can multiple preparers work in the same client database at once?

Yes. The shared firm database under the program data path supports concurrent access, provided each workstation points to the same network location and authenticates with role-based accounts. Record locking is scoped per return, so two preparers cannot edit the same return simultaneously; the second editor receives a lock notice until the first saves or releases the return.

### How does the release handle federal form changes mid-season?

Form sets are versioned and distributed through the update channel. When a revised form ships, the helper CLI stages it via the update command, and the next application launch loads the revised definition. Returns already queued for e-file are re-validated by the diagnostics engine against the current form version before transmission, so late-cycle revisions do not require manual re-entry.

### What happens to client data if a workstation is reimaged?

Return data resides in the shared program data path rather than the user profile, so reimaging a workstation does not remove client returns as long as the shared database remains intact. Per-user cache, window state, and local backup folders under the local app data path are workstation-local and regenerate on first launch. Firms that keep the shared database on a server volume preserve all return data across workstation rebuilds.

### Does Lacerte Tax support scripted, unattended operations?

Yes. The helper CLI exposes update, backup, log-export, prior-year import, headless diagnostics, and e-file status commands, each returning documented exit codes for orchestration. Combine the silent flag with these commands to suppress interactive prompts during scheduled maintenance windows. Log level can be raised to Debug for transport troubleshooting, though log volume grows quickly at that setting.

### How are diagnostics scoped across return types?

The diagnostics engine runs full federal and state rule checks for 1040, 1065, 1120, 1120S, and 1041 returns. Partnership and corporate returns add K-1 cross-checks and M-1/M-2 review respectively, while estate and trust returns validate beneficiary allocations. Diagnostics can be triggered interactively or run headless against a specific client identifier for batch review workflows.

### Can return data be exported for archival or review?

Yes. Completed returns export to PDF with firm letterhead templates, and the backup command snapshots the return database to a configurable archive path on a schedule or on demand. Exported logs bundle diagnostic and e-file transport records into a single archive for support escalations. Cache retention defaults to 30 days, after which stale cached returns are purged at startup.

### What access controls are available in a shared firm deployment?

Role-based access separates preparer, reviewer, and administrator functions within the shared database. Administrators configure firm-wide defaults such as return type and e-file auto-submit policy, while reviewers sign off on diagnostics before submission. E-file auto-submit remains disabled by default and should only be enabled after the review workflow is established.

## Disclaimer

Lacerte Tax is provided as a professional tax preparation tool for use by qualified preparers and firm administrators. The software performs calculations and diagnostics based on the data entered and the form sets staged at the time of preparation; it does not constitute tax, legal, or accounting advice, and it does not replace the judgment of a licensed professional. Users are responsible for verifying the accuracy of all entries, reviewing diagnostics output, and confirming that federal and state form revisions delivered through the update channel are applied before e-file submission.

E-file transmission depends on external filing infrastructure, jurisdiction-specific acceptance rules, and filing-season availability. Acknowledgement status returned by the transport component reflects the response received from the filing endpoint at the time of query and may change as returns are processed. Returns should not be considered accepted until a matching acknowledgement is recorded and reviewed.

Client data stored under the shared program data path is the responsibility of the deploying firm. Access controls, role-based accounts, backup schedules, and archive retention must be configured to meet the firm's own recordkeeping and confidentiality obligations. Local cache and backup folders under the user profile are not part of the shared database and regenerate on first launch; they should not be treated as a durable record.

Form availability, supported return types, and e-file eligibility vary by jurisdiction and filing season, and may be revised mid-season through the update channel. The documentation describes the Windows release for administrative reference only. Lacerte and Lacerte Tax are trademarks of their respective owner.

## License

Lacerte Tax is distributed under a per-seat commercial license granted to the licensed firm and its authorized preparers. Each seat entitles one named user to install and operate the desktop application on a single primary workstation, with an optional secondary installation permitted for the same user's portable device provided only one instance is active at a time. The license grants a non-exclusive, non-transferable right to use the software for professional return preparation and filing within the licensed firm, including preparation of individual, partnership, corporate, and estate returns as covered by the purchased edition tier.

The license permits installation of the diagnostic engine, e-file transport component, prior-year import utility, and helper CLI on any number of workstations within the licensed firm, subject to the seat count purchased. Shared firm databases hosted under the program data path may be accessed concurrently by licensed seats only; access by unlicensed workstations, whether through mapped drives, remote sessions, or virtualization, is outside the scope of the grant. Role-based access controls should be configured so that only licensed accounts authenticate against the shared database.

Redistribution of the installer, form sets, or update packages outside the licensed firm requires written authorization. The license does not extend to hosting the application as a service for third parties, sublicensing access to client organizations, or incorporating the diagnostic engine or e-file transport component into another product. Backup copies of the installation media and configuration snapshots created through the built-in backup utility are permitted for disaster recovery and must be retained under the same access restrictions as the original installation.

Form sets and update packages delivered through the update channel are licensed under the same terms as the base application and remain valid only while the associated seat license is active. Upon expiration or termination of the license, the firm may retain client return data generated by the application for the period required by applicable recordkeeping rules, but operation of the software beyond the license term, including diagnostic passes and e-file submissions, requires renewal.

The software is provided on an as-is basis with respect to fitness for a particular filing scenario. The licensor retains all title and interest in the application binaries, diagnostic rule sets, and transport components. Preparers remain responsible for reviewing diagnostics output and confirming return accuracy prior to submission; the license does not transfer that professional obligation to the software vendor.