# Changelog

## [1.15.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.14.3...v1.15.0) (2026-12-02)


### Features

* update cancer genes list with additional candidates from human genetics ([#87](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/87)) ([a17301e](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a17301e749b1518e86a37a7e91333012bc7f8b63))


### Bug Fixes

* also handle normal ffpe samples ([#89](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/89)) ([ecc0273](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/ecc02735f9744a7e08bfba1ecb4dfa4d72eee0cf))
* register ffpe events as artifacts, use latest Varlociraptor ([#90](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/90)) ([f3a2422](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/f3a2422b550296bc0f7b617c6c3a17382c632986))

### [1.14.3](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.14.2...v1.14.3) (2026-10-19)


### Bug Fixes

* dna-seq-varlociraptor 6.11.3 ([5c91046](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/5c91046433639202455f8d81354e983d33ce8fb9))

### [1.14.2](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.14.1...v1.14.2) (2026-10-19)


### Bug Fixes

* use dna-seq-varlociraptor 6.11.2 (fixes atomize) ([4d0f9e9](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/4d0f9e92ff205fed7f07d642f06253c2848b730d))

### [1.14.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.14.0...v1.14.1) (2026-10-19)


### Bug Fixes

* use dna-seq-varlociraptor 6.11.1 and activate fragment_end_bias for ffpe tumor samples ([#83](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/83)) ([ae7a71c](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/ae7a71cf287a58af11465449c46ea892fcc4198e))

## [1.14.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.13.3...v1.14.0) (2026-10-06)


### Features

* update to dna-seq-varlociraptor 6.11.0 ([#80](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/80)) ([e32471b](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/e32471b6948782da824541b6c07357cb17e2558b))

### [1.13.3](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.13.2...v1.13.3) (2026-09-15)


### Performance Improvements

* update dna-seq-varlociraptor to 6.10.0, including a major update to pangenome read alignment speed and accuracy ([#77](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/77)) ([a8493cf](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a8493cf89c8cb52cc5294d07fd67888b2a617e23))
* update dna-seq-varlociraptor to v6.10.1 ([#79](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/79)) ([0bf02a6](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/0bf02a6ddad5fdfb343dbc78b8b994683319d81f))

### [1.13.2](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.13.1...v1.13.2) (2026-05-27)


### Bug Fixes

* fix Consequence for all filter criteria ([#76](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/76)) ([46fe53b](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/46fe53ba2f0a40599ae62c3247f392f4bd0aa740))
* fix filtering of candidates ([#74](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/74)) ([b647710](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/b64771047899f356f75eb56eef561c4a4560cb97))

### [1.13.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.13.0...v1.13.1) (2026-03-24)


### Performance Improvements

* update dna-seq-varlociraptor from v6.6.0 to v6.6.1 ([#72](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/72)) ([652b11d](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/652b11ddb42c6fbed552ad3dc1e97d0c8959404c))

## [1.13.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.12.3...v1.13.0) (2026-03-06)


### Features

* add CADD score annotation ([#70](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/70)) ([23f7df7](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/23f7df77e2e1d40819d0733a60be9351d15f33e8))


### Performance Improvements

* update dna-seq-varlociraptor from v6.5.1 to v6.5.2 ([#68](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/68)) ([b4cd789](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/b4cd78956a3f8a51a56d5a8614ad36ffc02ec7f9))

### [1.12.3](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.12.2...v1.12.3) (2026-03-04)


### Bug Fixes

* fix filter condition ([#65](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/65)) ([00b222a](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/00b222a4afebe3ca2511a14319ad8f64cf77fc62))


### Performance Improvements

* bump dna-seq-varlociraptor to v6.5.1  ([#67](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/67)) ([0704805](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/07048057fd786612a5cbba4531e8ce8d7c984f94))

### [1.12.2](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.12.1...v1.12.2) (2026-02-18)


### Performance Improvements

* bump dna-seq-varlociraptor to v6.4.2 ([#63](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/63)) ([67f660a](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/67f660ad43ad21edd380214a079aa3e11d81075a))

### [1.12.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.12.0...v1.12.1) (2026-02-13)


### Performance Improvements

* update dna-seq-varlociraptor to 6.4.1 ([0c1ea13](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/0c1ea13b0dbd7771a43ea128c2176078641a3a86))
* upgrade to dna-seq-varlociraptor 6.4.0 ([#61](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/61)) ([a477454](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a47745413721588e43d2b3ee836a271918186e0b))

## [1.12.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.11.1...v1.12.0) (2025-09-15)


### Features

* update to dna-seq-varlociraptor 5.16.0 ([#58](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/58)) ([57450c5](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/57450c564ad60897dcd9798e2dd2a178862cc4b8))
* update to dna-seq-varlociraptor 6.0.0 ([bacf256](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/bacf2566b4cb55fee535405b12b720091a48dfdd))

### [1.11.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.11.0...v1.11.1) (2025-03-26)


### Bug Fixes

* update to dna-seq-varlociraptor 5.15.0 ([#56](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/56)) ([dc85d82](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/dc85d82b78deca964f362c3ec818be121afb484b))

## [1.11.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.10.0...v1.11.0) (2025-03-06)


### Features

* allow to configure retaining of artifacts ([#54](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/54)) ([07ffed8](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/07ffed89a66b503c4c4d8d945943b6689e3cdd17))

## [1.10.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.9.0...v1.10.0) (2025-02-19)


### Features

* update dna-seq-varlociraptor version ([#52](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/52)) ([34fffbd](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/34fffbd78c3da4de90e1555527cfbfa4542b96df))

## [1.9.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.8.1...v1.9.0) (2025-01-23)


### Features

* pangenome alignment; updated cancer genes list; ffpe event considers purity; alphamissense, spliceai, and revel inclusion; better sorting and filtering; mutational signatures ([#33](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/33)) ([5159351](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/515935138b5e61dd04c79e23ae73085b8135fa61))

### [1.8.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.8.0...v1.8.1) (2024-07-17)


### Performance Improvements

* update to dna-seq-varlociraptor 5.8.1 ([#49](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/49)) ([23e8853](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/23e8853321b772292cf73c5081d36cfd92c22f6a))

## [1.8.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.7.0...v1.8.0) (2024-06-07)


### Features

* update to dna-seq-varlociraptor 5.7.0 ([26cfa1b](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/26cfa1b56269d892a2e573ff2a30ae22c705f80e))

## [1.7.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.6.2...v1.7.0) (2024-05-24)


### Features

* update callsets and scenario ([#41](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/41)) ([568fe15](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/568fe155c5fc0a0fd055ce0ecfd6eae64b4dc84a))


### Bug Fixes

* update to latest dna-seq-varlociraptor ([b32b229](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/b32b229514cc3845d02dd6d10f511414ad930335))


### Performance Improvements

* update to dna-seq-varlociraptor 5.6.0 ([#45](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/45)) ([98ef04b](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/98ef04b04b5fd5c4451a9c054b6f0a547ca3164a))

### [1.6.2](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.6.1...v1.6.2) (2024-03-26)


### Bug Fixes

* update to dna-seq-varlociraptor 5.4.0 ([#42](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/42)) ([a2f9923](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a2f9923a096614533565b73b8bddadd7e654be5f))

### [1.6.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.6.0...v1.6.1) (2024-03-13)


### Bug Fixes

* update to dna-seq-varlociraptor 5.3.1 ([#39](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/39)) ([5c5994b](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/5c5994bb875b282daa7216f27ed2c067e9832c04))

## [1.6.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.5.0...v1.6.0) (2024-03-05)


### Features

* support dna-seq-varlociraptor 5.3.0 ([#37](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/37)) ([366f76c](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/366f76c44e212a56e7462e899def0aaa4e8cf18d))

## [1.5.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.4.1...v1.5.0) (2024-02-09)


### Features

* add callset consisting of all found variants ([a436c97](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a436c97fe95a97ee683a1b00af39c455b53ba4b5))
* update config ([#36](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/36)) ([6621515](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/6621515558cc736c867e58b071845233e79d7ed5))


### Bug Fixes

* set lowercase column names ([#31](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/31)) ([de1f5c3](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/de1f5c31ccde8780592dfdbc4788beefd0675f8c))

### [1.4.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.4.0...v1.4.1) (2023-05-08)


### Bug Fixes

* for callsets with known variants, also include ffpe artifacts ([#28](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/28)) ([7953952](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/795395285935c2c57a21b9ceb9a06b617a357d6a))


### Performance Improvements

* update to dna-seq-varlociraptor 3.24.0 ([b305d51](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/b305d515846ded474ce5a55a9bae69d1e8dd861a))
* update to dna-seq-varlociraptor 3.24.2 ([#29](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/29)) ([e44834d](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/e44834d7fd4499fb668e2fce9123f39759e70156))

## [1.4.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.3.4...v1.4.0) (2023-04-24)


### Features

* split events by af ([#23](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/23)) ([a0ebdd7](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a0ebdd77549d01c080693b1b29b322a9bf1f70d2))
* split pathogenic callsets into more certain and only potential ones ([#22](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/22)) ([4ad6bb6](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/4ad6bb6480451363b06704c4b1f6c3c14144cb91))


### Bug Fixes

* Update vembrane ([#26](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/26)) ([d3c942c](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/d3c942c3b534d7aaa6ac57d44056340a1eeeed15))

### [1.3.4](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.3.3...v1.3.4) (2023-02-15)


### Bug Fixes

* also display germline events ([87a413f](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/87a413f54737e41d342ecc1ec666beec76a6ad47))


### Performance Improvements

* update to dna-seq-varlociraptor 3.20.1

### [1.3.3](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.3.2...v1.3.3) (2023-01-16)


### Bug Fixes

* check whether sex is correctly specified in sample sheet ([#18](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/18)) ([5e03815](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/5e0381530128ea9c83ae3c7ea0075df5851bd269))
* properly update config in case it is given via a module definition ([#14](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/14)) ([d35b8b3](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/d35b8b35cee3f1c2fa29e4aaadae63d86df07998))

### [1.3.2](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.3.1...v1.3.2) (2023-01-15)


### Bug Fixes

* update to dna-seq-varlociraptor 3.19.3 ([#16](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/16)) ([fb7c344](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/fb7c344b9c7f08c1404ce46c4797ef877e2b62c9))

### [1.3.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.3.0...v1.3.1) (2022-11-14)


### Performance Improvements

* update to dna-seq-varlociraptor 3.18.2 ([#12](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/12)) ([687aaa2](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/687aaa236d8e387fdc42eb10ce4dcd04e7638a99))

## [1.3.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.2.0...v1.3.0) (2022-10-04)


### Features

* update to dna-seq-varlociraptor 3.18.1 ([#10](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/10)) ([955b835](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/955b8356404b73b524918fe892a502e920721dd2))


### Bug Fixes

* add reference to MIRACUM-Pipe in report description. ([06b72e2](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/06b72e2952a6194b94ef01d763266d78dff51f00))
* allow somatic-normal mutations above VAF 0.5 ([#8](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/8)) ([8dacb93](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/8dacb93c51b1c7ad9482369cbeea0aacadff5fc9))
* use latest dna-seq-varlociraptor release ([d0a80f1](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/d0a80f1618b4ce747ef39799a7195fd5439c8643))

## [1.2.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.1.0...v1.2.0) (2022-06-03)


### Features

* Regroup calls into somatic and LOH variants, further stratified into the same categories (VUS, splic, pathogenic, cancer genes, pathways, ...) ([#6](https://www.github.com/snakemake-workflows/dna-seq-mtb/issues/6)) ([a4b2307](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a4b23078908ff90df0543dc3be71264e22354e52))

## [1.1.0](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.0.1...v1.1.0) (2022-05-20)


### Features

* update to dna-seq-varlociraptor 3.14.0 ([76b133a](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/76b133a7b2ed422cd8f8836965a9f96142352176))

### [1.0.1](https://www.github.com/snakemake-workflows/dna-seq-mtb/compare/v1.0.0...v1.0.1) (2022-05-12)


### Bug Fixes

* update to latest dna-seq-varlociraptor ([a42093f](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/a42093f2cd9f6a6faedab78dd50ee3b295d1d6df))

## 1.0.0 (2022-05-12)


### Features

* update to latest dna-seq-varlociraptor ([32e2f95](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/32e2f95cd9d5a866edc3252a0ecb34259a51ecdd))


### Bug Fixes

* allow inheritance of somatic mutations from normal ([adacea9](https://www.github.com/snakemake-workflows/dna-seq-mtb/commit/adacea92024760483818adbe48321cd7bc43ffdd))
