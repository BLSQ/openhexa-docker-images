# Changelog

## [1.19.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.19.0...1.19.1) (2026-12-30)


### Bug Fixes

* install Ubuntu security updates in the base image (CVE-2026-136270) ([#185](https://github.com/BLSQ/openhexa-docker-images/issues/185)) ([ce97381](https://github.com/BLSQ/openhexa-docker-images/commit/ce97381890c28b3b60daf0f008a0c69a6f768e53))
* remove "Copy Shareable Link" from JupyterLab (HEXA-1248) ([#178](https://github.com/BLSQ/openhexa-docker-images/issues/178)) ([90b79f3](https://github.com/BLSQ/openhexa-docker-images/commit/90b79f3c9d6e690c2dc787317138d80ea42034b7))

## [1.19.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.18.3...1.19.0) (2026-11-09)


### Features

* run pyspy along pipeline runs and upload the profile to the pipeline run (HEXA-1814) ([#165](https://github.com/BLSQ/openhexa-docker-images/issues/165)) ([4d66973](https://github.com/BLSQ/openhexa-docker-images/commit/4d66973a8301b1d4db2fcaa2f5c3a2c64a8d1978))

## [1.18.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.18.2...1.18.3) (2026-11-04)


### Miscellaneous

* **deps:** update dependency blsq/openhexa-sdk-r to v0.1.2 ([#174](https://github.com/BLSQ/openhexa-docker-images/issues/174)) ([4461b89](https://github.com/BLSQ/openhexa-docker-images/commit/4461b894f12975cbba89659b003d95253361213d))

## [1.18.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.18.1...1.18.2) (2026-11-02)


### Bug Fixes

* add context to headers urrllib and requests (HEXA-1877) ([#170](https://github.com/BLSQ/openhexa-docker-images/issues/170)) ([3612d24](https://github.com/BLSQ/openhexa-docker-images/commit/3612d24ad72b3b2199febadc2f39021b9dca5f40))

## [1.18.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.18.0...1.18.1) (2026-10-30)


### Bug Fixes

* auto import openhexa R client in notebooks ([#167](https://github.com/BLSQ/openhexa-docker-images/issues/167)) ([1592ba1](https://github.com/BLSQ/openhexa-docker-images/commit/1592ba162048b72d75831d54581a7c87084d0d1f))

## [1.18.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.11...1.18.0) (2026-10-29)


### Features

* add SDK R client ([#166](https://github.com/BLSQ/openhexa-docker-images/issues/166)) ([19ccbc6](https://github.com/BLSQ/openhexa-docker-images/commit/19ccbc6900843ff53141752abed1c6a340bf62ed))


### Bug Fixes

* **deps:** update dependency colorist to v1.8.15 ([#157](https://github.com/BLSQ/openhexa-docker-images/issues/157)) ([b756476](https://github.com/BLSQ/openhexa-docker-images/commit/b756476aeeb8e0a63741df948976c78b188d5e40))


### Miscellaneous

* Add support for Quarto markdown (HEXA-1800) ([#160](https://github.com/BLSQ/openhexa-docker-images/issues/160)) ([7608338](https://github.com/BLSQ/openhexa-docker-images/commit/7608338ab43ff2ebb17aa9afda3cf4e2ef329899))
* Improve tooling and testing strategies ([#161](https://github.com/BLSQ/openhexa-docker-images/issues/161)) ([50df0b8](https://github.com/BLSQ/openhexa-docker-images/commit/50df0b8f4beea9061dfb481c60db3984ee60fb8a))
* **makefile:** show help by default and echo all commands ([75e1ab1](https://github.com/BLSQ/openhexa-docker-images/commit/75e1ab10a723741db4c7d0ce2b861835ec22caf8))
* upgrade OH SDK version to 2.23.0 ([#164](https://github.com/BLSQ/openhexa-docker-images/issues/164)) ([99a1bb1](https://github.com/BLSQ/openhexa-docker-images/commit/99a1bb1794d5d880a26c7c625243c1ad15f5dcbc))

## [1.17.11](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.10...1.17.11) (2026-08-21)


### Miscellaneous

* Update OH SDK to 2.22.6 and toolbox to 2.11.3 ([#155](https://github.com/BLSQ/openhexa-docker-images/issues/155)) ([766d359](https://github.com/BLSQ/openhexa-docker-images/commit/766d3596d7934f2177e0d8920498484e6745f857))

## [1.17.10](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.9...1.17.10) (2026-07-24)


### Bug Fixes

* Correctly mount S3 buckets in JupyterHub (with FUSE) ([#153](https://github.com/BLSQ/openhexa-docker-images/issues/153)) ([5ac6126](https://github.com/BLSQ/openhexa-docker-images/commit/5ac6126dfcb7a1d1c0e19c8662f6f3f1084d7692))
* **deps:** update dependency colorist to v1.8.14 ([#145](https://github.com/BLSQ/openhexa-docker-images/issues/145)) ([f55aca9](https://github.com/BLSQ/openhexa-docker-images/commit/f55aca90f4ca8d88af5cb0d0eff7b9bf009ce60d))
* FUSE mount AWS/MinIO detection ([d7de345](https://github.com/BLSQ/openhexa-docker-images/commit/d7de3451f9ad0fe95ae44d36a1b4e2c0bd4cdbd1))
* S3 bucket mount, set the region ([fbca3c4](https://github.com/BLSQ/openhexa-docker-images/commit/fbca3c4fce633ca3ea86c32cc3a30fb51925a628))


### Miscellaneous

* **deps:** update actions/setup-python action to v7 ([#152](https://github.com/BLSQ/openhexa-docker-images/issues/152)) ([56dc607](https://github.com/BLSQ/openhexa-docker-images/commit/56dc607fc82f65ac03fbedfa42a41efa24c6cdf0))

## [1.17.9](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.8...1.17.9) (2026-07-07)


### Miscellaneous

* **deps:** update actions/checkout action to v7 ([#150](https://github.com/BLSQ/openhexa-docker-images/issues/150)) ([eaf2d5f](https://github.com/BLSQ/openhexa-docker-images/commit/eaf2d5f6f488edbdb27ba7e8631e00a6f92748d4))
* Update OH sdk and toolbox to 2.22.2 and 2.11.1 ([cf25885](https://github.com/BLSQ/openhexa-docker-images/commit/cf25885867a64ea93b32ede7a1738c99b5ebebe8))

## [1.17.8](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.7...1.17.8) (2026-06-08)


### Miscellaneous

* Upgrade blsq image to R 4.5 ([#148](https://github.com/BLSQ/openhexa-docker-images/issues/148)) ([3930fb1](https://github.com/BLSQ/openhexa-docker-images/commit/3930fb16eab520c132fd436da8b1564e367fa112))

## [1.17.7](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.6...1.17.7) (2026-06-05)


### Bug Fixes

* Out of memory when building blsq-r image (2nd try) (HEXA-1684) ([#146](https://github.com/BLSQ/openhexa-docker-images/issues/146)) ([d0623a1](https://github.com/BLSQ/openhexa-docker-images/commit/d0623a1b4b5965ac9e7ee8ead67dfdbb21096eff))

## [1.17.6](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.5...1.17.6) (2026-06-01)


### Bug Fixes

* revert 1.17.5 changes (blsq-r OOM rework + OH SDK 2.21.0/toolbox 2.11.0) due to regressions ([f467b77](https://github.com/BLSQ/openhexa-docker-images/commit/f467b77649d9b0caf562f108fe09e5943e7e12ac))

## [1.17.5](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.4...1.17.5) (2026-05-29)


### Bug Fixes

* Out of memory when building blsq-r image ([#142](https://github.com/BLSQ/openhexa-docker-images/issues/142)) ([189777b](https://github.com/BLSQ/openhexa-docker-images/commit/189777b04f215c77f8f8c1176970aa88cf81e5f3))


### Miscellaneous

* Update OH SDK to 2.21.0 and toolbox to 2.11.0 ([#140](https://github.com/BLSQ/openhexa-docker-images/issues/140)) ([488d6ad](https://github.com/BLSQ/openhexa-docker-images/commit/488d6adcb2f29d8cc0feb9997178aa8d71529118))

## [1.17.4](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.3...1.17.4) (2026-04-24)


### Miscellaneous

* **deps:** update googleapis/release-please-action action to v5 ([#137](https://github.com/BLSQ/openhexa-docker-images/issues/137)) ([a3aaeba](https://github.com/BLSQ/openhexa-docker-images/commit/a3aaeba2848fe237ab96a26e478e92bf9dbdb7b5))
* upgrade OH SDK to 2.20.0 ([#139](https://github.com/BLSQ/openhexa-docker-images/issues/139)) ([dbf24b3](https://github.com/BLSQ/openhexa-docker-images/commit/dbf24b3e0707e6a7efaa2ac8962c4825d396f3b4))

## [1.17.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.2...1.17.3) (2026-04-08)


### Bug Fixes

* **deps:** update dependency colorist to v1.8.13 ([#134](https://github.com/BLSQ/openhexa-docker-images/issues/134)) ([bf10399](https://github.com/BLSQ/openhexa-docker-images/commit/bf103999a7028b0ee0f09f3ab80109f77fb06ede))


### Miscellaneous

* **deps:** update dependency python to 3.14 ([#99](https://github.com/BLSQ/openhexa-docker-images/issues/99)) ([15d8fc7](https://github.com/BLSQ/openhexa-docker-images/commit/15d8fc78e1bdb0bbbaf4376b028c6ecca2054e74))
* upgrade sdk to 2.19.5 ([#136](https://github.com/BLSQ/openhexa-docker-images/issues/136)) ([767749b](https://github.com/BLSQ/openhexa-docker-images/commit/767749be165a0226f357da438b27ba998c030335))

## [1.17.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.1...1.17.2) (2026-03-10)


### Miscellaneous

* Add Claude Code and Gemini CLI to the blsq image ([#132](https://github.com/BLSQ/openhexa-docker-images/issues/132)) ([bcf1c79](https://github.com/BLSQ/openhexa-docker-images/commit/bcf1c796b9251a7b49f3a61acb7a31a3cf4e83c9))
* **deps:** update docker/build-push-action action to v7 ([#131](https://github.com/BLSQ/openhexa-docker-images/issues/131)) ([048f7e8](https://github.com/BLSQ/openhexa-docker-images/commit/048f7e852d0e0003b40553688842b143df388522))
* **deps:** update docker/login-action action to v4 ([#129](https://github.com/BLSQ/openhexa-docker-images/issues/129)) ([caf0c29](https://github.com/BLSQ/openhexa-docker-images/commit/caf0c295141c8535e2401b34114cf0dee5a4baf1))
* **deps:** update docker/setup-buildx-action action to v4 ([#130](https://github.com/BLSQ/openhexa-docker-images/issues/130)) ([946dfbf](https://github.com/BLSQ/openhexa-docker-images/commit/946dfbf275a94c1a18551b11feec22eb43db3b4c))

## [1.17.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.17.0...1.17.1) (2026-02-24)


### Miscellaneous

* Improve docker image building and tagging ([#126](https://github.com/BLSQ/openhexa-docker-images/issues/126)) ([015574f](https://github.com/BLSQ/openhexa-docker-images/commit/015574f9adc6a8b430656a95e30a1f9161d4bde6))
* Update base scipy-notebook and Conda and R packages (HEXA-1440) ([#128](https://github.com/BLSQ/openhexa-docker-images/issues/128)) ([785b6ab](https://github.com/BLSQ/openhexa-docker-images/commit/785b6abff71284b9b112400af9408486466ebc73))

## [1.17.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.5...1.17.0) (2026-02-18)


### Features

* Add support for mdbtools to blsq image ([#122](https://github.com/BLSQ/openhexa-docker-images/issues/122)) ([e162184](https://github.com/BLSQ/openhexa-docker-images/commit/e1621842e53619adbea9b2186cf166cfaade0068))


### Bug Fixes

* Pin gcsfuse version to 3.5.2 ([383979a](https://github.com/BLSQ/openhexa-docker-images/commit/383979ab37a18c16e1c974c1460f8e95b1bd6702))


### Miscellaneous

* **deps:** update actions/checkout action to v6 ([#123](https://github.com/BLSQ/openhexa-docker-images/issues/123)) ([66b453b](https://github.com/BLSQ/openhexa-docker-images/commit/66b453b10e95b3817c31c1a3aeae82eeb7f6afd9))
* **deps:** update dependency colorist to v1.8.11 ([#118](https://github.com/BLSQ/openhexa-docker-images/issues/118)) ([fb7dc93](https://github.com/BLSQ/openhexa-docker-images/commit/fb7dc93820623e05562c87539d033a8d538353b5))
* **deps:** update dependency colorist to v1.8.12 ([#125](https://github.com/BLSQ/openhexa-docker-images/issues/125)) ([a24e70d](https://github.com/BLSQ/openhexa-docker-images/commit/a24e70de011f278300baab9fba23a5eb0d51bea6))

## [1.16.5](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.4...1.16.5) (2025-11-28)


### Bug Fixes

* Docker build and push step ([#113](https://github.com/BLSQ/openhexa-docker-images/issues/113)) ([c7ee3b1](https://github.com/BLSQ/openhexa-docker-images/commit/c7ee3b1d80c14e4e3626d98b34368b294d68a8fc))

## [1.16.4](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.3...1.16.4) (2025-11-25)


### Miscellaneous

* Upgrade sdk to 2.15.2 ([a162ce4](https://github.com/BLSQ/openhexa-docker-images/commit/a162ce44f7759462ec03072a9dec7d52417e74c2))

## [1.16.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.2...1.16.3) (2025-11-17)


### Bug Fixes

* Scroll jumping issue in large notebooks ([#108](https://github.com/BLSQ/openhexa-docker-images/issues/108)) ([d2a14ea](https://github.com/BLSQ/openhexa-docker-images/commit/d2a14ea66760599199bc0db1c099223a8ccd45c2))


### Miscellaneous

* Update base image scipy-notebook to latest 2025-11-03 version ([#106](https://github.com/BLSQ/openhexa-docker-images/issues/106)) ([0bcb4c9](https://github.com/BLSQ/openhexa-docker-images/commit/0bcb4c95977e76a4f6e38972833b87f8077f310f))

## [1.16.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.1...1.16.2) (2025-10-28)


### Miscellaneous

* upgrade sdk to 2.15.1 ([#104](https://github.com/BLSQ/openhexa-docker-images/issues/104)) ([d8702e6](https://github.com/BLSQ/openhexa-docker-images/commit/d8702e67ac37029c896620bca6ab7ddd854ecc4b))

## [1.16.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.16.0...1.16.1) (2025-10-16)


### Bug Fixes

* Update release-please to take chores into account ([#102](https://github.com/BLSQ/openhexa-docker-images/issues/102)) ([0a44d80](https://github.com/BLSQ/openhexa-docker-images/commit/0a44d8097f8823e152401d150a143f79fd986b74))


### Miscellaneous

* Add duckdb 1.4.0 to base image ([#98](https://github.com/BLSQ/openhexa-docker-images/issues/98)) ([73ec959](https://github.com/BLSQ/openhexa-docker-images/commit/73ec959354e53a6335cc504c3c223ac22fc3f347))
* Move psycopg2 dependency to base image ([#95](https://github.com/BLSQ/openhexa-docker-images/issues/95)) ([55f411b](https://github.com/BLSQ/openhexa-docker-images/commit/55f411b3690333c290692480510b126b1efb2674))
* Update openhexa.sdk to 2.15.0 ([#101](https://github.com/BLSQ/openhexa-docker-images/issues/101)) ([a4343b0](https://github.com/BLSQ/openhexa-docker-images/commit/a4343b0ca3c741213496e1e4c8dfda738faa145c))

## [1.16.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.15.0...1.16.0) (2025-09-25)


### Features

* release trigger ([8c644fc](https://github.com/BLSQ/openhexa-docker-images/commit/8c644fc535ff062d0dc01c93fb99fc763aa525c0))

## [1.15.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.14.0...1.15.0) (2025-09-12)


### Miscellaneous Chores

* release 1.15.0 ([b29f727](https://github.com/BLSQ/openhexa-docker-images/commit/b29f7273483987ee21e1155c9349971ad567c982))

## [1.14.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.13.0...1.14.0) (2025-09-12)


### Miscellaneous Chores

* release 1.14.0 ([b2ef3fd](https://github.com/BLSQ/openhexa-docker-images/commit/b2ef3fd6afe3cdf78f5b90ecbbbccf0bce4196a8))

## [1.13.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.12.0...1.13.0) (2025-09-10)


### Features

* **sdk:** upgrade sdk version ([217ecb3](https://github.com/BLSQ/openhexa-docker-images/commit/217ecb3ec88cc22a28c0296bf821bf483326d2b8))

## [1.12.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.11.0...1.12.0) (2025-07-17)


### Features

* set PROJ_LIB env variable ([#87](https://github.com/BLSQ/openhexa-docker-images/issues/87)) ([47c4b05](https://github.com/BLSQ/openhexa-docker-images/commit/47c4b05703467a72c216f11f2bcb66e8123abd97))

## [1.11.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.10.0...1.11.0) (2025-06-30)


### Features

* upgrade toolbox to v2.8.2 ([0550046](https://github.com/BLSQ/openhexa-docker-images/commit/05500461aa7f3bde1d93f9165f0fa2f70c320739))

## [1.10.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.9.0...1.10.0) (2025-06-06)


### Features

* **Storage:** Support Azure Blob Storage ([#84](https://github.com/BLSQ/openhexa-docker-images/issues/84)) ([fa3ae03](https://github.com/BLSQ/openhexa-docker-images/commit/fa3ae03bf9fc3aa4c2fcc33563253d1015135882))


### Bug Fixes

* R use only conda ([180d1ea](https://github.com/BLSQ/openhexa-docker-images/commit/180d1ea1deb9e71a224fffe4f10201d823c98c59))

## [1.9.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.8.3...1.9.0) (2025-04-29)


### Features

* **blsq-r:** add arrow to package list ([ae7fcf3](https://github.com/BLSQ/openhexa-docker-images/commit/ae7fcf39afed702393f2ba763ababd7dff7b7d4c))

## [1.8.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.8.2...1.8.3) (2025-04-15)


### Miscellaneous Chores

* release 1.8.3 ([90ea48f](https://github.com/BLSQ/openhexa-docker-images/commit/90ea48f605895fc08e79adccaa62690243f45a7e))

## [1.8.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.8.1...1.8.2) (2025-04-14)


### Bug Fixes

* **blsq-r:** adds ikernel to blsq-r image ([3fc1f93](https://github.com/BLSQ/openhexa-docker-images/commit/3fc1f931908ffe274090cf9245115d6767758e5c))

## [1.8.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.8.0...1.8.1) (2025-04-08)


### Bug Fixes

* locks package versions for OpenHexa dependencies, adds apiweek ([1e3f4a6](https://github.com/BLSQ/openhexa-docker-images/commit/1e3f4a6c5a8282cb84780494b929cba05cb005db))

## [1.8.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.7.3...1.8.0) (2025-03-11)


### Features

* Update openhexa.sdk & openehxa.toolbox to their latest major versions ([a1a33db](https://github.com/BLSQ/openhexa-docker-images/commit/a1a33db0a1a7b0708cf8e9a0aaa8b3699629e6a6))

## [1.7.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.7.2...1.7.3) (2025-03-03)


### Release

* 1.7.3 ([79f331a](https://github.com/BLSQ/openhexa-docker-images/commit/79f331ac1fde1dc500f6966f9154f92238d813ff))
* 1.7.3 ([e526bcd](https://github.com/BLSQ/openhexa-docker-images/commit/e526bcd61680e378450bd678859fbbf428ac658e))
* 1.7.3 ([11bf446](https://github.com/BLSQ/openhexa-docker-images/commit/11bf446b356fbaa4166e10d22126a822c87e487c))

## [1.7.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.7.1...1.7.2) (2025-02-27)


### Bug Fixes

* Try to use binaries to install cran packages (instead of building them from source ([36a376c](https://github.com/BLSQ/openhexa-docker-images/commit/36a376c23c2a045dd6cd265903250ba470af7619))

## [1.7.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.7.0...1.7.1) (2025-02-25)


### Miscellaneous Chores

* **release:** Release v1.7.1 ([0918d71](https://github.com/BLSQ/openhexa-docker-images/commit/0918d7137500af332d6b2d8e830cd130e202991f))

## [1.7.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.6.2...1.7.0) (2025-02-24)


### Features

* **Blsq:** update blsq image ([#65](https://github.com/BLSQ/openhexa-docker-images/issues/65)) ([75e0c98](https://github.com/BLSQ/openhexa-docker-images/commit/75e0c983b9248ed6fc183876b5c9878d3a536a7f))


### Bug Fixes

* Also set conda ownership to jovyan in the blsq image ([a3da822](https://github.com/BLSQ/openhexa-docker-images/commit/a3da8228c2bedd10eb8d2c184fc8ea3b07302b27))
* **blsq-r:** Conda reports a problem when installing 3 deps. Commenting them for now ([5ea171f](https://github.com/BLSQ/openhexa-docker-images/commit/5ea171f439f107d2459dbef0cfd0fb5d4f035fe5))
* chown /opt/conda to jovyan ([8dd88b1](https://github.com/BLSQ/openhexa-docker-images/commit/8dd88b17d1c47f8e78c648e2fc8ad2549a5a1c11))
* **R:** XML deps were missing in order to install "malariaAtlas" ([#70](https://github.com/BLSQ/openhexa-docker-images/issues/70)) ([0b832b0](https://github.com/BLSQ/openhexa-docker-images/commit/0b832b030e28e6528adfc1f6dc93c79850f6f506))

## [1.6.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.6.1...1.6.2) (2024-12-16)


### Bug Fixes

* **Conda:** Install all conda packages with non-root user ([ae34cdf](https://github.com/BLSQ/openhexa-docker-images/commit/ae34cdf1b765f1f766c8c273afea574eeb49b131))
* **pip:** Do not install deps in user space ([39cf14d](https://github.com/BLSQ/openhexa-docker-images/commit/39cf14d231937d9d1e303d3642a71923dc206588))

## [1.6.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.6.0...1.6.1) (2024-12-16)


### Bug Fixes

* **requirements:** Install packages in user space ([6debe51](https://github.com/BLSQ/openhexa-docker-images/commit/6debe51e4340c08877b82da6d11fe61a4a9552f5))

## [1.6.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.5.0...1.6.0) (2024-12-09)


### Features

* update openhexa.sdk & openhexa.toolbox ([52f993f](https://github.com/BLSQ/openhexa-docker-images/commit/52f993f92537a8141ce58106e4218eb153f46fc9))


### Bug Fixes

* Add bioconda as a channel to use ([#64](https://github.com/BLSQ/openhexa-docker-images/issues/64)) ([9d0c4ca](https://github.com/BLSQ/openhexa-docker-images/commit/9d0c4cae87f7a719796c0928b279211cc1639cee))

## [1.5.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.4.6...1.5.0) (2024-12-02)


### Features

* **Blsq:** add ruff linter to blsq image ([#60](https://github.com/BLSQ/openhexa-docker-images/issues/60)) ([bccf4ba](https://github.com/BLSQ/openhexa-docker-images/commit/bccf4baa56fafd64393a9ed76f24f096e5e19adb))
* **Docker:** create a custom R image ([#57](https://github.com/BLSQ/openhexa-docker-images/issues/57)) ([63dae52](https://github.com/BLSQ/openhexa-docker-images/commit/63dae522c214c6d535b84655f8e37a89738aa965))

## [1.4.6](https://github.com/BLSQ/openhexa-docker-images/compare/1.4.5...1.4.6) (2024-11-20)


### Bug Fixes

* set the USER for the blsq image; remove g+w on the wrap_up.py & merge install.packages together ([456febf](https://github.com/BLSQ/openhexa-docker-images/commit/456febf65c7a6397a77c62d5ce1566ca7633ccaf))

## [1.4.5](https://github.com/BLSQ/openhexa-docker-images/compare/1.4.4...1.4.5) (2024-11-15)


### Miscellaneous Chores

* Release 1.4.5 ([9df8117](https://github.com/BLSQ/openhexa-docker-images/commit/9df81172454bce133d437ff270aa9eb4b50e5d47))

## [1.4.4](https://github.com/BLSQ/openhexa-docker-images/compare/1.4.3...1.4.4) (2024-10-16)


### Bug Fixes

* **FS:** Change owner of the /home/hexa/workspace folder to jovyan since it's created as root from K8S ([#54](https://github.com/BLSQ/openhexa-docker-images/issues/54)) ([9bb8936](https://github.com/BLSQ/openhexa-docker-images/commit/9bb89362f898ca7f0c6434f756916919932e697a))
* **fuse:** Workspace directory was not writeable by the user ([68abc78](https://github.com/BLSQ/openhexa-docker-images/commit/68abc782e937a0228f7c3fdf679533519614585e))
* **Pipelines:** print exception traceback ([#56](https://github.com/BLSQ/openhexa-docker-images/issues/56)) ([a13ac4d](https://github.com/BLSQ/openhexa-docker-images/commit/a13ac4d88312a53860432075e4bd5e6e483384f0))

## [1.4.3](https://github.com/BLSQ/openhexa-docker-images/compare/v1.4.2...1.4.3) (2024-09-05)


### Bug Fixes

* Try to fix release-please to generate tags without v ([96f2fcd](https://github.com/BLSQ/openhexa-docker-images/commit/96f2fcd9f52919d6722207ed9e26af41e6878c35))

## [1.4.2](https://github.com/BLSQ/openhexa-docker-images/compare/v1.4.1...v1.4.2) (2024-09-05)


### Bug Fixes

* Put back the include-v-in-tag ([055d28f](https://github.com/BLSQ/openhexa-docker-images/commit/055d28f96bff48effee1056aa470a8a09a9d6230))
* Remove the 'v' in front the tag (temporary solution the time release-please works as expected) ([98ccbb7](https://github.com/BLSQ/openhexa-docker-images/commit/98ccbb77ed717cdacde389d1449096d371573602))
* set the 'simple' release-type & remove include-v-in-tag that has 'false' as the default ([42fc5d6](https://github.com/BLSQ/openhexa-docker-images/commit/42fc5d6ef898132ec3f587a9c4b863ef07fb971b))

## [1.4.1](https://github.com/BLSQ/openhexa-docker-images/compare/v1.4.0...v1.4.1) (2024-09-05)


### Bug Fixes

* **ci:** Fix release-please configuration ([691b2ff](https://github.com/BLSQ/openhexa-docker-images/commit/691b2fff5edd42061e174b22152aa7c136246cc7))

## [1.4.0](https://github.com/BLSQ/openhexa-docker-images/compare/v1.3.9...v1.4.0) (2024-09-03)


### Miscellaneous Chores

* release 1.4.0 ([7554d1a](https://github.com/BLSQ/openhexa-docker-images/commit/7554d1ab09e739e0cc67a03dd5de8860398553e5))

## [1.3.9](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.8...v1.3.9) (2024-08-22)


### Bug Fixes

* **docker:** Build images using the default docker driver ([f4dfbed](https://github.com/BLSQ/openhexa-docker-images/commit/f4dfbedc63fc9e2a2a3d3d570c8b5aefe331ab5f))
* **docker:** load the base image in docker ([a48f704](https://github.com/BLSQ/openhexa-docker-images/commit/a48f7042f0072aec67fc929a8d20d5079690d4d9))
* **Notebook:** point to workspace directory as root directory ([#41](https://github.com/BLSQ/openhexa-docker-images/issues/41)) ([b7c8fd9](https://github.com/BLSQ/openhexa-docker-images/commit/b7c8fd9c73ff46344c7b06b77abbbcbc11ad313c))
* try to disable docker cache to not have awscli in the image ([#47](https://github.com/BLSQ/openhexa-docker-images/issues/47)) ([c023ef2](https://github.com/BLSQ/openhexa-docker-images/commit/c023ef22672ba0a97bcf8da7811c83137b5c8f7e))
* use the local registry (try at least) ([b80b116](https://github.com/BLSQ/openhexa-docker-images/commit/b80b116d1207438d7e3372086df76bd9b3c0c1a4))

## [1.3.8](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.7...1.3.8) (2024-06-25)


### Miscellaneous

* Add renovate.json ([#35](https://github.com/BLSQ/openhexa-docker-images/issues/35)) ([8a85f78](https://github.com/BLSQ/openhexa-docker-images/commit/8a85f78087f7caa16c2abf4d98644e46b00c389e))
* **deps:** update actions/checkout action to v4 ([#36](https://github.com/BLSQ/openhexa-docker-images/issues/36)) ([b6befe2](https://github.com/BLSQ/openhexa-docker-images/commit/b6befe24cfd8f1efa59c020ea603a0a0911e7f1b))
* **deps:** update docker/build-push-action action to v6 ([#38](https://github.com/BLSQ/openhexa-docker-images/issues/38)) ([c81065b](https://github.com/BLSQ/openhexa-docker-images/commit/c81065b44ede5394bfc0a9c6467212d61c8d3d0c))

## [1.3.7](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.6...1.3.7) (2024-06-25)


### Bug Fixes

* **SDK:** Upgrade openehxa.sdk to latest version to fix connections ([3ff4db5](https://github.com/BLSQ/openhexa-docker-images/commit/3ff4db5deb79bdcae55f7fed53d4971c049cdb9f))

## [1.3.6](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.5...1.3.6) (2024-06-24)


### Bug Fixes

* **Dockerfile:** use conda for internal ([#32](https://github.com/BLSQ/openhexa-docker-images/issues/32)) ([8811841](https://github.com/BLSQ/openhexa-docker-images/commit/8811841dd8872f6453720b8b7d7cc8dfd82a4628))

## [1.3.5](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.4...1.3.5) (2024-06-14)


### Miscellaneous

* Move libraries from base to the others ([#31](https://github.com/BLSQ/openhexa-docker-images/issues/31)) ([3ad0d01](https://github.com/BLSQ/openhexa-docker-images/commit/3ad0d0104c6b65172567147558d85b440608b15b))
* Release 1.3.5 ([43049ed](https://github.com/BLSQ/openhexa-docker-images/commit/43049edcdb37d924b5f8ac7cc89c41a4fbc50533))

## [1.3.4](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.3...1.3.4) (2024-06-10)


### Bug Fixes

* Use conda instead of pip to install requirements.txt ([dc2f430](https://github.com/BLSQ/openhexa-docker-images/commit/dc2f4309e1826f33e080eb30948e583abd37c284))

## [1.3.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.2...1.3.3) (2024-06-05)


### Bug Fixes

* **Pipeline:** Try..catch around the pipeline execution to catch all errors that can occur and exit the program with an error ([fc0da2a](https://github.com/BLSQ/openhexa-docker-images/commit/fc0da2a3bdf380fc65ff6a252f0eb394db3e8849))
* The pipeline job is not stopped in case of error ([#27](https://github.com/BLSQ/openhexa-docker-images/issues/27)) ([1ee95b8](https://github.com/BLSQ/openhexa-docker-images/commit/1ee95b812cfabc941ce0b000a61a60633519f129))


### Miscellaneous

* Add a wildcard for the patch number of openhexa.toolbox ([3d13ef9](https://github.com/BLSQ/openhexa-docker-images/commit/3d13ef94fea6098cc37a683de5d2449839c7cf8f))
* Removing the fuse unmount (done by the system) ([9c57eb6](https://github.com/BLSQ/openhexa-docker-images/commit/9c57eb6c0b9da690bfd6d59246d4f3911d5ceab5))

## [1.3.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.1...1.3.2) (2024-05-28)


### Bug Fixes

* Set PYTHONUNBUFFERED to send to stdout & stderr directly ([3041386](https://github.com/BLSQ/openhexa-docker-images/commit/30413863015a2640f565f48479dd5c47f8cda66e))

## [1.3.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.3.0...1.3.1) (2024-05-27)


### Bug Fixes

* **pipelines:** Local pipelines run without a token or a server url ([1eb50ad](https://github.com/BLSQ/openhexa-docker-images/commit/1eb50ad7879178759225cbc2b6c2db0e7d04fe8f))


### Miscellaneous

* **Dockerfile:** Remove the cache for apt-get to not rebuild the packages ([4276831](https://github.com/BLSQ/openhexa-docker-images/commit/427683108f61d56ff3ec34f12de835d525a24e47))
* **Pipeline:** Refactor main function ([524a29d](https://github.com/BLSQ/openhexa-docker-images/commit/524a29dba5aa18185c3cc996a9781da100b32d24))

## [1.3.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.10...1.3.0) (2024-05-17)


### Features

* run notebook as pipeline ([#23](https://github.com/BLSQ/openhexa-docker-images/issues/23)) ([8eb87c6](https://github.com/BLSQ/openhexa-docker-images/commit/8eb87c6b134ab3140a132846b1c34c748b0b6389))

## [1.2.10](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.9...1.2.10) (2024-04-10)


### Miscellaneous

* Add a stub file to warn users about the home folder ([d72e488](https://github.com/BLSQ/openhexa-docker-images/commit/d72e488137341492914efc04b564b83b987dc02c))
* Add a stub file to warn users about the home folder ([#21](https://github.com/BLSQ/openhexa-docker-images/issues/21)) ([078a29a](https://github.com/BLSQ/openhexa-docker-images/commit/078a29a9e11e01579a4c6f3c27ea591a0f7dbd17))
* **docker:** Set the openhexa.sdk version to install to 0.1.* ([3cf2da8](https://github.com/BLSQ/openhexa-docker-images/commit/3cf2da832295b46a6c0297cfa3ca7afdb2ce2ca1))

## [1.2.9](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.8...1.2.9) (2024-04-09)


### Bug Fixes

* **sdk:** Update the version of the openhexa sdk used in images ([bdcc37b](https://github.com/BLSQ/openhexa-docker-images/commit/bdcc37bf5deec340767492c1ce88055e3bbb6bea))

## [1.2.8](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.7...1.2.8) (2024-04-09)


### Bug Fixes

* **BLSQ:** Wrong versions of packages for conda-forge ([a4c9724](https://github.com/BLSQ/openhexa-docker-images/commit/a4c97241a010f1ad635c5d840e687260466d09f1))

## [1.2.7](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.6...1.2.7) (2024-04-08)


### Miscellaneous

* Add labels in dockerfile for base & blsq image ([c9b839e](https://github.com/BLSQ/openhexa-docker-images/commit/c9b839e2567567ed16654ed4779a23f00ccd81ee))
* **deps:** Add connectorx, xlsx2csv, xlswriter to blsq image ([993f7cb](https://github.com/BLSQ/openhexa-docker-images/commit/993f7cbf0ddae406a48b6d30bee7bb2b601edb88))
* **deps:** Update openhexa.sdk & openhexa.toolbox ([e096c9a](https://github.com/BLSQ/openhexa-docker-images/commit/e096c9aa795d1b5882debd9df50ad37e6e2eaa25))
* format bootstrap_pipeline ([8582c1f](https://github.com/BLSQ/openhexa-docker-images/commit/8582c1f132a28be284cf348bcac0ddeb16214018))

## [1.2.6](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.5...1.2.6) (2024-02-23)


### Bug Fixes

* remove cache ([640e5c0](https://github.com/BLSQ/openhexa-docker-images/commit/640e5c0c4403fe7cd921e9511d35d9deaf784fdb))
* Use the same layer to install R & python deps ([#16](https://github.com/BLSQ/openhexa-docker-images/issues/16)) ([36e8f61](https://github.com/BLSQ/openhexa-docker-images/commit/36e8f610a20d1825efd8e3ed363ad199903a88c6))

## [1.2.5](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.4...1.2.5) (2024-02-23)


### Bug Fixes

* Add cache for local builds, use conda with mamba resolver ([c6705bc](https://github.com/BLSQ/openhexa-docker-images/commit/c6705bccb01000d08fe56c9eb10cd3993fd23d8f))
* use conda for legacy ([656be32](https://github.com/BLSQ/openhexa-docker-images/commit/656be32859739d9608caef4a3e3f9d40db06ebcd))


### Miscellaneous

* **ci:** build images also on pushes on main ([306ab19](https://github.com/BLSQ/openhexa-docker-images/commit/306ab192167fa0e25814163a75248972103843b6))
* set default tag to main ([9e1e9da](https://github.com/BLSQ/openhexa-docker-images/commit/9e1e9da8b41348e0270fd43d6a167bf6de9f257c))

## [1.2.4](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.3...1.2.4) (2024-02-22)


### Bug Fixes

* add missing python libraries ([ce6f5fe](https://github.com/BLSQ/openhexa-docker-images/commit/ce6f5fe0beef8d411b9a059d24c373ab36f75366))

## [1.2.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.2...1.2.3) (2024-02-22)


### Bug Fixes

* do not add link ([a54498b](https://github.com/BLSQ/openhexa-docker-images/commit/a54498b556092a8bd89b91a8e8842b20522d94ff))

## [1.2.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.1...1.2.2) (2024-02-22)


### Bug Fixes

* Install stringi from conda-forge ([7a41f98](https://github.com/BLSQ/openhexa-docker-images/commit/7a41f98c99b863b227b89a469d2b1a27b7b09920))

## [1.2.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.2.0...1.2.1) (2024-02-21)


### Bug Fixes

* **blsq:** Add ICU developement package to handle unicode in R ([f74a067](https://github.com/BLSQ/openhexa-docker-images/commit/f74a06781b2e558e43720b2ed0d017796cf7c2e8))

## [1.2.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.1.0...1.2.0) (2024-02-20)


### Features

* **S3:** Make the base image compatible with a local hosting solution ([161e70f](https://github.com/BLSQ/openhexa-docker-images/commit/161e70f1e5c82d4de3cc5fd17cdb7113ba5dd6ce))
* Update openhexa-sdk to 0.1.37 ([0b11136](https://github.com/BLSQ/openhexa-docker-images/commit/0b1113696ec55b3818f5b5973fb0e5bf216e482c))


### Miscellaneous

* **localhosting:** Add a way to mount S3 compatible bukets ([719896e](https://github.com/BLSQ/openhexa-docker-images/commit/719896e017ac3146d4e124cc401a1944449d456d))

## [1.1.0](https://github.com/BLSQ/openhexa-docker-images/compare/1.0.3...1.1.0) (2024-01-30)


### Features

* bump OpenHEXA SDK to 0.1.36 ([#7](https://github.com/BLSQ/openhexa-docker-images/issues/7)) ([e26ff88](https://github.com/BLSQ/openhexa-docker-images/commit/e26ff884b13d3e97718e0584021371e400fd207b))

## [1.0.3](https://github.com/BLSQ/openhexa-docker-images/compare/1.0.2...1.0.3) (2024-01-25)


### Miscellaneous

* **deps:** Update openhexa-sdk-python to 0.1.35 ([3c3e1f3](https://github.com/BLSQ/openhexa-docker-images/commit/3c3e1f3a8a03e6f9e0c6d9ae587c604160007a53))

## [1.0.2](https://github.com/BLSQ/openhexa-docker-images/compare/1.0.1...1.0.2) (2024-01-17)


### Bug Fixes

* Legacy configuration was not using the correct mounting options ([6cdfc5c](https://github.com/BLSQ/openhexa-docker-images/commit/6cdfc5c692df025365e6aea2aa6325540e5393af))

## [1.0.1](https://github.com/BLSQ/openhexa-docker-images/compare/1.0.0...1.0.1) (2024-01-17)


### Bug Fixes

* chmod on /home/jovyan crashes the server ([ef27ae7](https://github.com/BLSQ/openhexa-docker-images/commit/ef27ae76ea857f6687d4ca6cfb6e21a471dcfa96))

## 1.0.0 (2024-01-16)


### Features

* add choices in workflow ([cda0b77](https://github.com/BLSQ/openhexa-docker-images/commit/cda0b77a6caf14bd3af7f9b3a5d681d622bb6108))
* add option for latest tag in workflow ([233279c](https://github.com/BLSQ/openhexa-docker-images/commit/233279c498659197ebe1112d05b53c931b4d1e4c))
* add option for latest tag in workflow ([1856896](https://github.com/BLSQ/openhexa-docker-images/commit/18568965cfece84a76a6d474fa4e2ca048036298))
* base environment image ([68affe2](https://github.com/BLSQ/openhexa-docker-images/commit/68affe26577da248b858041122ba3de3d4f07914))
* OpenHEXA SDK & Toolbox version info ([#1](https://github.com/BLSQ/openhexa-docker-images/issues/1)) ([da9a9a7](https://github.com/BLSQ/openhexa-docker-images/commit/da9a9a77df33c8f26cf16d34a472752bcaf177d4))


### Bug Fixes

* boolean eval in workflow ([10cb5e7](https://github.com/BLSQ/openhexa-docker-images/commit/10cb5e71e4fa7412beed93635125408a0b4b0222))
* scripts & sample files ([851cd4d](https://github.com/BLSQ/openhexa-docker-images/commit/851cd4db59d2c6c04a70e7c88b2aa1e743c9b0d4))
* scripts & sample files ([d021fa4](https://github.com/BLSQ/openhexa-docker-images/commit/d021fa4434cdf04931b78991a7ebbcae31b6e175))
* scripts & sample files ([3d4c113](https://github.com/BLSQ/openhexa-docker-images/commit/3d4c11300b5f4288b0ee50e7452f84cba138505a))
* scripts & sample files ([7d5688a](https://github.com/BLSQ/openhexa-docker-images/commit/7d5688a7b255d50c6ac99e1b638a453cedf70107))
* wrong copy for hexa_scripts ([f7772d9](https://github.com/BLSQ/openhexa-docker-images/commit/f7772d930d4127afe9efea8f218a2f373c719fc2))


### Miscellaneous

* bump OpenHEXA SDK to 0.1.33 ([0998653](https://github.com/BLSQ/openhexa-docker-images/commit/0998653cfa19f7fe47917f3d7b11e522d0774378))
* rename workflow ([7f18e4d](https://github.com/BLSQ/openhexa-docker-images/commit/7f18e4db26d75d09066d4f85dd798133d6e9353f))
* update openhexa.sdk to 0.1.32 ([a41b305](https://github.com/BLSQ/openhexa-docker-images/commit/a41b305659a216690aedde041961accdab55b71d))
