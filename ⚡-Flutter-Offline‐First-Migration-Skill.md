<html>
<body>
<!--StartFragment--><h1><span>⚡ Flutter Offline-First Migration Skill</span></h1><h3><span>Transform existing Flutter applications into reliable offline-first applications with AI coding agents.</span></h3><p><span>&lt;p align="center"&gt;
  &lt;img src="https://img.shields.io/badge/Flutter-Offline--First-02569B?style=for-the-badge&amp;logo=flutter&amp;logoColor=white" /&gt;
  &lt;img src="https://img.shields.io/badge/AI-Agent%20Skill-purple?style=for-the-badge" /&gt;
  &lt;img src="https://img.shields.io/badge/Architecture-Local--First-success?style=for-the-badge" /&gt;
  &lt;img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" /&gt;
&lt;/p&gt;</span></p><div><hr></div><h2><span>🚀 Introduction</span></h2><p><strong><span>Flutter Offline-First Migration Skill</span></strong><span> is an AI-powered development skill designed to analyze existing Flutter and Dart applications and incrementally migrate them to a reliable offline-first architecture.</span></p><p><span>Instead of simply adding local storage or caching API responses, this skill helps AI coding agents understand your existing application architecture, evaluate database options, design synchronization strategies, identify migration risks, and implement offline capabilities safely.</span></p><p><span>It works with existing Flutter projects and adapts to their current architecture, state management, networking layer, and database.</span></p><h3><span>The core philosophy</span></h3><blockquote><p><span>Analyze first. Recommend. Ask. Plan. Get approval. Implement. Test. Report.</span></p></blockquote><p><span>The skill behaves like a senior Flutter architect rather than an autonomous code generator.</span></p><h2><span>🎯 Why Offline-First Architecture?</span></h2><p><span>Traditional online-dependent applications often struggle when:</span></p><ul><li><p><span>Internet connectivity becomes unavailable.</span></p></li><li><p><span>API requests take too long.</span></p></li><li><p><span>Users need to create or update data without internet.</span></p></li><li><p><span>Applications lose pending changes after termination.</span></p></li><li><p><span>Local and remote data become inconsistent.</span></p></li><li><p><span>Synchronization creates duplicate records.</span></p></li><li><p><span>Multiple devices modify the same data.</span></p></li></ul><p><span>An offline-first architecture addresses these problems by making local storage the primary source for application data.</span></p><p><span>Users can continue working without an active internet connection, while synchronization happens when connectivity becomes available.</span></p><h2><span>✨ Key Features</span></h2>
Feature | Description
-- | --
Architecture Analysis | Inspects existing Flutter project architecture.
Database Recommendation | Evaluates suitable local databases.
Local-First Reads | Displays cached data immediately.
Offline CRUD | Supports offline create, read, update and delete.
Durable Outbox | Stores pending operations for synchronization.
Automatic Sync | Attempts synchronization when connectivity returns.
Manual Sync | Allows users to trigger synchronization.
Retry Mechanism | Handles temporary network failures.
Conflict Resolution | Supports multiple conflict-handling strategies.
Crash Recovery | Recovers interrupted synchronization operations.
Security Checks | Protects sensitive data and authentication tokens.
Migration Approval | Requires approval before architectural changes.
Testing | Validates offline and synchronization scenarios.

<h3><span>Verification commands</span></h3><pre><code><span>dart format .
flutter analyze
flutter test</span></code></pre><p><span>Scanner utilities:</span></p><pre><code><span>python skills/flutter-offline-first/scripts/scan_project.py &lt;project-root&gt;

python skills/flutter-offline-first/scripts/scan_storage.py &lt;project-root&gt;

python skills/flutter-offline-first/scripts/self_check.py</span></code></pre><p><span>The scanners provide analysis leads, not security certification or proof of production readiness.</span></p><h2><span>📁 Repository Structure</span></h2><pre><code><span>flutter-offline-first/
│
├── .github/
│
├── bin/
│   └── cli.mjs
│
├── skills/
│   └── flutter-offline-first/
│       ├── SKILL.md
│       ├── references/
│       ├── templates/
│       ├── scripts/
│       └── ...
│
├── install.cmd
├── install.ps1
├── install.py
├── install.sh
│
├── PRD.md
├── README.md
├── LICENSE
└── package.json</span></code></pre><p><span>The skill directory contains the main agent instructions, supporting reference material, templates, and scanner utilities.</span></p><p><span>The root-level installer provides the npm command-line installation experience.</span></p><h2><span>❓ Frequently Asked Questions</span></h2><h3><span>Does this skill create a new Flutter application?</span></h3><p><span>No. It analyzes and migrates existing Flutter applications.</span></p><h3><span>Does it force Drift on every project?</span></h3><p><span>No. Drift is the default recommendation, but the skill evaluates existing storage and project requirements.</span></p><h3><span>Will it rewrite my entire application?</span></h3><p><span>No. It follows incremental migration and preserves existing architecture wherever possible.</span></p><h3><span>Can my application work without internet?</span></h3><p><span>Yes, for the features implemented with local persistence and offline-capable operations.</span></p><h3><span>Does it support Riverpod and Bloc?</span></h3><p><span>Yes. It adapts to existing state-management solutions.</span></p><h3><span>Can I use Firebase or Supabase?</span></h3><p><span>Yes. The skill can work with existing Firebase, Supabase, and other supported backend</span></p><!--EndFragment-->
</body>
</html>