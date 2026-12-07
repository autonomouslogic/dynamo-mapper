Dynamo Mapper Changelog

## <small>3.0.5 (2026-12-07)</small>

* fix(deps): update all non-major dependencies (#192) ([b207c9e](https://github.com/autonomouslogic/dynamo-mapper/commit/b207c9e)), closes [#192](https://github.com/autonomouslogic/dynamo-mapper/issues/192)
* chore(deps): update plugin com.diffplug.spotless to v8.11.0 (#191) ([d44995c](https://github.com/autonomouslogic/dynamo-mapper/commit/d44995c)), closes [#191](https://github.com/autonomouslogic/dynamo-mapper/issues/191)

## [3.0.4](https://github.com/autonomouslogic/dynamo-mapper/compare/3.0.3...3.0.4) (2026-11-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#190](https://github.com/autonomouslogic/dynamo-mapper/issues/190)) ([0ec3bb1](https://github.com/autonomouslogic/dynamo-mapper/commit/0ec3bb11e4d18efc98d93c247a21aa02d946b06f))

## [3.0.3](https://github.com/autonomouslogic/dynamo-mapper/compare/3.0.2...3.0.3) (2026-10-24)


### Bug Fixes

* **deps:** update all non-major dependencies ([#185](https://github.com/autonomouslogic/dynamo-mapper/issues/185)) ([e3d9c57](https://github.com/autonomouslogic/dynamo-mapper/commit/e3d9c577f503eea042e279e60be4e2dd84a0647c))
* Restore integer to boolean decoding from 3.0.1 ([#187](https://github.com/autonomouslogic/dynamo-mapper/issues/187)) ([4da5e39](https://github.com/autonomouslogic/dynamo-mapper/commit/4da5e39cd48a482e381fc18e0b219c972f50c311))


### Documentation

* Readme ([afb213e](https://github.com/autonomouslogic/dynamo-mapper/commit/afb213e462125cf6caf810829aa1d145a23b39bf))
* Testing notes ([32632fc](https://github.com/autonomouslogic/dynamo-mapper/commit/32632fcacb7cfb545a9632f606bae32b4de8bf36))


### Miscellaneous Chores

* AGENTS.md ([091d2ec](https://github.com/autonomouslogic/dynamo-mapper/commit/091d2eca52292345e94e23be1875b7e487378ecc))
* **deps:** update dependency java-jdk to v25 ([#183](https://github.com/autonomouslogic/dynamo-mapper/issues/183)) ([11dc628](https://github.com/autonomouslogic/dynamo-mapper/commit/11dc628e9dd683990eaa8c2bfdef05fe7daba595))


### Tests

* Extra testing ([#189](https://github.com/autonomouslogic/dynamo-mapper/issues/189)) ([88340d5](https://github.com/autonomouslogic/dynamo-mapper/commit/88340d58c50740ff543155058066ff7320ed6794))
* Fixed test AWS credentials to work with assumed STS roles ([292f9df](https://github.com/autonomouslogic/dynamo-mapper/commit/292f9df0b01c6416c0af6745ced414804e27420f))


### Continuous Integration

* Matrix testing ([#188](https://github.com/autonomouslogic/dynamo-mapper/issues/188)) ([fcc9e37](https://github.com/autonomouslogic/dynamo-mapper/commit/fcc9e3774c437cc3d7a4d136c2b3df1ba7688348))

## [3.0.2](https://github.com/autonomouslogic/dynamo-mapper/compare/3.0.1...3.0.2) (2026-10-22)


### Bug Fixes

* Decode a decimal N without throwing NumberFormatException ([#186](https://github.com/autonomouslogic/dynamo-mapper/issues/186)) ([d5aa958](https://github.com/autonomouslogic/dynamo-mapper/commit/d5aa958ccce31af35a2e21bbc06d169b460e519c))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#182](https://github.com/autonomouslogic/dynamo-mapper/issues/182)) ([a88942b](https://github.com/autonomouslogic/dynamo-mapper/commit/a88942b78c5278872e53cd5cd7386512eff6baee))

## [3.0.1](https://github.com/autonomouslogic/dynamo-mapper/compare/3.0.0...3.0.1) (2026-09-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#181](https://github.com/autonomouslogic/dynamo-mapper/issues/181)) ([f11b1e9](https://github.com/autonomouslogic/dynamo-mapper/commit/f11b1e9bb3bedb8faa237046be020c92f3d2f8a6))


### Miscellaneous Chores

* **deps:** update actions/setup-java action to v6 ([#180](https://github.com/autonomouslogic/dynamo-mapper/issues/180)) ([68d68c8](https://github.com/autonomouslogic/dynamo-mapper/commit/68d68c815abff158b562f0dae1e6bd24bd01072a))

## [3.0.0](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.36...3.0.0) (2026-08-16)


### ⚠ BREAKING CHANGES

* require Class<T> in async batchGetItemFromKeyObjects (#179)
* Upgraded to Jackson 3 (#175)

### Features

* require Class<T> in async batchGetItemFromKeyObjects ([#179](https://github.com/autonomouslogic/dynamo-mapper/issues/179)) ([0ef2d68](https://github.com/autonomouslogic/dynamo-mapper/commit/0ef2d6800804bf60d4252af4069a3a00269f4ebe))
* Upgraded to Jackson 3 ([#175](https://github.com/autonomouslogic/dynamo-mapper/issues/175)) ([9510d15](https://github.com/autonomouslogic/dynamo-mapper/commit/9510d15a1a45979aff98d91fa11a6d3847206457))


### Documentation

* Badges ([#177](https://github.com/autonomouslogic/dynamo-mapper/issues/177)) ([017cce9](https://github.com/autonomouslogic/dynamo-mapper/commit/017cce991af4ee3d21e65a0540cd19967658a82e))
* Removed in-development notice [skip ci] ([dddb75c](https://github.com/autonomouslogic/dynamo-mapper/commit/dddb75c232173eea5b5bf1bf35f37446a813eef0))
* Updated Maven Central link [skip ci] ([a6fea28](https://github.com/autonomouslogic/dynamo-mapper/commit/a6fea282564eb9dc764b4cfcd8bdebb9b48943bb))


### Tests

* Coverage testing ([#178](https://github.com/autonomouslogic/dynamo-mapper/issues/178)) ([feff9e5](https://github.com/autonomouslogic/dynamo-mapper/commit/feff9e5ac5753bb126fc58e0cb5d484575ae457b))

## [2.1.36](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.35...2.1.36) (2026-08-15)


### Bug Fixes

* Decode v1 SDK booleans ([#176](https://github.com/autonomouslogic/dynamo-mapper/issues/176)) ([08b2762](https://github.com/autonomouslogic/dynamo-mapper/commit/08b27627187d353bd6162749db7df5e326fddf4e))

## [2.1.35](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.34...2.1.35) (2026-08-04)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.50.3 ([#174](https://github.com/autonomouslogic/dynamo-mapper/issues/174)) ([c6fdbc9](https://github.com/autonomouslogic/dynamo-mapper/commit/c6fdbc9fdb15af2f8018bdc68a8908e33247e599))

## [2.1.34](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.33...2.1.34) (2026-08-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#173](https://github.com/autonomouslogic/dynamo-mapper/issues/173)) ([7026769](https://github.com/autonomouslogic/dynamo-mapper/commit/702676947e0ed1ecc18b2c3945cd5f67867f1b7d))

## [2.1.33](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.32...2.1.33) (2026-07-07)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.47.0 ([#172](https://github.com/autonomouslogic/dynamo-mapper/issues/172)) ([657f07a](https://github.com/autonomouslogic/dynamo-mapper/commit/657f07a61703de339d2e970a85cf28ad1b11d05f))


### Miscellaneous Chores

* **deps:** update codecov/codecov-action action to v7 ([#168](https://github.com/autonomouslogic/dynamo-mapper/issues/168)) [skip release] ([57e490d](https://github.com/autonomouslogic/dynamo-mapper/commit/57e490d28325a4e8a4bd9495d2a20fe0faef3a93))

## [2.1.32](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.31...2.1.32) (2026-07-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#171](https://github.com/autonomouslogic/dynamo-mapper/issues/171)) ([4d5c7fe](https://github.com/autonomouslogic/dynamo-mapper/commit/4d5c7fe74f8b119d32870ad6aa2c5e7099e2d1e3))


### Miscellaneous Chores

* **deps:** update actions/cache action to v6 ([#170](https://github.com/autonomouslogic/dynamo-mapper/issues/170)) ([49237de](https://github.com/autonomouslogic/dynamo-mapper/commit/49237dea598466fa7c4bad9319f069f755ba89f3))
* **deps:** update actions/checkout action to v7 ([#169](https://github.com/autonomouslogic/dynamo-mapper/issues/169)) ([32f43c6](https://github.com/autonomouslogic/dynamo-mapper/commit/32f43c6d51c963cf1b1fa4c440f56f7776105c26))

## [2.1.31](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.30...2.1.31) (2026-06-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#167](https://github.com/autonomouslogic/dynamo-mapper/issues/167)) ([d87065f](https://github.com/autonomouslogic/dynamo-mapper/commit/d87065ff8bc4c99a23de11b0d0a19eee7ff4f64d))


### Continuous Integration

* Fixed release scripts ([23bb328](https://github.com/autonomouslogic/dynamo-mapper/commit/23bb328300b2b7625b1638785553105f426775ff))

## [2.1.30](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.29...2.1.30) (2026-05-05)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.44.1 ([#166](https://github.com/autonomouslogic/dynamo-mapper/issues/166)) ([443f08e](https://github.com/autonomouslogic/dynamo-mapper/commit/443f08e63dc7584196f25a39e2c7b8c3d0ff1b4a))

## [2.1.29](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.28...2.1.29) (2026-05-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#165](https://github.com/autonomouslogic/dynamo-mapper/issues/165)) ([0ae13ec](https://github.com/autonomouslogic/dynamo-mapper/commit/0ae13eccef05a6ba2ea0c671ab959f470ae2b7a4))

## [2.1.28](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.27...2.1.28) (2026-04-07)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.42.29 ([#164](https://github.com/autonomouslogic/dynamo-mapper/issues/164)) ([9dcfa47](https://github.com/autonomouslogic/dynamo-mapper/commit/9dcfa476e6c2bd20c4594cafa6c36a3fc2d15d16))

## [2.1.27](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.26...2.1.27) (2026-04-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#163](https://github.com/autonomouslogic/dynamo-mapper/issues/163)) ([f3e9a78](https://github.com/autonomouslogic/dynamo-mapper/commit/f3e9a78b60fb46273eb5eb19df808da476337a2f))

## [2.1.26](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.25...2.1.26) (2026-03-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#161](https://github.com/autonomouslogic/dynamo-mapper/issues/161)) ([fcf8fba](https://github.com/autonomouslogic/dynamo-mapper/commit/fcf8fbac4bf3f70e420037fdacaea7abb36cf5d0))

## [2.1.25](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.24...2.1.25) (2026-02-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#160](https://github.com/autonomouslogic/dynamo-mapper/issues/160)) ([4c2d963](https://github.com/autonomouslogic/dynamo-mapper/commit/4c2d963481f53ebb7203a79ce8c7f0529bfb4745))

## [2.1.24](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.23...2.1.24) (2026-01-06)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.41.2 ([#159](https://github.com/autonomouslogic/dynamo-mapper/issues/159)) ([7952857](https://github.com/autonomouslogic/dynamo-mapper/commit/7952857e26e10d8bedc921ff95f4f4e32ed0160b))

## [2.1.23](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.22...2.1.23) (2026-01-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#158](https://github.com/autonomouslogic/dynamo-mapper/issues/158)) ([3aeb2b2](https://github.com/autonomouslogic/dynamo-mapper/commit/3aeb2b2158a4f1b7098b3bdde695a461e44a846f))

## [2.1.22](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.21...2.1.22) (2025-12-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#156](https://github.com/autonomouslogic/dynamo-mapper/issues/156)) ([37a9b71](https://github.com/autonomouslogic/dynamo-mapper/commit/37a9b71b1fbf227056b309ae0b0e48e3e286a242))

## [2.1.21](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.20...2.1.21) (2025-11-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#154](https://github.com/autonomouslogic/dynamo-mapper/issues/154)) ([02af96f](https://github.com/autonomouslogic/dynamo-mapper/commit/02af96f9a5a7e2de6bd57984c2c9302952119963))

## [2.1.20](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.19...2.1.20) (2025-10-10)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.35.4 ([#153](https://github.com/autonomouslogic/dynamo-mapper/issues/153)) ([049d211](https://github.com/autonomouslogic/dynamo-mapper/commit/049d2114f11740c0f223ab5714343834ee04c6e9))

## [2.1.19](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.18...2.1.19) (2025-10-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#141](https://github.com/autonomouslogic/dynamo-mapper/issues/141)) ([474726a](https://github.com/autonomouslogic/dynamo-mapper/commit/474726a6f8b8922fd1a0f65e48945f6e81baf46f))
* **deps:** update junit-framework monorepo to v6 (major) ([#150](https://github.com/autonomouslogic/dynamo-mapper/issues/150)) ([f50a9e1](https://github.com/autonomouslogic/dynamo-mapper/commit/f50a9e159eb89d65214aaae2a4ed9d90dceceb1a))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v5 ([#143](https://github.com/autonomouslogic/dynamo-mapper/issues/143)) ([95ef775](https://github.com/autonomouslogic/dynamo-mapper/commit/95ef77519f4506175ca666682b636f3eceb65656))
* **deps:** update actions/setup-java action to v5 ([#147](https://github.com/autonomouslogic/dynamo-mapper/issues/147)) ([08d25e8](https://github.com/autonomouslogic/dynamo-mapper/commit/08d25e866916aa253b352233220a5ddd56e4fa75))
* **deps:** update amannn/action-semantic-pull-request action to v6 ([#145](https://github.com/autonomouslogic/dynamo-mapper/issues/145)) ([93c6400](https://github.com/autonomouslogic/dynamo-mapper/commit/93c64005087151ce6ef5a30465aa688f170e8f50))
* **deps:** update gradle to v9 ([#142](https://github.com/autonomouslogic/dynamo-mapper/issues/142)) ([4baae6c](https://github.com/autonomouslogic/dynamo-mapper/commit/4baae6c3e1609a780e91383b7b0b0efbebda1b54))
* **deps:** update plugin com.diffplug.spotless to v8 ([#148](https://github.com/autonomouslogic/dynamo-mapper/issues/148)) ([1db2bcc](https://github.com/autonomouslogic/dynamo-mapper/commit/1db2bcc527b6bb04bb4e5ba4c44fe74f4d9e9c03))
* **deps:** update plugin io.freefair.lombok to v9 ([#149](https://github.com/autonomouslogic/dynamo-mapper/issues/149)) ([208821c](https://github.com/autonomouslogic/dynamo-mapper/commit/208821ce2a89f949bde8f4cd00c46a4996e591e2))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v7 ([#146](https://github.com/autonomouslogic/dynamo-mapper/issues/146)) ([b9ab9a8](https://github.com/autonomouslogic/dynamo-mapper/commit/b9ab9a8394d60423d3efa2c69df85dceacbd7bf9))
* **deps:** Update to Java 17 ([#151](https://github.com/autonomouslogic/dynamo-mapper/issues/151)) ([e910a7f](https://github.com/autonomouslogic/dynamo-mapper/commit/e910a7ffe77a33f549155402f8234975819db22e))
* **deps:** Update to Java 17 ([#152](https://github.com/autonomouslogic/dynamo-mapper/issues/152)) ([e1bf0d1](https://github.com/autonomouslogic/dynamo-mapper/commit/e1bf0d1e4b8cdc8c579432d8332ef2da4e9f8fc9))

## [2.1.18](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.17...2.1.18) (2025-06-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#137](https://github.com/autonomouslogic/dynamo-mapper/issues/137)) ([893a7d6](https://github.com/autonomouslogic/dynamo-mapper/commit/893a7d699bae3074d19d50c833b719bf7e83f1f8))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#136](https://github.com/autonomouslogic/dynamo-mapper/issues/136)) ([b6a6601](https://github.com/autonomouslogic/dynamo-mapper/commit/b6a66015e1325d8a5e48a7ce15ef1506b72704ea))
* **deps:** update codecov/codecov-action action to v5 ([#135](https://github.com/autonomouslogic/dynamo-mapper/issues/135)) ([97babd4](https://github.com/autonomouslogic/dynamo-mapper/commit/97babd42b019aca6cdeee8f90b7a3ceed688ddf6))
* **deps:** update plugin com.diffplug.spotless to v7 ([#138](https://github.com/autonomouslogic/dynamo-mapper/issues/138)) ([eccffca](https://github.com/autonomouslogic/dynamo-mapper/commit/eccffca476bda8fdd0f6059256822d3be2cd029a))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v5 ([#140](https://github.com/autonomouslogic/dynamo-mapper/issues/140)) ([36c126f](https://github.com/autonomouslogic/dynamo-mapper/commit/36c126f3b673d82207361037814f0b9bb9488f47))

## [2.1.17](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.16...2.1.17) (2024-11-05)


### Bug Fixes

* **deps:** update dependency com.autonomouslogic.jacksonobjectstream:jackson-object-stream to v0.2.22 ([#134](https://github.com/autonomouslogic/dynamo-mapper/issues/134)) ([84c7af5](https://github.com/autonomouslogic/dynamo-mapper/commit/84c7af5caf9778bf2697eab0c853fd41da3c3cca))

## [2.1.16](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.15...2.1.16) (2024-11-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#133](https://github.com/autonomouslogic/dynamo-mapper/issues/133)) ([174636f](https://github.com/autonomouslogic/dynamo-mapper/commit/174636f9f88fc1678547b252b6c360818bdb86c7))

## [2.1.15](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.14...2.1.15) (2024-10-08)


### Bug Fixes

* **deps:** update all non-major dependencies to v2.28.17 ([#132](https://github.com/autonomouslogic/dynamo-mapper/issues/132)) ([35a5155](https://github.com/autonomouslogic/dynamo-mapper/commit/35a51555bd7f22259dc800bc0c3b7677f96ef32c))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#129](https://github.com/autonomouslogic/dynamo-mapper/issues/129)) ([4a95cac](https://github.com/autonomouslogic/dynamo-mapper/commit/4a95cac4e5df29f46f68d94720667a9641f00adc))
* **deps:** update all non-major dependencies ([#130](https://github.com/autonomouslogic/dynamo-mapper/issues/130)) ([67a2a89](https://github.com/autonomouslogic/dynamo-mapper/commit/67a2a893aa4c4bd98eee10faa8f65ebf5a25a7c4))
* **deps:** update all non-major dependencies ([#131](https://github.com/autonomouslogic/dynamo-mapper/issues/131)) ([902a5c5](https://github.com/autonomouslogic/dynamo-mapper/commit/902a5c5040f02e9a0e0b55d7ad1f91f33e801f06))
* **deps:** update plugin io.github.gradle-nexus.publish-plugin to v2 ([#122](https://github.com/autonomouslogic/dynamo-mapper/issues/122)) ([148eeb9](https://github.com/autonomouslogic/dynamo-mapper/commit/148eeb98ab2e8b46e927438cddbda2fd9b3168ca))

## [2.1.14](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.13...2.1.14) (2024-07-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#128](https://github.com/autonomouslogic/dynamo-mapper/issues/128)) ([459c458](https://github.com/autonomouslogic/dynamo-mapper/commit/459c458ed59b56ff221c9330a8d789cfc059e1ed))

## [2.1.13](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.12...2.1.13) (2024-07-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#127](https://github.com/autonomouslogic/dynamo-mapper/issues/127)) ([c88b113](https://github.com/autonomouslogic/dynamo-mapper/commit/c88b113716e805800936c1c73d3d7081c27beb35))

## [2.1.12](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.11...2.1.12) (2024-06-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#126](https://github.com/autonomouslogic/dynamo-mapper/issues/126)) ([d790762](https://github.com/autonomouslogic/dynamo-mapper/commit/d79076213c483bbfaa62e1f4b2086c5b563b22cf))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#125](https://github.com/autonomouslogic/dynamo-mapper/issues/125)) ([850821c](https://github.com/autonomouslogic/dynamo-mapper/commit/850821c73481809628e306dd47f12e266ef0bc53))

## [2.1.11](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.10...2.1.11) (2024-05-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#124](https://github.com/autonomouslogic/dynamo-mapper/issues/124)) ([40b2a7d](https://github.com/autonomouslogic/dynamo-mapper/commit/40b2a7de0db82793f95655f410da6772d76f78f7))

## [2.1.10](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.9...2.1.10) (2024-05-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#123](https://github.com/autonomouslogic/dynamo-mapper/issues/123)) ([f06aef9](https://github.com/autonomouslogic/dynamo-mapper/commit/f06aef9f0d3d0f892f0eab757ba21ed95a1b911c))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#121](https://github.com/autonomouslogic/dynamo-mapper/issues/121)) ([7df312c](https://github.com/autonomouslogic/dynamo-mapper/commit/7df312c298a3b32dbbb94b586351928b6c9ffcd9))

## [2.1.9](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.8...2.1.9) (2024-03-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#120](https://github.com/autonomouslogic/dynamo-mapper/issues/120)) ([f0148f6](https://github.com/autonomouslogic/dynamo-mapper/commit/f0148f64e6658c31503eae91b10e752f1d37199b))


### Miscellaneous Chores

* **deps:** update actions/cache action to v4 [skip release] ([#116](https://github.com/autonomouslogic/dynamo-mapper/issues/116)) ([221dd99](https://github.com/autonomouslogic/dynamo-mapper/commit/221dd99211c88ee87b6a5c811bcf4afc75a43345))
* **deps:** update codecov/codecov-action action to v4 [skip release] ([#118](https://github.com/autonomouslogic/dynamo-mapper/issues/118)) ([fc14892](https://github.com/autonomouslogic/dynamo-mapper/commit/fc1489237c231d7d9f8c3a5bd485a8cfe85b8ea2))
* **deps:** update dependency gradle to v8 [skip release] ([#95](https://github.com/autonomouslogic/dynamo-mapper/issues/95)) ([7e71df3](https://github.com/autonomouslogic/dynamo-mapper/commit/7e71df33f458529b7ba05f7a54483f8665317c7f))

## [2.1.8](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.7...2.1.8) (2024-02-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#119](https://github.com/autonomouslogic/dynamo-mapper/issues/119)) ([accbcb6](https://github.com/autonomouslogic/dynamo-mapper/commit/accbcb66d7011737aba87cae8109249d33d8362f))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v4 ([#105](https://github.com/autonomouslogic/dynamo-mapper/issues/105)) ([0002ee7](https://github.com/autonomouslogic/dynamo-mapper/commit/0002ee74ac7cd2d58fbbe1991f90ae505e069deb))
* **deps:** update actions/setup-java action to v4 ([#111](https://github.com/autonomouslogic/dynamo-mapper/issues/111)) ([deed2e7](https://github.com/autonomouslogic/dynamo-mapper/commit/deed2e7a009cda02ca265e60dd23cbefb82f3072))
* **deps:** update all non-major dependencies ([#115](https://github.com/autonomouslogic/dynamo-mapper/issues/115)) ([96e941c](https://github.com/autonomouslogic/dynamo-mapper/commit/96e941c285a0071be0f3c4d462fd6e685d2832b6))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v2 ([#108](https://github.com/autonomouslogic/dynamo-mapper/issues/108)) ([d36e378](https://github.com/autonomouslogic/dynamo-mapper/commit/d36e378726870666657b3721b2d1512e402b0bbf))
* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v3 ([#117](https://github.com/autonomouslogic/dynamo-mapper/issues/117)) ([bc43bac](https://github.com/autonomouslogic/dynamo-mapper/commit/bc43bacb4ec635b729b841bb9f005909c0a918e9))

## [2.1.7](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.6...2.1.7) (2023-12-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#114](https://github.com/autonomouslogic/dynamo-mapper/issues/114)) ([8c8717a](https://github.com/autonomouslogic/dynamo-mapper/commit/8c8717a8661f1c469249baee88725084c7855c5c))

## [2.1.6](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.5...2.1.6) (2023-12-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#112](https://github.com/autonomouslogic/dynamo-mapper/issues/112)) ([882db16](https://github.com/autonomouslogic/dynamo-mapper/commit/882db1629f4a8e22ef8340e63e98ab4e21ee24a2))


### Miscellaneous Chores

* **deps:** update plugin com.diffplug.spotless to v6.23.3 ([#113](https://github.com/autonomouslogic/dynamo-mapper/issues/113)) ([1a8f20c](https://github.com/autonomouslogic/dynamo-mapper/commit/1a8f20c5a330ad2921864dea850d6fbab159cad6))

## [2.1.5](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.4...2.1.5) (2023-11-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#110](https://github.com/autonomouslogic/dynamo-mapper/issues/110)) ([48a61d8](https://github.com/autonomouslogic/dynamo-mapper/commit/48a61d8a342683b67e45f908fcd8ff103c512290))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#109](https://github.com/autonomouslogic/dynamo-mapper/issues/109)) ([8888498](https://github.com/autonomouslogic/dynamo-mapper/commit/88884987d2e502bb9007192c5359478a12a0e7ce))

## [2.1.4](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.3...2.1.4) (2023-10-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#107](https://github.com/autonomouslogic/dynamo-mapper/issues/107)) ([dcefd30](https://github.com/autonomouslogic/dynamo-mapper/commit/dcefd3065b68e9e58256c0a9a289d38a11621200))

## [2.1.3](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.2...2.1.3) (2023-09-04)


### Bug Fixes

* **deps:** update all non-major dependencies ([#104](https://github.com/autonomouslogic/dynamo-mapper/issues/104)) ([c592cf3](https://github.com/autonomouslogic/dynamo-mapper/commit/c592cf3a21841d96df3db1e5abdc4e35fcf71248))

## [2.1.2](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.1...2.1.2) (2023-08-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#103](https://github.com/autonomouslogic/dynamo-mapper/issues/103)) ([a0bf7a4](https://github.com/autonomouslogic/dynamo-mapper/commit/a0bf7a42c6f248e2e29cbe3bf96cff96e7201f32))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#102](https://github.com/autonomouslogic/dynamo-mapper/issues/102)) ([56c01c5](https://github.com/autonomouslogic/dynamo-mapper/commit/56c01c5f4f010a61c534343ee9ef4bd8235a9599))

## [2.1.1](https://github.com/autonomouslogic/dynamo-mapper/compare/2.1.0...2.1.1) (2023-06-05)


### Bug Fixes

* **deps:** update all non-major dependencies ([#101](https://github.com/autonomouslogic/dynamo-mapper/issues/101)) ([0f9019d](https://github.com/autonomouslogic/dynamo-mapper/commit/0f9019d6a49673cd84d97ea26411c053419a7b9f))

## [2.1.0](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.5...2.1.0) (2023-05-31)


### Features

* Table name decorator ([#100](https://github.com/autonomouslogic/dynamo-mapper/issues/100)) ([5d99a3a](https://github.com/autonomouslogic/dynamo-mapper/commit/5d99a3a7edb7eef391ed49091b8d8ade36778f9f))


### Miscellaneous Chores

* **deps:** update plugin org.danilopianini.git-sensitive-semantic-versioning-gradle-plugin to v1 ([#92](https://github.com/autonomouslogic/dynamo-mapper/issues/92)) ([2997b3c](https://github.com/autonomouslogic/dynamo-mapper/commit/2997b3cb2b44c3c50803ae57c896f4ae178e9e3e))

## [2.0.5](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.4...2.0.5) (2023-05-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#99](https://github.com/autonomouslogic/dynamo-mapper/issues/99)) ([204ddd7](https://github.com/autonomouslogic/dynamo-mapper/commit/204ddd7d7461423a38df449a7f3affadd69477de))

## [2.0.4](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.3...2.0.4) (2023-04-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#98](https://github.com/autonomouslogic/dynamo-mapper/issues/98)) ([fd5c70a](https://github.com/autonomouslogic/dynamo-mapper/commit/fd5c70a8f7bc30018ccf94f9861d1afe4f4b52b2))

## [2.0.3](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.2...2.0.3) (2023-03-23)


### Bug Fixes

* **deps:** update dependency org.mockito:mockito-core to v5 ([#93](https://github.com/autonomouslogic/dynamo-mapper/issues/93)) ([ca3751e](https://github.com/autonomouslogic/dynamo-mapper/commit/ca3751edcfa403b66571b8ebe1579f6265de5c77))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#96](https://github.com/autonomouslogic/dynamo-mapper/issues/96)) ([9a8c2a4](https://github.com/autonomouslogic/dynamo-mapper/commit/9a8c2a4faa6c33956f5ff93b4259e4736dde02d0))
* **deps:** update plugin io.freefair.lombok to v8 ([#97](https://github.com/autonomouslogic/dynamo-mapper/issues/97)) ([1eba09d](https://github.com/autonomouslogic/dynamo-mapper/commit/1eba09deb5913285d4abad1ec79172ddc51e3450))

## [2.0.2](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.1...2.0.2) (2023-02-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#94](https://github.com/autonomouslogic/dynamo-mapper/issues/94)) ([844f2b1](https://github.com/autonomouslogic/dynamo-mapper/commit/844f2b1ad71ad074a6f0b21b80335ad9f17b2024))

## [2.0.1](https://github.com/autonomouslogic/dynamo-mapper/compare/2.0.0...2.0.1) (2023-01-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#91](https://github.com/autonomouslogic/dynamo-mapper/issues/91)) ([92b6af4](https://github.com/autonomouslogic/dynamo-mapper/commit/92b6af433ba60025a7381abab3fade8abcd05c9f))
* Fixed generic return on async primary key object ([#90](https://github.com/autonomouslogic/dynamo-mapper/issues/90)) ([ce13070](https://github.com/autonomouslogic/dynamo-mapper/commit/ce1307039c6bf4afdda977bf3a11b646c8d03859))


### Miscellaneous Chores

* Added Lombok generated annotations ([#86](https://github.com/autonomouslogic/dynamo-mapper/issues/86)) ([725822f](https://github.com/autonomouslogic/dynamo-mapper/commit/725822f44b6b94b75450650e29b6cdc03edaefe0))
* **deps:** update all non-major dependencies ([#82](https://github.com/autonomouslogic/dynamo-mapper/issues/82)) ([819b61c](https://github.com/autonomouslogic/dynamo-mapper/commit/819b61c6720a498e018ee71e822c55e0d669a1ac))


### Code Refactoring

* Code generation refactor ([#87](https://github.com/autonomouslogic/dynamo-mapper/issues/87)) ([2e8766f](https://github.com/autonomouslogic/dynamo-mapper/commit/2e8766f8b3b661956ce9a0bcbbceb000cadbad5c))
* Codegen refactor ([#80](https://github.com/autonomouslogic/dynamo-mapper/issues/80)) ([630777d](https://github.com/autonomouslogic/dynamo-mapper/commit/630777d8fad4b89cf1de10498dfead9f5c6f1d0e))


### Tests

* Fixed v2 compatibility testing ([#89](https://github.com/autonomouslogic/dynamo-mapper/issues/89)) ([8443499](https://github.com/autonomouslogic/dynamo-mapper/commit/8443499f3ff890beb9e54442d91f2396094dfd2d))
* More thorough integration testing ([#88](https://github.com/autonomouslogic/dynamo-mapper/issues/88)) ([5866ae9](https://github.com/autonomouslogic/dynamo-mapper/commit/5866ae9bf56cb4a4a9d211da788ca40dad6d4d78))
* More thorough integration testing ([#88](https://github.com/autonomouslogic/dynamo-mapper/issues/88)) ([f0e2fb1](https://github.com/autonomouslogic/dynamo-mapper/commit/f0e2fb13edf286800ea54bb636c1e0fc80bcae21))

## [2.0.0](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.23...2.0.0) (2022-12-04)


### ⚠ BREAKING CHANGES

* Renamed primary key and key object methods. (#75)
* Renamed @DynamoHashKey to @DynamoPrimaryKey. (#77)

### Features

* Batch gets ([#74](https://github.com/autonomouslogic/dynamo-mapper/issues/74)) ([7451d11](https://github.com/autonomouslogic/dynamo-mapper/commit/7451d113603f4116e81744dea62f46e826520686))
* Renamed @DynamoHashKey to @DynamoPrimaryKey. ([#77](https://github.com/autonomouslogic/dynamo-mapper/issues/77)) ([b6208c3](https://github.com/autonomouslogic/dynamo-mapper/commit/b6208c35763955584ad7394c7c68a969b8777656))
* Renamed primary key and key object methods. ([#75](https://github.com/autonomouslogic/dynamo-mapper/issues/75)) ([23880c0](https://github.com/autonomouslogic/dynamo-mapper/commit/23880c0b915bbe16574704d0296ab4e66cb78bb0))


### Bug Fixes

* Fixed batch get items from key objects. Added more testing. ([#79](https://github.com/autonomouslogic/dynamo-mapper/issues/79)) ([5ea7468](https://github.com/autonomouslogic/dynamo-mapper/commit/5ea746849e976dc22ccffada1bb358a00210f842))


### Documentation

* Readme. ([608bfb4](https://github.com/autonomouslogic/dynamo-mapper/commit/608bfb4e40b047cd725b65759708f2031ac21960))


### Continuous Integration

* Separated out codegen check ([#78](https://github.com/autonomouslogic/dynamo-mapper/issues/78)) ([3cb38a0](https://github.com/autonomouslogic/dynamo-mapper/commit/3cb38a0e8817451bd8ad4ddd1bf681bf7ca189df))

## [1.2.23](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.22...1.2.23) (2022-11-07)


### Bug Fixes

* **deps:** update all non-major dependencies ([#73](https://github.com/autonomouslogic/dynamo-mapper/issues/73)) ([ab193cc](https://github.com/autonomouslogic/dynamo-mapper/commit/ab193cca454e0870d4ec300fd5053b757eb77458))


### Miscellaneous Chores

* **deps:** update amannn/action-semantic-pull-request action to v5 ([#72](https://github.com/autonomouslogic/dynamo-mapper/issues/72)) ([57bd541](https://github.com/autonomouslogic/dynamo-mapper/commit/57bd541ec885b3e384c7553dcebdebffa1ba5ffa))

## [1.2.22](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.21...1.2.22) (2022-10-03)


### Bug Fixes

* **deps:** update all non-major dependencies ([#71](https://github.com/autonomouslogic/dynamo-mapper/issues/71)) ([acd597a](https://github.com/autonomouslogic/dynamo-mapper/commit/acd597af32bde2f2208fe13e3124e18e31145a89))


### Styles

* Spotless formatting ([#69](https://github.com/autonomouslogic/dynamo-mapper/issues/69)) ([074c86f](https://github.com/autonomouslogic/dynamo-mapper/commit/074c86f68683aca41959105aa55f915995424545))


### Continuous Integration

* Abort build of code changes ([#70](https://github.com/autonomouslogic/dynamo-mapper/issues/70)) ([f521a79](https://github.com/autonomouslogic/dynamo-mapper/commit/f521a791c630f9622c3a18a86b21747833993942))

## [1.2.21](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.20...1.2.21) (2022-09-23)


### Bug Fixes

* **deps:** update dependency software.amazon.awssdk:dynamodb to v2.17.279 ([#67](https://github.com/autonomouslogic/dynamo-mapper/issues/67)) ([6f680c2](https://github.com/autonomouslogic/dynamo-mapper/commit/6f680c23a4d23646a845040f76b169a1c7f9493f))


### Continuous Integration

* Removed custom package rules again. ([06ae913](https://github.com/autonomouslogic/dynamo-mapper/commit/06ae9138c5023fc90308975f933bcb0d50dd33cf))

## [1.2.20](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.19...1.2.20) (2022-09-21)


### Bug Fixes

* **deps:** update all non-major dependencies ([#66](https://github.com/autonomouslogic/dynamo-mapper/issues/66)) ([d72f880](https://github.com/autonomouslogic/dynamo-mapper/commit/d72f880d630d32d86eecec8b979dabfd2d3f30b0))

## [1.2.19](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.18...1.2.19) (2022-09-14)


### Bug Fixes

* **deps:** update all non-major dependencies ([#64](https://github.com/autonomouslogic/dynamo-mapper/issues/64)) ([d3963d6](https://github.com/autonomouslogic/dynamo-mapper/commit/d3963d6708ddce930d6e03007d25e7332767a03d))

## [1.2.18](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.17...1.2.18) (2022-09-13)


### Bug Fixes

* **deps:** update dependency software.amazon.awssdk:dynamodb to v2.17.272 ([#65](https://github.com/autonomouslogic/dynamo-mapper/issues/65)) ([a4b1c49](https://github.com/autonomouslogic/dynamo-mapper/commit/a4b1c49b0eef97816ec6fbc1aa43a33c3c4ad560))

## [1.2.17](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.16...1.2.17) (2022-09-07)


### Bug Fixes

* **deps:** update dependency software.amazon.awssdk:dynamodb to v2.17.267 ([#63](https://github.com/autonomouslogic/dynamo-mapper/issues/63)) ([d2f109b](https://github.com/autonomouslogic/dynamo-mapper/commit/d2f109b24ef46643321922b3402faea55e46a344))

## [1.2.16](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.15...1.2.16) (2022-09-06)


### Bug Fixes

* **deps:** update all non-major dependencies ([#62](https://github.com/autonomouslogic/dynamo-mapper/issues/62)) ([c6a5b66](https://github.com/autonomouslogic/dynamo-mapper/commit/c6a5b669a0004838c0f43fdf688333ff7be76617))


### Continuous Integration

* Changed DynamoDB update to fix scope. ([b1e851f](https://github.com/autonomouslogic/dynamo-mapper/commit/b1e851f3280ae97460dcc3a20a2c9a2bad5face8))

## [1.2.15](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.14...1.2.15) (2022-09-01)


### Bug Fixes

* **deps:** update all non-major dependencies ([#60](https://github.com/autonomouslogic/dynamo-mapper/issues/60)) ([4a11a77](https://github.com/autonomouslogic/dynamo-mapper/commit/4a11a7737e764ed1cae3ff091fdc65c4abc8379f))

## [1.2.14](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.13...1.2.14) (2022-08-31)


### Bug Fixes

* **deps:** update all non-major dependencies ([#59](https://github.com/autonomouslogic/dynamo-mapper/issues/59)) ([52ff931](https://github.com/autonomouslogic/dynamo-mapper/commit/52ff931d71a9263293c1a9537695a027e0d07453))


### Continuous Integration

* Another attempt at separated dependencies ([b0b90e8](https://github.com/autonomouslogic/dynamo-mapper/commit/b0b90e847a08f260a0c4ebe1bd33ee469869efcb))
* disabled auto-releases on dependency updates ([8277fb0](https://github.com/autonomouslogic/dynamo-mapper/commit/8277fb017b520c2fa1054212ffb996b1bdf0353e))
* Switched AWS match to pattern. [skip ci] ([a33d6bf](https://github.com/autonomouslogic/dynamo-mapper/commit/a33d6bf3675b145eb6ac52021e42a8b1b9280e47))
* v1 AWS SDK as test dependency [skip ci] ([73d0ff7](https://github.com/autonomouslogic/dynamo-mapper/commit/73d0ff7500683f4db0c528890e05f227665eea52))

## [1.2.13](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.12...1.2.13) (2022-08-23)


### Bug Fixes

* **deps:** update all non-major dependencies ([#58](https://github.com/autonomouslogic/dynamo-mapper/issues/58)) ([5584641](https://github.com/autonomouslogic/dynamo-mapper/commit/55846417f94062d6900bd6498922d9451b58fb18))


### Continuous Integration

* Switched to shared Renovte config [skip ci] ([f07588b](https://github.com/autonomouslogic/dynamo-mapper/commit/f07588b9222c902a199ff0d5d36b6ad43f5dbe49))


### Build System

* changed shared config repo name. ([8cd6a2b](https://github.com/autonomouslogic/dynamo-mapper/commit/8cd6a2b4484965cefb282839a16c054abb4e69df))

## [1.2.12](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.11...1.2.12) (2022-08-10)


### Miscellaneous Chores

* **deps:** update all non-major dependencies to v7.5.1 ([#56](https://github.com/autonomouslogic/dynamo-mapper/issues/56)) ([cb44465](https://github.com/autonomouslogic/dynamo-mapper/commit/cb444659eb888c64086f1199eff2512eba98d226))

## [1.2.11](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.10...1.2.11) (2022-08-02)


### Bug Fixes

* **deps:** update all non-major dependencies ([#55](https://github.com/autonomouslogic/dynamo-mapper/issues/55)) ([0982748](https://github.com/autonomouslogic/dynamo-mapper/commit/098274811a5ff7dd04ca169380900e17fb2bdda9))

## [1.2.10](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.9...1.2.10) (2022-07-29)


### Bug Fixes

* **deps:** update all non-major dependencies ([#54](https://github.com/autonomouslogic/dynamo-mapper/issues/54)) ([62f6b04](https://github.com/autonomouslogic/dynamo-mapper/commit/62f6b0444bb75676c785ffe81eac451850406d20))

## [1.2.9](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.8...1.2.9) (2022-07-20)


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#53](https://github.com/autonomouslogic/dynamo-mapper/issues/53)) ([d53b896](https://github.com/autonomouslogic/dynamo-mapper/commit/d53b896a003cfbe9fe4ab197792b4cfc6b40f099))

## [1.2.8](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.7...1.2.8) (2022-07-14)


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#52](https://github.com/autonomouslogic/dynamo-mapper/issues/52)) ([1a651d5](https://github.com/autonomouslogic/dynamo-mapper/commit/1a651d552a10840e19f1842c171d9fa1097eca75))

## [1.2.7](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.6...1.2.7) (2022-07-05)


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#51](https://github.com/autonomouslogic/dynamo-mapper/issues/51)) ([d8379b5](https://github.com/autonomouslogic/dynamo-mapper/commit/d8379b5ac74b714cd10ed133a687af483344dd76))

## [1.2.6](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.5...1.2.6) (2022-06-28)


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#50](https://github.com/autonomouslogic/dynamo-mapper/issues/50)) ([9ec63f5](https://github.com/autonomouslogic/dynamo-mapper/commit/9ec63f5555b92094d8df1e2affb12ba4770cb44e))

## [1.2.5](https://github.com/autonomouslogic/dynamo-mapper/compare/1.2.4...1.2.5) (2022-06-22)


### Continuous Integration

* fixed .releaserc with correct format, added a changelog, and added more sections for release notes. ([feaf7ed](https://github.com/autonomouslogic/dynamo-mapper/commit/feaf7ed67d7270fb7bf0169342083084fb12d5e3))
* Limit minor dependency updates to Mondays. ([f564c52](https://github.com/autonomouslogic/dynamo-mapper/commit/f564c521cfa92a9d87c673862d651a81698c5108))


### Miscellaneous Chores

* **deps:** update all non-major dependencies ([#49](https://github.com/autonomouslogic/dynamo-mapper/issues/49)) ([00d2db8](https://github.com/autonomouslogic/dynamo-mapper/commit/00d2db815193ff5315204c9629c9eb48739601d3))
