# Projects

The one place projects are named. Role files and runbooks point here and never name a project themselves.

| Project | Repo | Reached with | Git name and email | Comments on pull requests | Changes | Review requests arrive in |
|---|---|---|---|---|---|---|
| Wispr | `Wispr-AI/analytics_dbt` | Faizan's account (`ifaizankhan` SSH key, the global Git identity on H's Mac) | Faizan's, see below | No | Read only. Nothing changes without approval | `#wispr-internal` |
| Westwise | `Westwise-Group/analytics-clickhouse-pipelines` | `ifaizankhan`, SSH host `github.com` | ifaizankhan, faizanpervaizkhan@gmail.com | Yes, after H approves the text. Posted as `ifaizankhan` only | Read only. Nothing changes without approval | `#westwise_analytics` |
| Lucimed | `datumlabsio/lucimed_analytics` | Faizan's account (`ifaizankhan` SSH key) | Faizan's, see below | No | Read only. Nothing changes without approval | `#lucimed-internal` |
| DL Reporting | `datumlabsio/dl-reporting` | H's work account | Hadiqa Malik, hadiqa@datumlabs.io | Yes, after H approves the text | Read only for agents, apart from the audit output files below | Not recorded yet |

## Audits
Projects where `runbooks/pipeline-audit.md` may run, and which agent may run it. Anything not listed here cannot be audited.

| Project | Agent | Local folder | dbt target allowed | Output file, never committed |
|---|---|---|---|---|
| DL Reporting | Cap | `/Users/app/Documents/dl-reporting` | `dev` only, dataset `dl_reporting`. Never `prod`, `dev_sensitive` or `prod_sensitive` | `PIPELINE_REVIEW_CAP.md` in the local folder |
| DL Reporting | PR Reviewer | Same | Same | `PIPELINE_REVIEW.md` in the local folder |

One audit at a time per project. Two builds on the same dataset overwrite each other.

## Still needed from H's Mac
- The exact Git name and email of Faizan's identity.
- The SSH host name used for the `ifaizankhan` key, so clone addresses can be written out.

## ClickUp lists
| Work | List |
|---|---|
| Admin, meetings, interviews, goals docs, Polaris testing and demos | Personal, `901521139257` |
| Internal reporting: sales dashboard, HubSpot and CRM reporting, weekly sales metrics, `dl-reporting` repo work | Internal Reporting, `1200610000012459` |
| Client work | That client's own sprint list, one project per ticket. Find it in the workspace hierarchy |

## Adding a project
Add one row. Nothing else in the harness changes.
