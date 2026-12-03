# LifeWork Guard

The web app only logs manually entered usage and exports domain drafts. It does not enforce limits or measure device usage.

The optional extension is under apps/browser-extension. It has Manifest V3 rules for voluntarily blocking top-level navigation and an allow list. It requests declarativeNetRequest and storage only, does not capture browsing history, passwords or keystrokes, and can clear all its own rules. Imported JSON rules remain a preview until explicitly activated. Test with a nonessential example domain and ensure school, medical and family communications remain accessible. The extension's navigation behavior is not yet verified in a real browser. It does not change or bypass existing family controls.

Chrome documentation: https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest

Android and Windows companion apps are not implemented. Use documented system controls manually; no live integration or remote enforcement is claimed.