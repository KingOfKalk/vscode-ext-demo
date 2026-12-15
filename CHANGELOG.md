# Changelog

## [0.2.5](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.2.4...v0.2.5) (2026-12-15)


### Chores

* **deps:** bump actions/setup-node from 7.1.0 to 7.2.0 in /.github/actions/setup in the github-actions group across 1 directory ([#42](https://github.com/KingOfKalk/vscode-ext-demo/issues/42)) ([91004ef](https://github.com/KingOfKalk/vscode-ext-demo/commit/91004ef43f7967c387cd08fa7ef27bfbb56e734a))

## [0.2.4](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.2.3...v0.2.4) (2026-11-26)


### Bug Fixes

* **live:** remove a breakpoint that is still on its way before continuing ([#40](https://github.com/KingOfKalk/vscode-ext-demo/issues/40)) ([9e2fd9f](https://github.com/KingOfKalk/vscode-ext-demo/commit/9e2fd9f666f716cdedf90038d223f76765f75494))


### Documentation

* **readme:** show how to demo the agent loop ([#37](https://github.com/KingOfKalk/vscode-ext-demo/issues/37)) ([84031c7](https://github.com/KingOfKalk/vscode-ext-demo/commit/84031c76af05b323d410e1c9f91d2db64657e37f))

## [0.2.3](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.2.2...v0.2.3) (2026-11-26)


### Tests

* **smoke:** check that the window is restored and the count is saved after a restart ([#33](https://github.com/KingOfKalk/vscode-ext-demo/issues/33)) ([d1987d0](https://github.com/KingOfKalk/vscode-ext-demo/commit/d1987d031f62d9c66c1f59ba6a5e0462bfc0e467))

## [0.2.2](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.2.1...v0.2.2) (2026-11-26)


### Documentation

* **agents:** use break well and test with the user's trigger ([#30](https://github.com/KingOfKalk/vscode-ext-demo/issues/30)) ([50c1dd2](https://github.com/KingOfKalk/vscode-ext-demo/commit/50c1dd2ba4247a72ae858973d90f7b779c83d068))

## [0.2.1](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.2.0...v0.2.1) (2026-11-26)


### Bug Fixes

* **window:** do not repeat the unchanged count to screen readers ([#26](https://github.com/KingOfKalk/vscode-ext-demo/issues/26)) ([ca2d394](https://github.com/KingOfKalk/vscode-ext-demo/commit/ca2d39456b18f53c6acc593911759c772474c8cb))
* work in untrusted folders ([#27](https://github.com/KingOfKalk/vscode-ext-demo/issues/27)) ([e119f30](https://github.com/KingOfKalk/vscode-ext-demo/commit/e119f3011c8653397cd1d073f91bb8c4912dc476))


### Tests

* **smoke:** read the window, the sidebar and the status bar ([#28](https://github.com/KingOfKalk/vscode-ext-demo/issues/28)) ([afd473c](https://github.com/KingOfKalk/vscode-ext-demo/commit/afd473cff8b34c3374ada77eff73cfa019796cbf))


### Continuous Integration

* **release:** run no auto-merged dev dependency in the package job ([#25](https://github.com/KingOfKalk/vscode-ext-demo/issues/25)) ([8ab1abd](https://github.com/KingOfKalk/vscode-ext-demo/commit/8ab1abdeca797e0afe60b381dfa2e025999d021b))

## [0.2.0](https://github.com/KingOfKalk/vscode-ext-demo/compare/v0.1.0...v0.2.0) (2026-11-25)


### Features

* add a Decrement button and command ([#17](https://github.com/KingOfKalk/vscode-ext-demo/issues/17)) ([4ee9313](https://github.com/KingOfKalk/vscode-ext-demo/commit/4ee93134b17f433ee1d26c4a0df1f3b1df7504a7))


### Documentation

* improve AGENTS.md from the first trial ([#20](https://github.com/KingOfKalk/vscode-ext-demo/issues/20)) ([842906d](https://github.com/KingOfKalk/vscode-ext-demo/commit/842906dcf8ae89217bbb65c572e222162d11f2fe))


### Chores

* **live:** end waits on the first event and small follow-ups ([#14](https://github.com/KingOfKalk/vscode-ext-demo/issues/14)) ([60c2b30](https://github.com/KingOfKalk/vscode-ext-demo/commit/60c2b306c2542cdba76b66d6f6e9f434e0f7f4fc))

## 0.1.0 (2026-11-25)


### Features

* add the counter window, sidebar, status bar and settings ([#9](https://github.com/KingOfKalk/vscode-ext-demo/issues/9)) ([f6da90c](https://github.com/KingOfKalk/vscode-ext-demo/commit/f6da90c566de36e5111e818885c4b1318f07ab40))
* add the live session for agents and F5 debugging ([#11](https://github.com/KingOfKalk/vscode-ext-demo/issues/11)) ([f23b85e](https://github.com/KingOfKalk/vscode-ext-demo/commit/f23b85e0d9ea401db70b977c3c4bc41c7057bb59))


### Bug Fixes

* **window:** replace a dead Demo window after an extension host restart ([#12](https://github.com/KingOfKalk/vscode-ext-demo/issues/12)) ([760506f](https://github.com/KingOfKalk/vscode-ext-demo/commit/760506f46eb891522bd9f3cae7a13ed387129a86))


### Build System

* scaffold the extension with CI and releases ([#7](https://github.com/KingOfKalk/vscode-ext-demo/issues/7)) ([c433fbb](https://github.com/KingOfKalk/vscode-ext-demo/commit/c433fbb46b22f87ff5719174e42e2a986ac71b3d))
