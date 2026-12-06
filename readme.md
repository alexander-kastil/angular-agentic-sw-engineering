# Angular Agentic Software Engineering with Claude Code & GitHub Copilot

Companion Material for Class Delivery by [Alexander Kastil](https://www.integrations.at/kontakt-impressum.aspx)

This workshop is for experienced Angular developers who want to master modern Angular development and learn to work with AI agents as a natural part of their daily workflow. Over twelve modules you will build real Angular v22 applications using standalone components, signal-based state, signal queries, and inject-based dependency injection throughout. Every concept is introduced through working demos that you can run, extend, and experiment with.

You start by setting up Claude Code and GitHub Copilot as your development partners, learning to write harness files, skills, subagents, and hooks that shape how these agents assist you across every module that follows. The tools and habits you establish here stay with you for the rest of the course, so agentic development is not a standalone topic but a way of working you bring to every subsequent module.

With your tooling in place, you move into Angular's reactive core. Signals are the primary state primitive in modern Angular, and you cover the complete API including `signal()`, `computed()`, `effect()`, `linkedSignal()`, and `model()`, together with `httpResource()`, resource `chain()`, streaming resources, and `debounced()` for declarative data loading. The component module then builds on that foundation with signal queries, modern control flow, content projection, directive composition, programmatic components, `@angular/aria`, and `@defer`.

Signal Forms introduce a schema-driven approach to form construction where field state is exposed as signals that wire directly into your templates, including `validateHttp`, `FormValueControl`, JSON-driven dynamic forms, and date validators. You then step into reactive programming with RxJS, covering flattening and combining strategies, error handling, custom operators, and the interop patterns that connect observables and signals in both directions.

Application-level state comes next with NgRx SignalStore. You build stores using `withState()`, `withComputed()`, `withMethods()`, and `withEntities()`, compose them with `withFeature` and `withProps`, extend resources, and use the events plugin. Advanced routing follows, covering functional guards, HTTP interceptors, signal-based resolvers, route inputs, `provideAppInitializer` with `injectAsync`, `animate.enter`/`animate.leave`, and view transitions.

The last modules focus on production quality. Testing with Vitest covers signal input tests, service tests, SignalStore tests, zoneless async testing, and Playwright, built around a demo where the agent writes the spec and a mutation round proves it. WebMCP then turns the application itself into something an agent can drive: seven demos expose a plain page, a signal, a component, a signal form, a SignalStore and the router as agent tools, and a suite that calls those tools the way an agent would. Optimization and compliance covers Lighthouse, Rolldown bundle optimization, `@defer` triggers, virtual scrolling, image optimization, WCAG 2.2 AA with `@angular/aria`, and a gate on the pull request. Hybrid rendering closes the Angular topics with server routes, `AngularNodeAppEngine`, incremental hydration, and the transfer cache. The course ends with an agentic DevOps track that deploys and verifies a real site.

By the end of the workshop you will have a thorough understanding of how modern Angular applications are structured and a set of agentic workflows that make you faster at building and maintaining them. The combination of deep Angular knowledge and effective AI collaboration is what this course is designed to give you.

## Duration

4.5 Days, 12 Modules

Four full days of 09:00 to 17:00 plus a closing half day, with one hour for lunch and two 15 minute breaks. That is 390 net minutes on days 1 to 4 and 195 on day 5, so 1755 minutes of class time in total.

## Audience

- Experienced Angular developers adopting modern Angular v22 patterns
- Teams migrating from legacy patterns to signals, Signal Forms, and NgRx SignalStore
- Developers seeking structured coverage of advanced routing, testing, performance, compliance, and SSR

## Prerequisites

- Solid experience with Angular (components, services, routing, forms)
- Familiarity with TypeScript and RxJS basics

## Modules and Schedule

<table>
<thead><tr><th align="left">Time</th><th align="left" width="100%">Session</th></tr></thead>
<tbody>
<tr><th colspan="2" align="left">Day 1</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:30</td><td valign="top">Welcome and environment setup</td></tr>
<tr><td valign="top">09:30&nbsp;to&nbsp;10:45</td><td valign="top"><b><a href="demos/01-agentic-dev/readme.md">Module 01: Agentic Angular Software Engineering</a></b><br>The Angular CLI MCP Server<br>Harness Files: CLAUDE.md, AGENTS.md, copilot-instructions.md<br>Angular Agent Skills<br>The Angular Expert Subagent<br>Hooks and Quality Gates</td></tr>
<tr><td valign="top">10:45&nbsp;to&nbsp;11:00</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">11:00&nbsp;to&nbsp;11:40</td><td valign="top">Lab: <a href="labs/lab-01/readme.md">Build the Secrets and Document Vault Workbench</a></td></tr>
<tr><td valign="top">11:40&nbsp;to&nbsp;12:40</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">12:40&nbsp;to&nbsp;14:55</td><td valign="top"><b><a href="demos/02-signals/readme.md">Module 02: Mastering Signals</a></b><br>Signals Fundamentals: signal(), computed(), effect()<br>Signal Patterns: inputs, model(), linkedSignal, equality<br>Async Signals: httpResource(), resource chain(), debounced()<br>@Service and injectAsync<br>Signals Tooling: the DevTools signal graph</td></tr>
<tr><td valign="top">14:55&nbsp;to&nbsp;15:10</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:10&nbsp;to&nbsp;15:50</td><td valign="top">Lab: <a href="labs/lab-02/readme.md">Load the Secrets of a List with Signals</a></td></tr>
<tr><td valign="top">15:50&nbsp;to&nbsp;17:00</td><td valign="top"><b><a href="demos/03-components/readme.md">Module 03: Component Composition and Signal Queries</a></b><br>Modern Template Syntax and Control Flow<br>Signal Queries: viewChild, viewChildren, contentChild, contentChildren<br>Content Projection, Directive Composition, Programmatic Components<br>Data Loading with resource() and @defer<br>Accessible Composition with @angular/aria<br>Component Antipatterns and Agent-Driven Refactoring</td></tr>
<tr><th colspan="2" align="left">Day 2</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:45</td><td valign="top"><b><a href="demos/03-components/readme.md">Module 03 continued: Component Composition and Signal Queries</a></b></td></tr>
<tr><td valign="top">09:45&nbsp;to&nbsp;10:20</td><td valign="top">Lab: <a href="labs/lab-03/readme.md">Compose the Workbench from Accessible Components</a></td></tr>
<tr><td valign="top">10:20&nbsp;to&nbsp;10:35</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">10:35&nbsp;to&nbsp;13:05</td><td valign="top"><b><a href="demos/04-signal-forms/readme.md">Module 04: Signal Forms</a></b><br>Signal Form Basics: form(), fields, submission<br>Validation: validators, validateHttp, validateAsync, validateStandardSchema<br>Error Handling with isSignalErrorState<br>Advanced: arrays, nested objects, dynamic forms<br>Signal Forms and Agents: AI-written tests</td></tr>
<tr><td valign="top">13:05&nbsp;to&nbsp;14:05</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">14:05&nbsp;to&nbsp;14:40</td><td valign="top">Lab: <a href="labs/lab-04/readme.md">Edit a Secret with a Signal Form</a></td></tr>
<tr><td valign="top">14:40&nbsp;to&nbsp;14:55</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">14:55&nbsp;to&nbsp;16:05</td><td valign="top"><b><a href="demos/05-reactive/readme.md">Module 05: RxJS Where It Still Matters</a></b><br>Subscribe vs Stream vs Signal<br>Flattening and Combining Strategies<br>Error Handling and Custom Operators<br>Signal Interop Both Ways, rxResource, debounce<br>Agent-Assisted RxJS to Signals Migration</td></tr>
<tr><td valign="top">16:05&nbsp;to&nbsp;16:35</td><td valign="top">Lab: <a href="labs/lab-05/readme.md">Upload, Export and Retry with RxJS</a></td></tr>
<tr><td valign="top">16:35&nbsp;to&nbsp;17:00</td><td valign="top"><b><a href="demos/06-ngrx-signals/readme.md">Module 06: State Management with NgRx SignalStore</a></b><br>SignalStore Fundamentals: withState(), withComputed(), withMethods()<br>Entity Management with withEntities()<br>Store Composition: signalMethod, withFeature, withProps<br>Resource Extensions and Linked State<br>The Events Plugin and Deep Signals</td></tr>
<tr><th colspan="2" align="left">Day 3</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;10:25</td><td valign="top"><b><a href="demos/06-ngrx-signals/readme.md">Module 06 continued: State Management with NgRx SignalStore</a></b></td></tr>
<tr><td valign="top">10:25&nbsp;to&nbsp;10:40</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">10:40&nbsp;to&nbsp;11:15</td><td valign="top">Lab: <a href="labs/lab-06/readme.md">Replace the Scattered Signals with a SignalStore</a></td></tr>
<tr><td valign="top">11:15&nbsp;to&nbsp;13:25</td><td valign="top"><b><a href="demos/07-routing-app-init/readme.md">Module 07: Advanced Routing and App Initialization</a></b><br>provideAppInitializer with injectAsync, @Service<br>Functional Guards, HTTP Interceptors, Error Handling<br>Signal-Based Resolvers and Route Inputs<br>animate.enter / animate.leave and View Transitions<br>Route-Driven SignalStore</td></tr>
<tr><td valign="top">13:25&nbsp;to&nbsp;14:25</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">14:25&nbsp;to&nbsp;15:00</td><td valign="top">Lab: <a href="labs/lab-07/readme.md">Put the Workbench State in the URL</a></td></tr>
<tr><td valign="top">15:00&nbsp;to&nbsp;15:15</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:15&nbsp;to&nbsp;17:00</td><td valign="top"><b><a href="demos/08-testing/readme.md">Module 08: Advanced Testing with Vitest and Playwright</a></b><br>Karma to Vitest Migration<br>Vitest Fundamentals: pipes, directives, services, components<br>Signal Inputs, Forms and Store Testing<br>Zoneless Async: whenStable, TestBed.tick, getLastFixture<br>Playwright Fundamentals<br>Agent-Written Specs, Proven by Mutation</td></tr>
<tr><th colspan="2" align="left">Day 4</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:25</td><td valign="top"><b><a href="demos/08-testing/readme.md">Module 08 continued: Advanced Testing with Vitest and Playwright</a></b></td></tr>
<tr><td valign="top">09:25&nbsp;to&nbsp;10:00</td><td valign="top">Lab: <a href="labs/lab-08/readme.md">Let the Agent Write the Specs and Prove Them by Mutation</a></td></tr>
<tr><td valign="top">10:00&nbsp;to&nbsp;10:15</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">10:15&nbsp;to&nbsp;11:25</td><td valign="top"><b><a href="demos/09-webmcp/readme.md">Module 09: WebMCP - The Agentic Web</a></b><br>A Counterpart Page for the Agent<br>Signals as WebMCP Tools<br>WebMCP in Components<br>A Signal Form as an Agent Tool<br>SignalStore Methods as Tools<br>Navigation Tools for the Agent<br>Testing WebMCP Tools End to End</td></tr>
<tr><td valign="top">11:25&nbsp;to&nbsp;11:55</td><td valign="top">Lab: <a href="labs/lab-09/readme.md">Expose the Workbench as Agent Tools</a></td></tr>
<tr><td valign="top">11:55&nbsp;to&nbsp;12:55</td><td valign="top"><i>Lunch</i></td></tr>
<tr><td valign="top">12:55&nbsp;to&nbsp;14:45</td><td valign="top"><b><a href="demos/10-optimize-compliance/readme.md">Module 10: Optimization and Compliance</a></b><br>Core Web Vitals Measurement with Lighthouse<br>Bundle Optimization with Rolldown and Budgets<br>@defer by Trigger, Zoneless, DevTools Profiling<br>Virtual Scrolling and Image Optimization<br>WCAG 2.2 AA with @angular/aria<br>Compliance Gates on the Pull Request</td></tr>
<tr><td valign="top">14:45&nbsp;to&nbsp;15:00</td><td valign="top"><i>Break</i></td></tr>
<tr><td valign="top">15:00&nbsp;to&nbsp;15:30</td><td valign="top">Lab: <a href="labs/lab-10/readme.md">Measure the Workbench and Gate What You Fixed</a></td></tr>
<tr><td valign="top">15:30&nbsp;to&nbsp;16:35</td><td valign="top"><b><a href="demos/11-ssr/readme.md">Module 11: Hybrid Rendering and Hydration</a></b><br>Server Routes with RenderMode and getPrerenderParams<br>Express 5 with AngularNodeAppEngine<br>Incremental Hydration and Hydrate Triggers<br>Transfer Cache with httpResource<br>CSR vs SSR Measured Delta</td></tr>
<tr><td valign="top">16:35&nbsp;to&nbsp;17:00</td><td valign="top"><i>Buffer</i></td></tr>
<tr><th colspan="2" align="left">Day 5</th></tr>
<tr><td valign="top">09:00&nbsp;to&nbsp;09:30</td><td valign="top">Lab: <a href="labs/lab-11/readme.md">Choose a Render Mode per Route</a></td></tr>
<tr><td valign="top">09:30&nbsp;to&nbsp;11:10</td><td valign="top"><b><a href="demos/12-agentic-devops/readme.md">Module 12: Agentic Angular DevOps</a></b><br>The Deployment Agent: Allowlists and Manifest<br>Bootstrapping and Hardening an Ubuntu Box<br>Multi-Stage Container serving with Caddy<br>DNS before the First ACME Attempt<br>Core Web Vitals and SEO Loop</td></tr>
<tr><td valign="top">11:10&nbsp;to&nbsp;11:45</td><td valign="top">Lab: <a href="labs/lab-12/readme.md">Deploy the Workbench to an Ubuntu Box over SSH</a></td></tr>
<tr><td valign="top">11:45&nbsp;to&nbsp;12:00</td><td valign="top">Wrap-up</td></tr>
<tr><td valign="top">12:00&nbsp;to&nbsp;12:15</td><td valign="top"><i>Buffer</i></td></tr>
</tbody>
</table>

Optional, outside the schedule: <a href="demos/13-oauth/readme.md">Module 13: OAuth for Angular</a>

## License & Re-Use

Copyright (c) 2026 Alexander Kastil / integrations.at. All rights reserved. These materials are proprietary and are **not** open-source or Creative Commons. Use is governed by the [LICENSE](LICENSE) file; the summary below is for convenience only and does not modify it.

- Personal Use only: a natural person may use the materials for their own private self-study, free of charge.
- Any use by or for a business, public body, school, university, association, or non-profit organization is prohibited without a paid written license. This includes learning partners, training providers, consultancies, and employers.
- Delivering the materials as a training, workshop, or course by any trainer or learning partner is prohibited without a paid written license, **whether the delivery is paid or free of charge, and whether the deliverer is for-profit or non-profit**.
- Redistribution, publication, hosting, and distribution of derivative works are not permitted.
- Governed by Austrian law; exclusive place of jurisdiction is Vienna, Austria (see the LICENSE for the full terms).

Participation in this project is also governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

For a commercial, non-profit, or training license, contact the author via [LinkedIn](https://www.linkedin.com/in/alexander-kastil/) or [email](mailto:alexander.kastil@integrations.at).

<br>

<p align="center">
  <a href="https://integrations.at/de/#ki-schulung">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="_images/footer-class-builder-dark.webp">
      <img src="_images/footer-class-builder-light.webp" width="100%" alt="Class Builder by integrations.at, part of the automated learning creation systems">
    </picture>
  </a>
</p>

<p align="center"><a href="https://integrations.at/de/#ki-schulung"><img src="_images/footer-facts.webp" width="100%" alt="Produced with Class Builder, part of the integrations.at automated learning creation systems. Any subject, any level: the same systems produce learning content on any subject and at any level. From guide to full course: a written guide or narrated slides, up to an on-demand course with quizzes and a final exam. Regenerated, not outdated: when the process behind a course changes, the systems regenerate its material."></a></p>

<p align="center"><img src="_images/footer-label-learning.webp" width="50%" alt="Learning"><img src="_images/footer-label-solutions.webp" width="50%" alt="Solutions"><a href="https://integrations.at/team-enablement/"><img src="_images/footer-link-1.webp" width="50%" alt="Learning: Training &amp; Team Enablement"></a><a href="https://integrations.at/knowledge-catalogue/"><img src="_images/footer-link-5.webp" width="50%" alt="Solutions: What We Build"></a><a href="https://integrations.at/team-enablement/in-depth-classes/"><img src="_images/footer-link-2.webp" width="50%" alt="Learning: Instructor-Led In-Depth Classes"></a><a href="https://integrations.at/ai-at-work/"><img src="_images/footer-link-6.webp" width="50%" alt="Solutions: AI at Work"></a><a href="https://integrations.at/team-enablement/course-production/"><img src="_images/footer-link-3.webp" width="50%" alt="Learning: E-Learning for Any Subject"></a><a href="https://integrations.at/agentic-engineering/"><img src="_images/footer-link-7.webp" width="50%" alt="Solutions: Agentic Engineering"></a><a href="https://integrations.at/team-enablement/agentic-educational-solutions/"><img src="_images/footer-link-4.webp" width="50%" alt="Learning: AI Tutors for Courses and Labs"></a><a href="https://integrations.at/enterprise-ai/"><img src="_images/footer-link-8.webp" width="50%" alt="Solutions: Enterprise AI"></a></p>

<p align="center">
  <br>
  <b>Your onboarding programme, product launch or compliance briefing as a class or course.</b>
  <br><br>
  <a href="https://integrations.at/about/#contact"><img src="_images/footer-send-request.webp" width="260" height="56" alt="Send a request"></a>
</p>
