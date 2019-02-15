Currently we are migrating to *single file components* - due to multiple reasons:

- We want to reduce Fundamental Vue's dependencies (no more class components, no more property descriptors)
- We want to benefit from Vue's template compiler (`v-model`, `.sync`, …)
- We want Hot Module Replacement back

There are a few side goals that are not less important:

- Reduce the number of needed polyfills (`Symbol`, `Array.includes`, …).
- Remove the inline documentation from the production build (bundle size reduction).
- Make use of feature we could not use before (`v-model`, …) and further reduce the code size.

We are all working on the same branch. You can see the diff by going to [PR #137](https://github.com/SAP/fundamental-vue/pull/137) 

## Tasks

| Component/ Task| Description | Status | Assignee | Comments |
| ---- | --------- | -------- | ----- | ---- |
|Shell/ShellBar|| done | 🙉 Chris | |
|Layout/App| | done | 🙉  Chris | |
|Tree|not yet done - commented out| in process |Ramona | |
|TimePicker|migrated but broken| done | 🙉  Chris | |
|**Make Unit tests Great Again**|-|-|-|-|
|| Tests from A-D| done | | |
|| Tests for F  | done | | |
|| Tests from I-M | done | | |
|| Tests from M-S | done | | |
|| Tests from T-Z | done | | |
|Remove all usages of Symbol(…)| in progress | | |
|Array.includes removal| |done |Deeps🍕|
|Update New Component Guide|||||
|Tests for _Baseline.json|||||
|ClickAwayContainer component|| done |||
|Actually Remove Dependencies, deactivate JSX/TSX, remove typings | done ||||
|Check Webpack Report for production build|||||
|Remove dead code|||||
|Make Documentation nice again - the code is terrible atm|||||
|ValueToken.vue now needs another prop: the actual type not only the value |||||
|Update Component Documentation to include changes made PRs merged while the migration was/is ongoing|||| [@update changes](https://github.com/SAP/fundamental-vue/pull/138/files) |


