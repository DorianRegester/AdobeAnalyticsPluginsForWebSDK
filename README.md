# Adobe Experience Platform Web SDK Integrations

A collection of server-to-server data connectors, edge-driven pipelines, and closed-loop marketing integrations designed to blend off-platform performance metadata with downstream Experience Data Model (XDM) event streams.

## At a Glance
> **Key Decision Point:** These integrations are architected to bypass client-side code entirely, leveraging automated server-side engines (e.g., Python engines executed via GitHub Actions) and Adobe Edge Network capabilities. By sending normalized metrics directly to your Report Suites and the Adobe Experience Platform (AEP) via the Adobe Data Insertion API, streaming HTTP inlets, or Edge Server-Side Forwarding, they eliminate reliance on expensive third-party middleware aggregators.

## Marketing & Media Connectors (Paid & Organic)

This suite bridges the gap between off-platform marketing execution and edge-driven behavioral data. By syncing cost, impressions, and platform-native engagement metrics, these pipelines enable precise, multi-dimensional Return on Ad Spend (ROAS) and Earned Media auditing inside Analysis Workspace and Customer Journey Analytics (CJA).

| Integration Suite | Purpose | Core Strategic Capabilities |
| :--- | :--- | :--- |
| **GSC-to-Adobe** | Organic Search Integration | Merges natural search volume, ranking position, and query-level visibility. |
| **Google Ads-to-Adobe** | Paid Search Synchronization | Ingests keyword-level metrics, Quality Score variables, and SERP visibility share. |
| **Meta Ads-to-Adobe** | Paid Social Normalization | Standardizes cross-network placements and platform-specific conversion definitions. |
| **TikTok Ads-to-Adobe** | Short-Form Paid Social Sync | Aligns campaign auction performance with native behavioral video engagement. |
| **Amazon Ads-to-Adobe** | Retail Media Network Integration | Correlates Sponsored Product spend and direct retail ad attribution with site logs. |
| **Bing-to-Adobe** | Search Engine Parity Module | Normalizes non-Google search stats to achieve a comprehensive global SEO dataset. |
| **LinkedIn Ads-to-Adobe** | B2B Paid Media Bridge | Maps professional campaign, account, and creative-level spend directly to B2B conversions. |
| **Organic X-to-Adobe** | Public Conversation Auditor | Ingests native account metrics including Mentions, Likes, Reposts, and Replies. |

## CRM & Marketing Automation Gateways

Enterprise-tier entry points designed to align email orchestration and pipeline management with event-driven Web SDK data layer profiles. These gateways eliminate data silos by stitching anonymous web sessions to known contact profiles, enabling closed-loop lifecycle reporting, downstream XDM schema enrichment, and automated journey triggers.

*   **Salesforce Marketing Cloud (SFMC) Gateway**
*   **Braze Real-Time Currents Pipeline**
*   **HubSpot Inbound Lead & Funnel Connector**
*   **Oracle Responsys Cross-Channel Lifecycle Bridge**

## Social Platform & Content Extensions

Advanced backend connectors designed to capture user engagement occurring entirely off-site. By ingesting rich, native studio data that client-side JavaScript cannot see, these integrations expand your Adobe data ecosystem into a comprehensive global content intelligence center.

*   **YouTube Studio Backend Data Connector**

## Media Optimization & Feedback Loops

Server-side and edge optimization pipelines that turn Web SDK data streams into a real-time signal engine for ad platforms. By leveraging Adobe Event Forwarding directly within the Adobe Experience Platform Datastream UI, these utilities securely transmit lower-funnel CRM conversion milestones and hashed identifiers back to ad network attribution APIs.

*   **Google Ads Enhanced Conversions for Leads Loop**
*   **Meta Conversions API (CAPI) Signal Pipeline**

## Security, Privacy & Identity Synchronization

Cross-domain utility bridges engineered to preserve attribution accuracy and data security in fragmented web environments. These tools ensure identity continuity across distinct domains without risking PII exposure, maintaining a unified Experience Cloud ID (ECID) across fragmented web properties.

*   **Secure Cross-Domain `localStorage` Identity Bridge**

## Governance, Auditing & Access Monitoring

Automated compliance tools designed to monitor access control, track user engagement patterns, and safeguard corporate data inside the Adobe Experience Platform and Adobe Analytics administrative consoles.

*   **Adobe Analytics User Audit & Access Monitor**

## Questions/Comments/Concerns

Please feel free to contact me as I would love to provide folks with things that will help them in the end.
