# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [4.23.0](https://github.com/box/box-python-sdk/compare/v4.22.0...v4.23.0) (2026-12-11)


### ⚠ BREAKING CHANGES

* **boxsdkgen:** Make shared-link access fields required in schemas (box/box-openapi#634) (#1713)

### Bug Fixes:

* **boxsdkgen:** Make shared-link access fields required in schemas (box/box-openapi[#634](https://github.com/box/box-python-sdk/issues/634)) ([#1713](https://github.com/box/box-python-sdk/issues/1713)) ([3ada1a4](https://github.com/box/box-python-sdk/commit/3ada1a43b29626f8126ce3a9d2370cb642cdf9e7))

## [4.22.0](https://github.com/box/box-python-sdk/compare/v4.21.0...v4.22.0) (2026-12-02)


### ⚠ BREAKING CHANGES

* **boxsdkgen:** Rename search parameter to `deleter_user_ids` (box/box-openapi#631) (#1690)

### New Features and Enhancements:

* **boxsdkgen:** add AI sessions API support to the Python SDK (box/box-openapi[#630](https://github.com/box/box-python-sdk/issues/630)) ([#1687](https://github.com/box/box-python-sdk/issues/1687)) ([9c34cee](https://github.com/box/box-python-sdk/commit/9c34ceede3ebdf66ce1d087461819b6d4211c988))


### Bug Fixes:

* **boxsdkgen:** Rename search parameter to `deleter_user_ids` (box/box-openapi[#631](https://github.com/box/box-python-sdk/issues/631)) ([#1690](https://github.com/box/box-python-sdk/issues/1690)) ([480b060](https://github.com/box/box-python-sdk/commit/480b06053eadc1d6ad7c00ef3eb404c3772f0256))

## [4.21.0](https://github.com/box/box-python-sdk/compare/v4.20.0...v4.21.0) (2026-11-18)


### New Features and Enhancements:

* **boxsdkgen:** add `is_auto_roll_in_enabled` to `create_invite` and invite schema (box/box-openapi[#627](https://github.com/box/box-python-sdk/issues/627)) ([0e17000](https://github.com/box/box-python-sdk/commit/0e170007a0f63cf79c0f4db806399616aa16f7a4))


### Bug Fixes:

* **boxsdkgen:** Regenerate JWT assertions on token request retries (box/box-codegen[#1001](https://github.com/box/box-python-sdk/issues/1001)) ([42363f9](https://github.com/box/box-python-sdk/commit/42363f9df5ba81d775c8e9bec7c7663279f5e15f))

## [4.20.0](https://github.com/box/box-python-sdk/compare/v4.19.0...v4.20.0) (2026-11-10)


### New Features and Enhancements:

* **boxsdkgen:** add `DocumentSplitManager` and document split schemas/docs; support shared link OTP fields (box/box-openapi[#621](https://github.com/box/box-python-sdk/issues/621)) ([de4d6f6](https://github.com/box/box-python-sdk/commit/de4d6f6ac1f20d96c9ca5729feddd2b8a091366c))
* **boxsdkgen:** add `metadata_template` support and `filter_fields` to legal hold assignments (box/box-openapi[#625](https://github.com/box/box-python-sdk/issues/625)) ([73d3ba4](https://github.com/box/box-python-sdk/commit/73d3ba445809d38a65fe6cb4371ef072e4aedd21))
* **boxsdkgen:** add `ShuttleManager` and generate shuttle API models/docs (box/box-openapi[#622](https://github.com/box/box-python-sdk/issues/622)) ([#1636](https://github.com/box/box-python-sdk/issues/1636)) ([89a3d8a](https://github.com/box/box-python-sdk/commit/89a3d8a9baae9241ebd8168c0b3f5507145c4c84))
* **boxsdkgen:** add `verification_method` field to Sign Request signer schemas (box/box-openapi[#626](https://github.com/box/box-python-sdk/issues/626)) ([ec11691](https://github.com/box/box-python-sdk/commit/ec116914b3a948665447eaa7c90377e4df66bc39))

## [4.19.0](https://github.com/box/box-python-sdk/compare/v4.18.0...v4.19.0) (2026-10-15)


### New Features and Enhancements:

* **boxsdkgen:** support `sha512` for chunked uploads and add `external_id` fields (box/box-openapi[#620](https://github.com/box/box-python-sdk/issues/620)) ([a5e89d0](https://github.com/box/box-python-sdk/commit/a5e89d051b507cc283c0acbfbfdf273f42c4f67a))

## [4.18.0](https://github.com/box/box-python-sdk/compare/v4.17.0...v4.18.0) (2026-10-07)


### Bug Fixes:

* **boxsdkgen:** encode text streams as UTF-8 in `MultipartStream` uploads (box/box-codegen[#995](https://github.com/box/box-python-sdk/issues/995)) ([#1608](https://github.com/box/box-python-sdk/issues/1608)) ([1e34853](https://github.com/box/box-python-sdk/commit/1e34853fdb48a1133e615e94ca975e263ab9ded7))


### New Features and Enhancements:

* **boxsdk:** Replace `requests-toolbelt` with streaming `MultipartStream` encoder ([#1606](https://github.com/box/box-python-sdk/issues/1606)) ([685e9fc](https://github.com/box/box-python-sdk/commit/685e9fc63ebf4b06ce99bed179af758d2160dda0))

## [4.17.0](https://github.com/box/box-python-sdk/compare/v4.16.0...v4.17.0) (2026-10-01)

### ⚠ BREAKING CHANGES

* **boxsdkgen:** use `FileMini`/`FolderMini`/`WebLinkMini` in `CollaborationItem` (box/box-openapi#619) (#1601)

### New Features and Enhancements:

* **boxsdkgen:** replace `MultipartEncoder` with streaming `MultipartStream` for multipart uploads (box/box-codegen[#994](https://github.com/box/box-python-sdk/issues/994)) ([a232fd3](https://github.com/box/box-python-sdk/commit/a232fd3999b938024ec3a7e7c816519871b4f007))

## [4.16.0](https://github.com/box/box-python-sdk/compare/v4.15.0...v4.16.0) (2026-09-23)


### New Features and Enhancements:

* **boxsdkgen:** Support upload big file version convenience method (box/box-codegen[#988](https://github.com/box/box-python-sdk/issues/988)) ([d2e07ef](https://github.com/box/box-python-sdk/commit/d2e07ef132b26fd4e7c67ce39f9202b58e62401a))


### Bug Fixes:

* **boxsdkgen:** preserve case-insensitive response headers (box/box-codegen[#991](https://github.com/box/box-python-sdk/issues/991)) ([#1592](https://github.com/box/box-python-sdk/issues/1592)) ([1553f07](https://github.com/box/box-python-sdk/commit/1553f073a8386a75ad9264c63ef17aca7540ceea))

## [4.15.0](https://github.com/box/box-python-sdk/compare/v4.14.0...v4.15.0) (2026-09-09)


### New Features and Enhancements:

* **boxsdkgen:** add Japanese ZIP code validation to sign request (box/box-openapi[#615](https://github.com/box/box-python-sdk/issues/615)) ([#1558](https://github.com/box/box-python-sdk/issues/1558)) ([6aa5cda](https://github.com/box/box-python-sdk/commit/6aa5cda955b9bbf6dc1cb1223a11d49575940ab8))
* **boxsdkgen:** Support chunk upload session plan API (box/box-openapi[#616](https://github.com/box/box-python-sdk/issues/616)) ([#1560](https://github.com/box/box-python-sdk/issues/1560)) ([d660d35](https://github.com/box/box-python-sdk/commit/d660d3589cc46707b81615adde55d99d2fcb5375))

## [4.14.0](https://github.com/box/box-python-sdk/compare/v4.13.0...v4.14.0) (2026-08-05)


### New Features and Enhancements:

* **boxsdkgen:** add `is_collaborated_content_available_when_owner_inactive` property (box/box-openapi[#613](https://github.com/box/box-python-sdk/issues/613)) ([#1536](https://github.com/box/box-python-sdk/issues/1536)) ([85a3cd9](https://github.com/box/box-python-sdk/commit/85a3cd9a1f7fff7f780cf9fcccb53b11f66608c2))
* **boxsdkgen:** Added two missing event types (box/box-openapi[#611](https://github.com/box/box-python-sdk/issues/611)) ([#1530](https://github.com/box/box-python-sdk/issues/1530)) ([1fd325e](https://github.com/box/box-python-sdk/commit/1fd325e3e4f7e52f1706dee1799a68d18a54ea64))
* **boxsdkgen:** Support query APIs (box/box-openapi[#610](https://github.com/box/box-python-sdk/issues/610)) ([#1528](https://github.com/box/box-python-sdk/issues/1528)) ([7ec911d](https://github.com/box/box-python-sdk/commit/7ec911dd47491276480fb833b038b2c0bc500389))

## [4.13.0](https://github.com/box/box-python-sdk/compare/v4.12.0...v4.13.0) (2026-07-09)


### New Features and Enhancements:

* **boxsdkgen:** Add new fields to Hubs (box/box-openapi[#606](https://github.com/box/box-python-sdk/issues/606)) ([#1498](https://github.com/box/box-python-sdk/issues/1498)) ([b02f154](https://github.com/box/box-python-sdk/commit/b02f154eb7644f2746dc49e3e43bdc12e8b77209))
* **boxsdkgen:** Setup common default timeout (box/box-codegen[#965](https://github.com/box/box-python-sdk/issues/965)) ([#1505](https://github.com/box/box-python-sdk/issues/1505)) ([ec8d510](https://github.com/box/box-python-sdk/commit/ec8d5107a8b3c91d24d73d6bd3a77084184c3dcf))


### Bug Fixes:

* **boxsdkgen:** Fix dictionary values deserialization (box/box-codegen[#966](https://github.com/box/box-python-sdk/issues/966)) ([#1510](https://github.com/box/box-python-sdk/issues/1510)) ([b18be5a](https://github.com/box/box-python-sdk/commit/b18be5a916180c6861eef76f39dd4e53ce11f217))

## [4.12.0](https://github.com/box/box-python-sdk/compare/v4.11.0...v4.12.0) (2026-06-11)


### New Features and Enhancements:

* **boxsdkgen:** Add new event types (box/box-openapi[#1703](https://github.com/box/box-python-sdk/issues/1703)) (box/box-openapi[#605](https://github.com/box/box-python-sdk/issues/605)) ([#1481](https://github.com/box/box-python-sdk/issues/1481)) ([b452cd9](https://github.com/box/box-python-sdk/commit/b452cd9c4f1f3816a4558632e5a494d2b7fd2786))
* **boxsdkgen:** Add new parameters to ai extract structured method (box/box-openapi[#604](https://github.com/box/box-python-sdk/issues/604)) ([#1479](https://github.com/box/box-python-sdk/issues/1479)) ([3943af2](https://github.com/box/box-python-sdk/commit/3943af272b225b0a804113494c9cbd98e2da5e6e))
* **boxsdkgen:** Expose `errorCode` in sign request schemas (box/box-openapi[#601](https://github.com/box/box-python-sdk/issues/601)) ([#1478](https://github.com/box/box-python-sdk/issues/1478)) ([edf938e](https://github.com/box/box-python-sdk/commit/edf938e5323c3f8167c93ff2b7e247f74ca6aeb6))

## [4.11.0](https://github.com/box/box-python-sdk/compare/v4.10.0...v4.11.0) (2026-05-27)


### New Features and Enhancements:

* **boxsdkgen:** Add Convert Note API (box/box-codegen[#955](https://github.com/box/box-python-sdk/issues/955)) ([#1457](https://github.com/box/box-python-sdk/issues/1457)) ([555f8f1](https://github.com/box/box-python-sdk/commit/555f8f175fdf12275d4a1b170ae48e44bed92436))

## [4.10.0](https://github.com/box/box-python-sdk/compare/v4.9.0...v4.10.0) (2026-05-20)


### New Features and Enhancements:

* **boxsdkgen:** add failure related fields to `DocGenJob` (box/box-openapi[#598](https://github.com/box/box-python-sdk/issues/598)) ([#1446](https://github.com/box/box-python-sdk/issues/1446)) ([a2b59df](https://github.com/box/box-python-sdk/commit/a2b59df2a309f80bc059046626ae92d3ffd9cbd9))
* **boxsdkgen:** Add new event types (box/box-openapi[#597](https://github.com/box/box-python-sdk/issues/597)) ([#1434](https://github.com/box/box-python-sdk/issues/1434)) ([c700173](https://github.com/box/box-python-sdk/commit/c7001734fdfc9ccda04272fa6f5655d12cc0cf89))
* **boxsdkgen:** Sanitize request body in `BoxAPIError` (box/box-codegen[#948](https://github.com/box/box-python-sdk/issues/948)) ([#1441](https://github.com/box/box-python-sdk/issues/1441)) ([8f08bcc](https://github.com/box/box-python-sdk/commit/8f08bcc3394a8ba6c04afce561af0612786d561e))

## [4.9.0](https://github.com/box/box-python-sdk/compare/v4.8.0...v4.9.0) (2026-05-06)


### ⚠ BREAKING CHANGES

* **boxsdkgen:** Mark `id` field of `AIAgentReference` required (box/box-openapi[#1629](https://github.com/box/box-python-sdk/issues/1629)) (box/box-openapi[#595](https://github.com/box/box-python-sdk/issues/595)) ([#1421](https://github.com/box/box-python-sdk/issues/1421)) ([154b7ce](https://github.com/box/box-python-sdk/commit/154b7ce7e95c61c9b8a69cf9dd0667c1484a8939))

### Bug Fixes:

* **boxsdkgen:** Fix metadata template schema (box/box-openapi[#596](https://github.com/box/box-python-sdk/issues/596)) ([#1424](https://github.com/box/box-python-sdk/issues/1424)) ([785457c](https://github.com/box/box-python-sdk/commit/785457cd017c3266aed2581f5ade1263242e680b))
* **boxsdkgen:** Mark `id` field of `AIAgentReference` required (box/box-openapi[#1629](https://github.com/box/box-python-sdk/issues/1629)) (box/box-openapi[#595](https://github.com/box/box-python-sdk/issues/595)) ([#1421](https://github.com/box/box-python-sdk/issues/1421)) ([154b7ce](https://github.com/box/box-python-sdk/commit/154b7ce7e95c61c9b8a69cf9dd0667c1484a8939))

## [4.8.0](https://github.com/box/box-python-sdk/compare/v4.7.0...v4.8.0) (2026-04-30)


### New Features and Enhancements:

* **boxsdkgen:** Automate Public API (box/box-openapi[#594](https://github.com/box/box-python-sdk/issues/594)) ([#1412](https://github.com/box/box-python-sdk/issues/1412)) ([4a39dcc](https://github.com/box/box-python-sdk/commit/4a39dccd6ea375d364687eb9d17f60233e98f37f))

## [4.7.0](https://github.com/box/box-python-sdk/compare/v4.6.0...v4.7.0) (2026-04-22)


### Bug Fixes:

* **boxsdkgen:** Correct `retention_length` type hint to accept both integer and string (box/box-codegen[#932](https://github.com/box/box-python-sdk/issues/932)) ([#1381](https://github.com/box/box-python-sdk/issues/1381)) ([c0df010](https://github.com/box/box-python-sdk/commit/c0df0102a1dbc416f37796ee6e6aa597cf40c023))


### New Features and Enhancements:

* **boxsdkgen:** Add `max_extension_length` field to Retention Policies (box/box-openapi[#593](https://github.com/box/box-python-sdk/issues/593)) ([#1393](https://github.com/box/box-python-sdk/issues/1393)) ([5465f9c](https://github.com/box/box-python-sdk/commit/5465f9c29a19b1a6ee0d323caa6ad16432a86774))

## [4.6.0](https://github.com/box/box-python-sdk/compare/v4.5.0...v4.6.0) (2026-04-01)


### ⚠ BREAKING CHANGES

* **boxsdkgen:** Correct search content type 'tags' to match API (box/box-openapi#591) (#1370)

### Bug Fixes:

* **boxsdkgen:** Add missing discriminators for schema types (box/box-codegen[#931](https://github.com/box/box-python-sdk/issues/931)) ([#1367](https://github.com/box/box-python-sdk/issues/1367)) ([113faa3](https://github.com/box/box-python-sdk/commit/113faa396043e1e82cf9c73ec43034d7e6be62a6))
* **boxsdkgen:** Align `LegalHoldPolicyAssignedItem` with API (box/box-openapi[#1554](https://github.com/box/box-python-sdk/issues/1554)) (box/box-openapi[#590](https://github.com/box/box-python-sdk/issues/590)) ([#1366](https://github.com/box/box-python-sdk/issues/1366)) ([6df014e](https://github.com/box/box-python-sdk/commit/6df014e00d3467e85004e5d0a1f38cbe7847bcea))
* **boxsdkgen:** Correct search content type 'tags' to match API (box/box-openapi[#591](https://github.com/box/box-python-sdk/issues/591)) ([#1370](https://github.com/box/box-python-sdk/issues/1370)) ([213960d](https://github.com/box/box-python-sdk/commit/213960dfd1a09bfce82bdc0e5b52297265607e57))


### New Features and Enhancements:

* **boxsdkgen:** Add `include_reference` to `AI` and `parent_id` to `HubsItems` (box/box-openapi[#588](https://github.com/box/box-python-sdk/issues/588)) ([#1359](https://github.com/box/box-python-sdk/issues/1359)) ([94cfd09](https://github.com/box/box-python-sdk/commit/94cfd09a89b3b9649656dd38cea3e088f3916d6c))
* **boxsdkgen:** Support Hub Document API (box/box-codegen[#930](https://github.com/box/box-python-sdk/issues/930)) ([#1372](https://github.com/box/box-python-sdk/issues/1372)) ([f346676](https://github.com/box/box-python-sdk/commit/f34667680ed70f952fa85a41aa5281f16ff40d70))

## [4.5.0](https://github.com/box/box-python-sdk/compare/v4.4.0...v4.5.0) (2026-03-18)


### New Features and Enhancements:

* **boxsdkgen:** add `canPublicSharedLinkBeCreated` to `Hubs` (box/box-codegen[#928](https://github.com/box/box-python-sdk/issues/928)) ([#1355](https://github.com/box/box-python-sdk/issues/1355)) ([6bc7d44](https://github.com/box/box-python-sdk/commit/6bc7d446457968afa994b8914f9a6437069a5677))
* **boxsdkgen:** Add configurable for SDKs (box/box-codegen[#924](https://github.com/box/box-python-sdk/issues/924)) ([#1348](https://github.com/box/box-python-sdk/issues/1348)) ([ce35a52](https://github.com/box/box-python-sdk/commit/ce35a526eecadf70a9bd14f1ab4ad65131c8a926))

## [4.4.0](https://github.com/box/box-python-sdk/compare/v4.3.0...v4.4.0) (2026-02-11)


### Bug Fixes:

* **boxsdkgen:** Correct enum value for legal hold policy changes (box/box-openapi[#581](https://github.com/box/box-python-sdk/issues/581)) ([#1309](https://github.com/box/box-python-sdk/issues/1309)) ([83f7014](https://github.com/box/box-python-sdk/commit/83f701492131b3e6b92691658f0c81e5c0fa6630))


### New Features and Enhancements:

* **boxsdkgen:** add confidence scores for structured extract (box/box-openapi[#582](https://github.com/box/box-python-sdk/issues/582)) ([#1310](https://github.com/box/box-python-sdk/issues/1310)) ([cd3e910](https://github.com/box/box-python-sdk/commit/cd3e910a73fb5bc8b2919924682d08ccd72b03cd))
* **boxsdkgen:** add signer language, cancel sign request reason (box/box-openapi[#584](https://github.com/box/box-python-sdk/issues/584)) ([#1329](https://github.com/box/box-python-sdk/issues/1329)) ([db79b21](https://github.com/box/box-python-sdk/commit/db79b2130315b23f4c8baee9609f6c376aa158f1))
* **boxsdkgen:** Add watermarking permissions and sources information (box/box-openapi[#579](https://github.com/box/box-python-sdk/issues/579)) ([#1305](https://github.com/box/box-python-sdk/issues/1305)) ([8b19658](https://github.com/box/box-python-sdk/commit/8b196585136120fa47a131e7850f03bae04b4ed5))
* **boxsdk:** shared network client and token storage ([#1299](https://github.com/box/box-python-sdk/issues/1299)) ([246bac9](https://github.com/box/box-python-sdk/commit/246bac9c31343ef4d16ab5a28899fa573e663e6e))

## [4.3.0](https://github.com/box/box-python-sdk/compare/v4.2.0...v4.3.0) (2025-12-19)


### New Features and Enhancements:

* **boxsdkgen:** add Metadata Taxonomies api (box/box-openapi[#569](https://github.com/box/box-python-sdk/issues/569)) ([#1251](https://github.com/box/box-python-sdk/issues/1251)) ([ebda615](https://github.com/box/box-python-sdk/commit/ebda6156dabe997172d4fc28e8d279d2726147ad))
* **boxsdkgen:** text input validation for Box Sign (box/box-openapi[#568](https://github.com/box/box-python-sdk/issues/568)) ([#1245](https://github.com/box/box-python-sdk/issues/1245)) ([974e9b3](https://github.com/box/box-python-sdk/commit/974e9b3e39e48dbdcecea5936c6a4abab1ee3a0f))
* **boxsdkgen:** Treat `nullable` fields as Optional (box/box-codegen[#906](https://github.com/box/box-python-sdk/issues/906)) ([#1255](https://github.com/box/box-python-sdk/issues/1255)) ([0c9929b](https://github.com/box/box-python-sdk/commit/0c9929b48cf2c1386280f5290ddb9b74bafc399b))


### Bug Fixes:

* **boxsdkgen:** add taxonomy to Metadata Field (read) definition (box/box-openapi[#572](https://github.com/box/box-python-sdk/issues/572)) ([#1267](https://github.com/box/box-python-sdk/issues/1267)) ([d97f493](https://github.com/box/box-python-sdk/commit/d97f493e29dd3dce349f3ee953784381b383e99e))
* **boxsdkgen:** fix RetryAfter function when there's no Retry-After header (box/box-codegen[#903](https://github.com/box/box-python-sdk/issues/903)) ([#1243](https://github.com/box/box-python-sdk/issues/1243)) ([4371cf3](https://github.com/box/box-python-sdk/commit/4371cf3225e9c4e241d1feb62f94bddb61c4fc5e))

## [4.2.0](https://github.com/box/box-python-sdk/compare/v4.1.0...v4.2.0) (2025-12-10)


### New Features and Enhancements:

* **boxsdkgen:** Remove `confidence_score` and `include_confidence_score` from AI extract (box/box-openapi[#567](https://github.com/box/box-python-sdk/issues/567)) ([#1237](https://github.com/box/box-python-sdk/issues/1237)) ([2ac9408](https://github.com/box/box-python-sdk/commit/2ac9408be69a86b7f57e7efdb433c8c049568fad))
* **boxsdkgen:** Support new sign request metadata (box/box-openapi[#565](https://github.com/box/box-python-sdk/issues/565)) ([#1221](https://github.com/box/box-python-sdk/issues/1221)) ([56a93ac](https://github.com/box/box-python-sdk/commit/56a93ac02fd746799ec8a831b61e06b2b7464479))

## [4.1.0](https://github.com/box/box-python-sdk/compare/v4.0.0...v4.1.0) (2025-11-19)

### New Features and Enhancements:

* **boxsdkgen:** Support GET enterprise configuration API (box/box-openapi[#559](https://github.com/box/box-python-sdk/issues/559)) ([#1144](https://github.com/box/box-python-sdk/issues/1144)) ([355ad8f](https://github.com/box/box-python-sdk/commit/355ad8f396f1de6898ac4d0529fea3f88c45ab24))
* **boxsdkgen:** Support Archive API (box/box-openapi[#563](https://github.com/box/box-python-sdk/issues/563)) ([#1173](https://github.com/box/box-python-sdk/issues/1173)) ([5560ee6](https://github.com/box/box-python-sdk/commit/5560ee64392297424c8954f84610560251c8174e))

## [4.0.0](https://github.com/box/box-python-sdk/compare/v3.14.0...v4.0.0) (2025-10-23)

Introducing a new major version of Box Python SDK `v4` that includes two packages — the manually maintained `boxsdk` package and the generated `box_sdk_gen` package. The coexisting packages provide easier access to the latest Box API features and support gradual migration to the standalone generated namespace.

### Breaking Changes

- `v4` of Box Python SDK  supports Python versions: 3.8+. Compared to `v3`, Python 3.6 and 3.7 are no longer supported.

For more information about migrating to v4 visit [v3 to v4 migration guide](https://github.com/box/box-python-sdk/blob/combined-sdk/migration-guides/from-v3-to-v4.md)

### What's New in `v4`

With this SDK version, alongside the existing `boxsdk` package, we’re introducing a new `box_sdk_gen` package, which gives you access to:

- **Full API Support** — Complete coverage of the Box API ecosystem, giving you access to all the latest features and functionalities to build feature-rich applications.  

- **Rapid API Updates** — Our new auto-generation approach enables Box API additions within days, ensuring you can leverage the most up-to-date features without delay.  

- **Embedded Documentation** — All objects and parameters are documented directly in the SDK source code, keeping essential information in one place.  

- **Enhanced Convenience Methods** — New methods for authentication, chunk uploads, automatic retries, retry strategy, and more.

### Important Notes

This version allows you to gradually migrate your codebase to the `box_sdk_gen` package. The key differences between the packages are documented in the [package migration guide](https://github.com/box/box-python-sdk/blob/combined-sdk/migration-guides/from-boxsdk-to-box_sdk_gen.md).

Ultimately, we recommend to migrate to `v10` which includes only the generated `box_sdk_gen` package. To migrate from `v4` to `v10` follow this [migration guide](https://github.com/box/box-python-sdk/blob/combined-sdk/migration-guides/from-v4-to-v10.md). 

For more information, see the [SDK versioning strategy document](https://developer.box.com/guides/tooling/sdks/sdk-versioning/). Follow developer changelog for future updates.

## [3.14.0](https://github.com/box/box-python-sdk/compare/v3.13.0...v3.14.0) (2025-04-09)


### New Features and Enhancements:

* Add `stream_file_content` parameter to upload methods ([#890](https://github.com/box/box-python-sdk/issues/890)) ([0e63c00](https://github.com/box/box-python-sdk/commit/0e63c002ee17618c08200c12caae4bb3890b1e90))

## [3.13.0](https://github.com/box/box-python-sdk/compare/v3.12.0...v3.13.0) (2024-08-22)


### New Features and Enhancements:

* Add support for get AI agent default ([#883](https://github.com/box/box-python-sdk/issues/883)) ([c1010e0](https://github.com/box/box-python-sdk/commit/c1010e0349847586a9f00046570e975ec48eb0c5))

## [3.12.0](https://github.com/box/box-python-sdk/compare/v3.11.0...v3.12.0) (2024-08-06)


### New Features and Enhancements:

* add create sign request function with different required parameters ([#878](https://github.com/box/box-python-sdk/issues/878)) ([d972f54](https://github.com/box/box-python-sdk/commit/d972f54dcf9962c6b911422793a682d8f6289f9e))
* Support Box AI features ([#877](https://github.com/box/box-python-sdk/issues/877)) ([3026d2a](https://github.com/box/box-python-sdk/commit/3026d2ab9932cd07aa9ff15a3ac3c3c14d3089b0))

## [3.11.0](https://github.com/box/box-python-sdk/compare/v3.10.0...v3.11.0) (2024-06-07)


### New Features and Enhancements:

* Use upload session `urls` for chunk upload ([#875](https://github.com/box/box-python-sdk/issues/875)) ([c67b03c](https://github.com/box/box-python-sdk/commit/c67b03c7d88533773d62d72f0b626031805d61eb))

## [3.10.0](https://github.com/box/box-python-sdk/compare/v3.9.2...v3.10.0) (2024-05-22)


### New Features and Enhancements:

* Transition to stable status ([#872](https://github.com/box/box-python-sdk/issues/872)) ([6203606](https://github.com/box/box-python-sdk/commit/620360607a51ee302cde61401db1424c9bf48d81))

### Bug Fixes:

* Change exception type for missing location header ([#871](https://github.com/box/box-python-sdk/issues/871)) ([8c5e0ec](https://github.com/box/box-python-sdk/commit/8c5e0eca7e494baa8138dceededa2009abc1717b))
* fix annnotation of oauths access_token ([#855](https://github.com/box/box-python-sdk/issues/855)) ([804780e](https://github.com/box/box-python-sdk/commit/804780e4c8d410590fa20cdb6dd35224d59d2ec0))
* Fix retention policy integration test ([#867](https://github.com/box/box-python-sdk/issues/867)) ([8e0d640](https://github.com/box/box-python-sdk/commit/8e0d6406f26be87799838b0aa57acd62c79d59a2))
* Remove delete classification ([#861](https://github.com/box/box-python-sdk/issues/861)) ([393cfef](https://github.com/box/box-python-sdk/commit/393cfefa57e729f34221a4e5923a4a50532f4013))
* Update exception file get download URL ([#866](https://github.com/box/box-python-sdk/issues/866)) ([94dcbcd](https://github.com/box/box-python-sdk/commit/94dcbcd490d98ff19afd38c9880de8022ad2ec89))

### [3.9.2](https://github.com/box/box-python-sdk/compare/v3.9.1...v3.9.2) (2023-10-18)


### Bug Fixes:

* Remove restriction to version <2 of `urllib3` library ([#851](https://github.com/box/box-python-sdk/issues/851)) ([1dcd82e](https://github.com/box/box-python-sdk/commit/1dcd82e93267bfc68e3a7f8068b3c45ab7e86daf))

### [3.9.1](https://github.com/box/box-python-sdk/compare/v3.9.0...v3.9.1) (2023-09-14)


### Bug Fixes:

* do not retry creating a ZIP when response code is 202 ([#845](https://github.com/box/box-python-sdk/issues/845)) ([3f6ed4e](https://github.com/box/box-python-sdk/commit/3f6ed4e1053a494ed9f2b79828850e059d0a1617)), closes [#844](https://github.com/box/box-python-sdk/issues/844)

## [3.9.0](https://github.com/box/box-python-sdk/compare/v3.8.1...v3.9.0) (2023-09-06)


### New Features and Enhancements:

* adds get sign template and get sign templates methods on Client ([#835](https://github.com/box/box-python-sdk/issues/835)) ([fbc783d](https://github.com/box/box-python-sdk/commit/fbc783d5af2e75f883f1a0051613c513139f68fb))
* Support create sign request with template ID ([#834](https://github.com/box/box-python-sdk/issues/834)) ([4f11d75](https://github.com/box/box-python-sdk/commit/4f11d7596488194fc740936fe987f42864003d41))

### Bug Fixes:

* ChunkedUploader Resume Not Closing ThreadPoolExecutor Instances ([#840](https://github.com/box/box-python-sdk/issues/840)) ([f210f00](https://github.com/box/box-python-sdk/commit/f210f00ad823d7755309f2e8804641e0debf8197))

### [3.8.1](https://github.com/box/box-python-sdk/compare/v3.8.0...v3.8.1) (2023-08-01)


### Bug Fixes:

* Fix JSON response validation retry strategy ([#831](https://github.com/box/box-python-sdk/issues/831)) ([69834eb](https://github.com/box/box-python-sdk/commit/69834eb4c91a5aa4bc294a9fa49ecf753979d029))

## [3.8.0](https://github.com/box/box-python-sdk/compare/v3.7.3...v3.8.0) (2023-07-25)


### New Features and Enhancements:

* Support updating all fields of `collaboration` ([#829](https://github.com/box/box-python-sdk/issues/829)) ([6dc7ecc](https://github.com/box/box-python-sdk/commit/6dc7ecc6f9c94e7531c4147a3645927b85928b2c))

### [3.7.3](https://github.com/box/box-python-sdk/compare/v3.7.2...v3.7.3) (2023-07-07)


### Bug Fixes:

* Stop processing data for logging when logging is disabled and cache response `json` ([#824](https://github.com/box/box-python-sdk/issues/824)) ([3079171](https://github.com/box/box-python-sdk/commit/3079171f8dfc1a4c85f8587e8ce90e8fbd826ee4))

### [3.7.2](https://github.com/box/box-python-sdk/compare/v3.7.1...v3.7.2) (2023-05-26)


### Bug Fixes:

* Use the older version of `urllib3` ([#815](https://github.com/box/box-python-sdk/issues/815)) ([ee29aa3](https://github.com/box/box-python-sdk/commit/ee29aa3fcf9ac71e9866913a87414cf625c0b805))

### [3.7.1](https://github.com/box/box-python-sdk/compare/v3.7.0...v3.7.1) (2023-04-18)


### Bug Fixes:

* Rename filter date parameters in legal hold creation according to the documentation ([#810](https://github.com/box/box-python-sdk/issues/810)) ([f52c66a](https://github.com/box/box-python-sdk/commit/f52c66a8a8399a776493537f692460ace2995e40))

## [3.7.0](https://github.com/box/box-python-sdk/compare/v3.6.2...v3.7.0) (2023-03-08)


### New Features and Enhancements:

* Update `retention_policies` and `retention_policy_assignments` ([#803](https://github.com/box/box-python-sdk/issues/803)) ([8b72f7e](https://github.com/box/box-python-sdk/commit/8b72f7e992bce676723a40ac12bde06c8cca3bfb))
* Use multiple threading for chunked upload ([#800](https://github.com/box/box-python-sdk/issues/800)) ([506ce0d](https://github.com/box/box-python-sdk/commit/506ce0d1e72ab4eeb6c5933a32c753e232a2f624))

### [3.6.2](https://github.com/box/box-python-sdk/compare/v3.6.1...v3.6.2) (2023-02-07)


### Bug Fixes:

* Retry `Connection broken` and `Connection reset` requests errors ([#794](https://github.com/box/box-python-sdk/issues/794)) ([f1a0aa4](https://github.com/box/box-python-sdk/commit/f1a0aa434369f06e80654a9f5c4b796100881aa6))

### [3.6.1](https://github.com/box/box-python-sdk/compare/v3.6.0...v3.6.1) (2023-01-09)


### Bug Fixes:

* Retry CCG and JWT auth requests on connection reset error ([#790](https://github.com/box/box-python-sdk/issues/790)) ([205997d](https://github.com/box/box-python-sdk/commit/205997db9870395b9dd042854c4201338dcf925f)), closes [#789](https://github.com/box/box-python-sdk/issues/789)

## [3.6.0](https://github.com/box/box-python-sdk/compare/v3.5.1...v3.6.0) (2023-01-03)


### New Features and Enhancements:

* Add support marker in trash get items ([#781](https://github.com/box/box-python-sdk/issues/781)) ([e2d1846](https://github.com/box/box-python-sdk/commit/e2d1846818aeccfcba2a2f09a5cd924c9f6cd534))
* Sanitize proxy credentials ([#782](https://github.com/box/box-python-sdk/issues/782)) ([97fb5aa](https://github.com/box/box-python-sdk/commit/97fb5aa2ed72008570abb327269ecec150632af9))

### Bug Fixes:

* Fix index error when getting an empty list of user term of service statuses ([#780](https://github.com/box/box-python-sdk/issues/780)) ([23d763a](https://github.com/box/box-python-sdk/commit/23d763ac4ba592131c43eb0319929db25d041c30))
* Specify which exceptions should be retried ([#784](https://github.com/box/box-python-sdk/issues/784)) ([833cd46](https://github.com/box/box-python-sdk/commit/833cd46bafe774f19925f78600df90477bf07055))

### [3.5.1](https://github.com/box/box-python-sdk/compare/v3.5.0...v3.5.1) (2022-11-30)


### Bug Fixes:

* Renew connection when Connection reset error occurs ([#771](https://github.com/box/box-python-sdk/issues/771)) ([bcaab27](https://github.com/box/box-python-sdk/commit/bcaab277c3cabba498076d066366abbaa5507904)), closes [#756](https://github.com/box/box-python-sdk/issues/756) [#757](https://github.com/box/box-python-sdk/issues/757) [#763](https://github.com/box/box-python-sdk/issues/763) [#765](https://github.com/box/box-python-sdk/issues/765) [#766](https://github.com/box/box-python-sdk/issues/766) [#770](https://github.com/box/box-python-sdk/issues/770)
* Retry JWT auth when got error: required unique `jti` claim. ([#768](https://github.com/box/box-python-sdk/issues/768)) ([878e958](https://github.com/box/box-python-sdk/commit/878e958abfb01740656aaff42492777753e4c8ea))
* Update `pyjtw` dependency to work with Python 3.10 ([#772](https://github.com/box/box-python-sdk/issues/772)) ([b13c5cd](https://github.com/box/box-python-sdk/commit/b13c5cd34105d3f774d3f6d35db7aaf51dd3e247))

## [3.5.0](https://github.com/box/box-python-sdk/compare/v3.4.0...v3.5.0) (2022-09-23)


### New Features and Enhancements:

* Add `redirect_url` and `declined_redirect_url` fields to Sign Request ([#752](https://github.com/box/box-python-sdk/issues/752)) ([5d1f609](https://github.com/box/box-python-sdk/commit/5d1f609ed4c2ddb24bd88ffac256a2809a012698))
* Add support for modifiable retention policies & enable deleting retention policy assignment ([#759](https://github.com/box/box-python-sdk/issues/759)) ([847301b](https://github.com/box/box-python-sdk/commit/847301b43be335365858a80420459dffaada4302))
* Support file request APIs ([#747](https://github.com/box/box-python-sdk/issues/747)) ([71895e3](https://github.com/box/box-python-sdk/commit/71895e33ff7cf339fd8e095a5393f04b86791d5a))

### Bug Fixes:

* Do not log the content of downloaded file ([#760](https://github.com/box/box-python-sdk/issues/760)) ([5d26431](https://github.com/box/box-python-sdk/commit/5d264314f949c1f4d9136efd5cf8f13dd5897c05))
* Fix closing file after chunked upload ([#761](https://github.com/box/box-python-sdk/issues/761)) ([b433692](https://github.com/box/box-python-sdk/commit/b433692ecc07d62d011785a557128c1780ea1647))

## [3.4.0](https://github.com/box/box-python-sdk/compare/v3.3.0...v3.4.0) (2022-07-06)


### New Features and Enhancements:

* Add support for editable shared links for files ([#737](https://github.com/box/box-python-sdk/issues/737)) ([1396200](https://github.com/box/box-python-sdk/commit/1396200c24bf62de63f9cb7949af5997593b9fac))
* Support uploading and deleting user avatar ([#743](https://github.com/box/box-python-sdk/issues/743)) ([fe00a9e](https://github.com/box/box-python-sdk/commit/fe00a9eb3434ee14bc4f01332d54c0272ed5f2d3))

## [3.3.0](https://github.com/box/box-python-sdk/compare/v3.2.0...v3.3.0) (2022-04-28)


### New Features and Enhancements:

* Add support for multiple date time formats ([#722](https://github.com/box/box-python-sdk/issues/722)) ([92364de](https://github.com/box/box-python-sdk/commit/92364de1e7c1eee1e85857546af65c307ca863a0))

### Bug Fixes:

* Add missing fields to metadata template field ([#719](https://github.com/box/box-python-sdk/issues/719)) ([9e574a3](https://github.com/box/box-python-sdk/commit/9e574a3e56f72c0e78a31ddda78bc11d36ff3516)), closes [#717](https://github.com/box/box-python-sdk/issues/717)
* Upload session commit return None on 202 ([#718](https://github.com/box/box-python-sdk/issues/718)) ([86a1856](https://github.com/box/box-python-sdk/commit/86a185630e6cce8f742123c7340da08267621313)), closes [#715](https://github.com/box/box-python-sdk/issues/715)

## [3.2.0](https://github.com/box/box-python-sdk/compare/v3.1.0...v3.2.0) (2022-03-11)


### New Features and Enhancements:

* Add setting `disposition_at` field for files under retention ([#710](https://github.com/box/box-python-sdk/issues/710)) ([91b1373](https://github.com/box/box-python-sdk/commit/91b13730a0beef2cf2a8a8c71087b11557fa5982))
* Add support for Client Credentials Grant authentication method ([#705](https://github.com/box/box-python-sdk/issues/705)) ([d33d16d](https://github.com/box/box-python-sdk/commit/d33d16db656cb5578f057a7e24f5396d635b5361))

### Bug Fixes:

* Add missing `box_sign` object to `__all__` list ([#708](https://github.com/box/box-python-sdk/issues/708)) ([5d80481](https://github.com/box/box-python-sdk/commit/5d8048116640fa672d6a1d700a6c1111faf87bb9))
* Fix `jwt` import errors ([#711](https://github.com/box/box-python-sdk/issues/711)) ([ee7bb6f](https://github.com/box/box-python-sdk/commit/ee7bb6f1dc5aa65dbf6ffeb18ee130f765f7b49b))

## [3.1.0](https://github.com/box/box-python-sdk/compare/v3.0.1...v3.1.0) (2022-02-16)


### New Features and Enhancements:

* Add support for Python 3.10 ([#692](https://github.com/box/box-python-sdk/issues/692)) ([d4aed82](https://github.com/box/box-python-sdk/commit/d4aed82831af97305bace9a4588d27b23856c306))
* Add support for Python 3.8, Python 3.9, `pypy-3.7` and `pypy-3.8`. ([#689](https://github.com/box/box-python-sdk/issues/689)) ([0aa94cc](https://github.com/box/box-python-sdk/commit/0aa94cc8a5c4db0fc204b27a60690b73c98a89cb))
* Deprecate `use_index` parameter from `MDQ` of files/folders ([#666](https://github.com/box/box-python-sdk/issues/666)) ([2595720](https://github.com/box/box-python-sdk/commit/25957204b82c878e15dc3d118505a741171e9772))
* Replace external package `mock` with Python standard library `unittest.mock` ([#697](https://github.com/box/box-python-sdk/issues/697)) ([6fd6366](https://github.com/box/box-python-sdk/commit/6fd63667aa7da4c794b4fb880d5c2949efe0073f))
* Upgrade cryptography library to the most recent version. ([#668](https://github.com/box/box-python-sdk/issues/668)) ([9c94d08](https://github.com/box/box-python-sdk/commit/9c94d0878515dc75c1f267e2fb1f189a852772b6)), closes [#667](https://github.com/box/box-python-sdk/issues/667)

### Bug Fixes:

* `UploadSession.commit` returns `None` when retry limit was reached ([#696](https://github.com/box/box-python-sdk/issues/696)) ([9456fe0](https://github.com/box/box-python-sdk/commit/9456fe0124f4ac4e9c8a7bcc49039f07f310c477))
* Add missing `api_call` decorator for `create_upload_session` ([#686](https://github.com/box/box-python-sdk/issues/686)) ([3510d3a](https://github.com/box/box-python-sdk/commit/3510d3ac085767205854014ecef80fd078d71773))
* Fix chunked upload ([#673](https://github.com/box/box-python-sdk/issues/673)) ([2605fd7](https://github.com/box/box-python-sdk/commit/2605fd782396ad6e42bd11c10f846e771634b7a0)), closes [#671](https://github.com/box/box-python-sdk/issues/671)

## [3.0.1] (2022-01-26)

### Bug Fixes:

-   Move sphinx to test requirements
    ([#662](https://github.com/box/box-python-sdk/pull/662))

## [3.0.0] (2022-01-17)

### ⚠ Breaking Changes:

-   Drop support for python 2.7
    ([#645](https://github.com/box/box-python-sdk/pull/645))
-   Add missing parameter `stream_position` to `get_admin_events` method
    ([#648](https://github.com/box/box-python-sdk/pull/648))
-   Drop support for python 3.5
    ([#654](https://github.com/box/box-python-sdk/pull/654))
-   Remove deprecated code using insensitive language
    ([#651](https://github.com/box/box-python-sdk/pull/651))
-   Enforcing usage of keyword-only arguments in some functions
    ([#656](https://github.com/box/box-python-sdk/pull/656))

### New Features and Enhancements:

-   Remove `six` library and `__future__` imports
    ([#646](https://github.com/box/box-python-sdk/pull/646))
-   Add type hints to method parameters
    ([#650](https://github.com/box/box-python-sdk/pull/650))

### Bug Fixes:

-   Add missing `api_call` decorators on `multiput` calls
    ([#653](https://github.com/box/box-python-sdk/pull/653))
-   Added `py.typed` file for `mypy` to recognise type hints
    ([#657](https://github.com/box/box-python-sdk/pull/657))

## [2.14.0] (2021-12-08)

### New Features and Enhancements:

-   Add `admin_logs_streaming` support for events stream
    ([#623](https://github.com/box/box-python-sdk/pull/623))
-   Add `vanity_name` parameter for creating shared link to
    a file or folder
    ([#637](https://github.com/box/box-python-sdk/pull/637))
-   Add getting files and file versions under retention for a retention
    policy assignment
    ([#633](https://github.com/box/box-python-sdk/pull/633))
-   Support base item operations for WebLink class
    ([#639](https://github.com/box/box-python-sdk/pull/639))

### Bug Fixes:

-   Limit cryptography to version \<3.5.0
    ([#636](https://github.com/box/box-python-sdk/pull/636))
-   Avoid raising 404 when a thumbnail cannot be generated for a file
    ([#642](https://github.com/box/box-python-sdk/pull/642))

## [2.13.0] (2021-09-30)

### New Features and Enhancements:

-   Sensitive language replacement
    ([#609](https://github.com/box/box-python-sdk/pull/609))
-   Add BoxSign support
    ([#617](https://github.com/box/box-python-sdk/pull/617))

### Bug Fixes:

-   Upgrade cryptography to version 3
    ([#620](https://github.com/box/box-python-sdk/pull/620))

## [2.12.1] (2021-06-16)

### Bug Fixes:

-   Fix bug when thumbnail representations are not found
    ([#597](https://github.com/box/box-python-sdk/pull/597))

## [2.12.0] (2021-04-16)

### New Features and Enhancements:

-   Add metadata query functionality
    ([#574](https://github.com/box/box-python-sdk/pull/574))
-   Add folder lock functionality
    ([#581](https://github.com/box/box-python-sdk/pull/581))
-   Add search query support for the
    `include_recent_shared_links` field
    ([#582](https://github.com/box/box-python-sdk/pull/582))
-   Update `get_groups()` to use documented parameter to
    filter by name
    ([#586](https://github.com/box/box-python-sdk/pull/586))

## [2.11.0] (2021-01-11)

### New Features and Enhancements:

-   Deprecate and add method for getting a thumbnail
    ([#572](https://github.com/box/box-python-sdk/pull/572))

## [2.10.0] (2020-10-02)

### New Features and Enhancements:

-   Add support for `copyInstanceOnItemCopy` field for
    metadata templates
    ([#546](https://github.com/box/box-python-sdk/pull/546))
-   Allow creating tasks with the `action` and
    `completion_rule` parameters
    ([#544](https://github.com/box/box-python-sdk/pull/544))
-   Add zip functionality
    ([#539](https://github.com/box/box-python-sdk/pull/539))

### Bug Fixes:

-   Fix bug with updating a collaboration role to owner
    ([#536](https://github.com/box/box-python-sdk/pull/536))
-   Allow ints to be passed in as item IDs
    ([#530](https://github.com/box/box-python-sdk/pull/530))

## [2.9.0] (2020-06-23)

-   Fix exception handling for OAuth
-   Fix path parameter sanitization

## [2.8.0] (2020-04-24)

-   Added support for token exchange using shared links
-   Added the ability to pass in a SHA1 value for file uploads

## [2.7.1] (2020-01-21)

-   Fixed bug in `_get_retry_request_callable` introduced
    in release 2.7.0 which caused chunked uploads to fail

## [2.7.0] (2020-01-16)

-   Fixed bug in `get_admin_events` function which caused
    errors when the optional `event_types` parameter was
    omitted.
-   Add marker based pagination for listing users.
-   Added support for more attribute parameters when uploading new files
    and new versions of existing files.
-   Combined preflight check and lookup of accelerator URL into a single
    request for uploads.
-   Fixed JWT retry logic so a new JTI claim is generated on each retry.
-   Fixed bug where JWT authentication requests returned incorrect error
    codes.
-   Fixed retry logic so when a `Retry-After` header is
    passed back from the API, the SDK waits for the amount of time
    specified in the header before retrying.

## [2.6.1] (2019-10-24)

-   Added `api_call` decorator for copy method.

## [2.6.0] (2019-08-29)

-   Added a new get events function with created_before, created_after,
    and event_type parameters

## [2.5.0] (2019-06-20)

-   Allowed passing `None` to clear configurable_permission
    field in the add_member() method.

## [2.4.1] (2019-05-16)

-   Patch release for issues with v2.4.0.

## [2.4.0] (2019-05-16)

-   Added ability to set metadata on a
    [file](https://github.com/box/box-python-sdk/blob/main/docs/usage/files.md#set-metadata)
    or a
    [folder](https://github.com/box/box-python-sdk/blob/main/docs/usage/folders.md#set-metadata)

## [2.3.2] (2019-03-29)

-   Fixing an issue in v2.3.1 where package could not be installed.

## [2.3.1] (2019-03-29)

-   Fixing an issue in v2.3.0 where package could not be installed.

## [2.3.0] (2019-03-28)

-   Added the ability to set [file description upon
    upload](https://github.com/box/box-python-sdk/blob/main/docs/usage/files.md#upload-a-file)
-   Added support for [basic authenticated proxy and unauthenticated
    proxy](https://github.com/box/box-python-sdk/blob/main/docs/usage/configuration.md#proxy)

## [2.2.2] (2019-03-14)

-   Updated requests-toolbelt dependency restriction.

## [2.2.1] (2019-02-15)

-   Fixing an issue in v2.2.0 where package could not be installed.

## [2.2.0] (2019-02-14)

-   Added abilty for user to [retrieve an
    avatar](https://github.com/box/box-python-sdk/blob/main/docs/usage/user.md#get-the-avatar-for-a-user)
    for a user.
-   Changed retry strategy to use exponential backoff with randomized
    jitter.

## [2.1.0] (2019-02-07)

-   Added ability for user to [chunk upload
    files](https://github.com/box/box-python-sdk/blob/main/docs/usage/files.md#chunked-upload)
    and resume uploads for interrupted uploads.
-   Added ability to [verify webhook
    message](https://github.com/box/box-python-sdk/blob/main/docs/usage/webhook.md#validate-webhook-message).
-   Added ability for user to add metadata classification to
    [files](https://github.com/box/box-python-sdk/blob/main/docs/usage/files.md#set-a-classification)
    and
    [folders](https://github.com/box/box-python-sdk/blob/main/docs/usage/folders.md#set-a-classification).
-   Bugfix where calling `.response_object()` method on an API object
    could throw.

## [2.0.0]

### ⚠ Breaking Changes

-   Python 2.6 is no longer supported.

-   Python 3.3 is no longer supported.

-   `client.search()` now returns a `Search` object that exposes a
    `query()` method to call the Search API. Use
    `client.search().query(**search_params)` instead of
    `client.search(**search_params)`.

-   `client.get_memberships(...)` has a change in signature. The limit
    and offset parameters have swapped positions to keep consistency
    with the rest of the SDK.

-   `client.groups(...)` has been changed to `client.get_groups`. The
    limit and offset parameters have swapped positions.

-   The `unshared_at` parameter for `item.create_shared_link(...)` and
    `file.get_shared_link_download_url(...)` now takes an
    https://tools.ietf.org/html/rfc3339#section-5.8
    `unicode` string instead of a `datetime.date`. Users migrating from
    v1.x can pass the value of `date.isoformat()` instead of the `date`
    object itself.

-   `Events.get_events(...)` now returns a list of `Event` instances
    rather than a list of `dict` representing events. `Event` inherits
    from `Mapping` but will not have all the same capabilities as
    `dict`.

    -   Your code is affected if you use `Events.get_events(...)` and
        expect a list of `dict` rather than a list of `Mapping`. For
        example, if you use `__setitem__` (`event['key'] = value`),
        `update()`, `copy()`, or if your code depends on the `str` or
        `repr` of the `Event`. Use of `__getitem__` (`event['key']`),
        `get()`, and other `Mapping` methods is unaffected. See
        <https://docs.python.org/2.7/library/collections.html#collections-abstract-base-classes>
        for methods supported on `Mapping` instances.
    -   Migration: If you still need to treat an `Event` as a `dict`,
        you can get a deepcopy of the original `dict` using the new
        property on `BaseAPIJSONObject`, `response_object`.

-   `LoggingNetwork` has been removed. Logging calls are now made from
    the `DefaultNetwork` class. In addition, the logging format strings
    in this class have changed in a way that will break logging for any
    applications that have overridden any of these strings. They now use
    keyword format placeholders instead of positional placeholders. All
    custom format strings will now have to use the same keyword format
    placeholders. Though this is a breaking change, the good news is
    that using keyword format placeholders means that any future changes
    will be automatically backwards-compatibile (as long as there
    aren\'t any changes to change/remove any of the keywords).

-   `File.update_contents()` and `File.update_contents_with_stream()`
    now correctly return a `File` object with the correct internal JSON
    structure. Previously it would return a `File` object where the file
    JSON is hidden inside `file['entries'][0]`. This is a bugfix, but
    will be a breaking change for any clients that have already written
    code to handle the bug.

-   Comparing two objects (e.g. a `File` and a `Folder`) that have the
    same Box ID but different types with `==` will now correctly return
    `False`.

-   The following methods now return iterators over the entire
    collection of returned objects, rather than a single page:

    -   `client.users()`
    -   `client.groups()`
    -   `client.search().query()`
    -   `folder.get_items()`

    Since `folder.get_items()` now returns an iterator,
    `folder.get_items_limit_offset()` and `folder.get_items_marker()`
    have been removed. To use marker based paging with
    `folder.get_items()`, pass the `use_marker=True` parameter and
    optionally specify a `marker` parameter to begin paging from that
    point in the collection.

    Additionally, `group.membership()` has been renamed to
    `group.get_memberships()`, and returns an iterator of membership
    objects. This method no longer provides the option to return tuples
    with paging information.

-   The `Translator` class has been reworked; `translator.get(...)`
    still returns the constructor for the object class corresponding to
    the passed in type, but `translator.translate(...)` now takes a
    `Session` and response object directly and produces the translated
    object. This method will also translate any nested objects found.

    -   This change obviates the need for `GroupMembership` to have a
        custom constructor; it now uses the default `BaseObject`
        constructor.

### Features

-   All publicly documented API endpoints and parameters should now be
    supported by the SDK
-   Added more flexibility to the object translation system:
    -   Can create non-global `Translator` instances, which can extend
        or not-extend the global default `Translator`.
    -   Can initialize `BoxSession` with a custom `Translator`.
    -   Can register custom subclasses on the `Translator` which is
        associated with a `BoxSession` or a `Client`.
    -   All translation of API responses now use the `Translator` that
        is referenced by the `BoxSession`, instead of directly using the
        global default `Translator`.
    -   Nested objects are now translated by `translator.translate()`
-   When the `auto_session_renewal` is `True` when calling any of the
    request methods on `BoxSession`, if there is no access token,
    `BoxSession` will renew the token before making the request.
    This saves an API call.
-   Auth objects can now be closed, which prevents them from being used
    to request new tokens. This will also revoke any existing tokens
    (though that feature can be disabled by passing `revoke=False`).
    Also introduces a `closing()` context manager method, which will
    auto-close the auth object on exit.
-   Various enhancements to the `JWTAuth` baseclass:
    -   The `authenticate_app_user()` method is renamed to
        `authenticate_user()`, to reflect that it may now be used to
        authenticate managed users as well. See the method docstring for
        details. `authenticate_app_user()` is now an alias of
        `authenticate_user()`, in order to not introduce an unnecessary
        backwards-incompatibility.
    -   The `user` argument to `authenticate_user()` may now be either a
        user ID string or a `User` instance. Before it had to be a
        `User` instance.
    -   The constructor now accepts an optional `user` keyword argument,
        which may be a user ID string or a `User` instance. When this is
        passed, `authenticate_user()` and can be called without passing
        a value for the `user` argument. More importantly, this means
        that `refresh()` can be called immediately after construction,
        with no need for a manual call to `authenticate_user()`.
        Combined with the aforementioned improvement to the
        `auto_session_renewal` functionality of `BoxSession`, this means
        that authentication for `JWTAuth` objects can be done completely
        automatically, at the time of first API call.
    -   The constructor now supports passing the RSA private key in two
        different ways: by file system path (existing functionality), or
        by passing the key data directly (new functionality). The
        `rsa_private_key_file_sys_path` parameter is now optional, but
        it is required to pass exactly one of
        `rsa_private_key_file_sys_path` or `rsa_private_key_data`.
    -   Document that the `enterprise_id` argument to `JWTAuth` is
        allowed to be `None`.
    -   `authenticate_instance()` now accepts an `enterprise` argument,
        which can be used to set and authenticate as the enterprise
        service account user, if `None` was passed for `enterprise_id`
        at construction time.
    -   Authentications that fail due to the expiration time not falling
        within the correct window of time are now automatically retried
        using the time given in the Date header of the Box API response.
        This can happen naturally when the system time of the machine
        running the Box SDK doesn\'t agree with the system time of the
        Box API servers.
-   Added an `Event` class.
-   Moved `metadata()` method to `Item` so it\'s now available for
    `Folder` as well as `File`.
-   The `BaseAPIJSONObject` baseclass (which is a superclass of all API
    response objects) now supports `__contains__` and `__iter__`. They
    behave the same as for `Mapping`. That is, `__contains__` checks for
    JSON keys in the object, and `__iter__` yields all of the object\'s
    keys.
-   Added a `RecentItem` class.
-   Added `client.get_recent_items()` to retrieve a user\'s recently
    accessed items on Box.
-   Added support for the `can_view_path` parameter when creating new
    collaborations.
-   Added `BoxObjectCollection` and subclasses
    `LimitOffsetBasedObjectCollection` and `MarkerBasedObjectCollection`
    to more easily manage paging of objects from an endpoint. These
    classes manage the logic of constructing requests to an endpoint and
    storing the results, then provide `__next__` to easily iterate over
    the results. The option to return results one by one or as a `Page`
    of results is also provided.
-   Added a `downscope_token()` method to the `Client` class. This
    generates a token that has its permissions reduced to the provided
    scopes and for the optionally provided `File` or `Folder`.
-   Added methods for configuring `JWTAuth` from config file:
    `JWTAuth.from_settings_file` and `JWTAuth.from_settings_dictionary`.
-   Added `network_response` property to `BoxOAuthException`.
-   API Configuration can now be done per `BoxSession` instance.

### Other

-   Added extra information to `BoxAPIException`.
-   Added `collaboration()` method to `Client`.
-   Reworked the class hierarchy. Previously, `BaseEndpoint` was the
    parent of `BaseObject` which was the parent of all smart objects.
    Now `BaseObject` is a child of both `BaseEndpoint` and
    `BaseAPIJSONObject`. `BaseObject` is the parent of all objects that
    are a part of the REST API. Another subclass of `BaseAPIJSONObject`,
    `APIJSONObject`, was created to represent pseudo-smart objects such
    as `Event` that are not directly accessible through an API endpoint.
-   Added `network_response_constructor` as an optional property on the
    `Network` interface. Implementations are encouraged to override this
    property, and use it to construct `NetworkResponse` instances. That
    way, subclass implementations can easily extend the functionality of
    the `NetworkResponse`, by re-overriding this property. This property
    is defined and used in the `DefaultNetwork` implementation.
-   Move response logging to a new `LoggingNetworkResponse` class (which
    is made possible by the aforementioned
    `network_response_constructor` property). Now the SDK decides
    whether to log the response body, based on whether the caller reads
    or streams the content.
-   Add more information to the request/response logs from
    `LoggingNetwork`.
-   Add logging for request exceptions in `LoggingNetwork`.
-   Bugfix so that the return value of `JWTAuth.refresh()` correctly
    matches that of the auth interface (by returning a tuple of ((access
    token), (refresh token or None)), instead of just the access token).
    In particular, this fixes an exception in `BoxSession` that always
    occurred when it tried to refresh any `JWTAuth` object.
-   Fixed an exception that was being raised from
    `ExtendableEnumMeta.__dir__()`.
-   CPython 3.6 support.
-   Increased required minimum version of six to 1.9.0.

## [1.5.3] (2016-05-26)

-   Bugfix so that `JWTAuth` opens the PEM private key file in `'rb'`
    mode.

## [1.5.2] (2016-05-19)

-   Bugfix so that `OAuth2` always has the correct tokens after a call
    to `refresh()`.

## [1.5.1] (2016-03-23)

-   Added a `revoke()` method to the `OAuth2` class. Calling it will
    revoke the current access/refresh token pair.

## [1.5.0] (2016-03-17)

-   Added a new class, `LoggingClient`. It\'s a `Client` that uses the
    `LoggingNetwork` class so that requests to the Box API and its
    responses are logged.
-   Added a new class, `DevelopmentClient` that combines `LoggingClient`
    with the existing `DeveloperTokenClient`. This client is ideal for
    exploring the Box API or for use when developing your application.
-   Made the `oauth` parameter to `Client` optional. The constructor now
    accepts new parameters that it will use to construct the `OAuth2`
    instance it needs to auth with the Box API.
-   Changed the default User Agent string sent with requests to the Box
    API. It is now \'box-python-sdk-\<version\>\'.
-   Box objects have an improved `__repr__`, making them easier to
    identify during debugging sessions.
-   Box objects now implement `__dir__`, making them easier to explore.
    When created with a Box API response, these objects will now include
    the API response fields as attributes.

## [1.4.2] (2016-02-23)

-   Make sure that `__all__` is only defined once, as a list of `str`.
    Some programs (e.g. PyInstaller) naively parse \_\_init\_\_.py
    files, and if `__all__` is defined twice, the second one will be
    ignored. This can cause `__all__` to appear as a list of `unicode`
    on Python 2.

-   Create wheel with correct conditional dependencies and license file.

-   Change the `license` meta-data from the full license text, to just a
    short string, as specified in \[1\]\[2\].

    \[1\]
    \<<https://docs.python.org/3.5/distutils/setupscript.html#additional-meta-data>\>

    \[2\] \<<https://www.python.org/dev/peps/pep-0459/#license>\>

-   Include entire test/ directory in source distribution.
    test/\_\_init\_\_.py was previously missing.

-   Update documentation.

## [1.4.1] (2016-02-11)

-   Files now support getting a direct download url.

## [1.4.0] (2016-01-05)

-   Added key id parameter to JWT Auth.

## [1.3.3] (2016-01-04)

### Bugfixes

-   Fixed import error for installations that don\'t have redis
    installed.
-   Fixed use of `raw_input` in the developer token auth for py3
    compatibility.

## [1.3.3] (2015-12-22)

-   Added a new class, `DeveloperTokenClient` that makes it easy to get
    started using the SDK with a Box developer token. It uses another
    new class, `DeveloperTokenAuth` for auth.

### Bugfixes

-   Added limit, offset, and filter_term parameters to `client.users()`
    to match up with the Box API.

## [1.3.2] (2015-11-16)

-   Fix `boxsdk.util.log.setup_logging()` on Python 3.

## [1.3.1] (2015-11-06)

-   Add requests-toolbelt to setup.py (it was accidentally missing from
    1.3.0).

## [1.3.0] (2015-11-05)

-   CPython 3.5 support.
-   Support for cryptography\>=1.0 on PyPy 2.6.
-   Travis CI testing for CPython 3.5 and PyPy 2.6.0.
-   Added a logging network class that logs requests and responses.
-   Added new options for auth classes, including storing tokens in
    Redis and storing them on a remote server.
-   Stream uploads of files from disk.

## [1.2.2] (2015-07-22)

-   The SDK now supports setting a password when creating a shared link.

## [1.2.1] (2015-07-22)

### Bugfixes

-   Fixed an ImportError for installs that didn\'t install the \[jwt\]
    extras.

## [1.2.0] (2015-07-13)

-   Added support for Box Developer Edition. This includes JWT auth
    (auth as enterprise or as app user), and `create_user`
    functionality.
-   Added support for setting shared link expiration dates.
-   Added support for setting shared link permissions.
-   Added support for \'As-User\' requests. See
    <https://developer.box.com/en/guides/authentication/oauth2/as-user/>
-   Improved support for accessing shared items. Items returned from the
    `client.get_shared_item` method will remember the shared link (and
    the optionally provided shared link password) so methods called on
    the returned items will be properly authorized.

## [1.1.7] (2015-05-28)

-   Add context_info from failed requests to BoxAPIException instances.

### Bugfixes

-   `Item.remove_shared_link()` was trying to return an incorrect
    (according to its own documentation) value, and was also attempting
    to calculate that value in a way that made an incorrect assumption
    about the API response. The latter problem caused invocations of the
    method to raise TypeError. The method now handles the response
    correctly, and correctly returns type `bool`.

## [1.1.6] (2015-04-17)

-   Added support for the Box accelerator API for premium accounts.

## [1.1.5] (2015-04-03)

-   Added support for preflight check during file uploads and updates.

## [1.1.4] (2015-04-01)

-   Added support to the search endpoint for metadata filters.
-   Added support to the search endpoint for filtering based on result
    type and content types.

## [1.1.3] (2015-03-26)

-   Added support for the /shared_items endpoint.
    `client.get_shared_item` can be used to get information about a
    shared link. See <https://developers.box.com/docs/#shared-items>

## [1.1.2] (2015-03-20)

### Bugfixes

-   Certain endpoints (e.g. search, get folder items) no longer raise an
    exception when the response contains items that are neither files
    nor folders.

## [1.1.1] (2015-03-11)

-   A minor change to namespacing. The `OAuth2` class can now be
    imported directly from `boxsdk`. Demo code has been updated to
    reflect the change.

## [1.1.0] (2015-03-02)

### Features

-   The SDK now supports Box metadata. See the [metadata
    docs](https://developers.box.com/metadata-api/) for more
    information.
-   The object paging API has been improved. SDK extensions that need
    fine-grained control over when the next "page" of API results will
    be fetched can now do that.

### Example Code

-   The example code has been improved to be more robust and to work
    with all Python versions supported by the SDK (CPython 2.6-2.7,
    CPython 3.3-3.4, and PyPy).
-   The example code has an example on how to use the new metadata
    feature.
-   The README has improved code examples.

### Bugfixes

-   Oauth2 redirect URIs containing non-ASCII characters are now
    supported.
