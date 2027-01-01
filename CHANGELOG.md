## [5.0.3](https://github.com/Undistraction/warp-grid/compare/v5.0.2...v5.0.3) (2027-01-01)

### Bug Fixes

* Publish self-contained types and update the build tools ([#63](https://github.com/Undistraction/warp-grid/issues/63)) ([6abe371](https://github.com/Undistraction/warp-grid/commit/6abe37158d15a931a1fe811e7e54d9c6e0bfa2c8))

## [5.0.2](https://github.com/Undistraction/warp-grid/compare/v5.0.1...v5.0.2) (2026-12-31)

### Bug Fixes

* **deps:** Update dependency ml-matrix to v6.15.1 ([#42](https://github.com/Undistraction/warp-grid/issues/42)) ([e67586f](https://github.com/Undistraction/warp-grid/commit/e67586f869d89bb16677747783f802789d025210))

## [5.0.1](https://github.com/Undistraction/warp-grid/compare/v5.0.0...v5.0.1) (2026-02-23)

### Bug Fixes

* Incorrect type ([e0f9d85](https://github.com/Undistraction/warp-grid/commit/e0f9d85bf813bc19ee547ea2c724d64012bdf0f6))
* Incorrect value in validation error message ([bedc338](https://github.com/Undistraction/warp-grid/commit/bedc3380e98369ff9d2fa23594aaa74fb28ec169))
* Set ValidationError name ([0a1d9ef](https://github.com/Undistraction/warp-grid/commit/0a1d9efc4ed77d81187fcee05543c761f1c16517))
* Use correct error type in validations ([8866318](https://github.com/Undistraction/warp-grid/commit/8866318e4d522a75a7356bbd9e532676f64a6071))

### Performance Improvements

* Add basic benchmarks ([232ec91](https://github.com/Undistraction/warp-grid/commit/232ec9199a41fb974216066ba53fc6712e457cee))
* Add bench for nested grid ([74c53d0](https://github.com/Undistraction/warp-grid/commit/74c53d01508c6747975c991d3b52b3db17ec0830))
* Calcualate non-gutter steps in outer function ([241622f](https://github.com/Undistraction/warp-grid/commit/241622f4eec9ac7b81cb0c104334b7bd4f39ca77))
* Ensure expensive functions are only executed once ([bf2db3d](https://github.com/Undistraction/warp-grid/commit/bf2db3d55a4a839f96a00006530a37b419fb2fed))
* Mutate array instead of reducing ([9c20bba](https://github.com/Undistraction/warp-grid/commit/9c20bbab09f5df0d389cac8ce8c5535a0ee61eda))
* Precompute transformation matrix ([56485ae](https://github.com/Undistraction/warp-grid/commit/56485ae5127bf862c742da75f175ddb8b4a96adf))
* Remove stale validation check ([59a2690](https://github.com/Undistraction/warp-grid/commit/59a2690c22b5e563c4aae9a016a429677eb6c8fe))
* Use for loop to allow early return ([eb98cc5](https://github.com/Undistraction/warp-grid/commit/eb98cc582950f0158987f58f6817f0953232487e))
* Use separate calls to clampT instead of mapping over obj ([83f8c1a](https://github.com/Undistraction/warp-grid/commit/83f8c1a0a969caa3118111d86194f9a18d2ad2f6))

## [5.0.0](https://github.com/undistraction/warp-grid/compare/v4.2.0...v5.0.0) (2025-05-20)

### ⚠ BREAKING CHANGES

* API change

### Miscellaneous Chores

* Force major version bump ([a885d63](https://github.com/undistraction/warp-grid/commit/a885d63c38a4c9c4866e26f6db999146927e13fa))

## [4.2.0](https://github.com/undistraction/warp-grid/compare/v4.1.1...v4.2.0) (2025-05-20)

### Features

* Switch to named export for warpGrid ([144e159](https://github.com/undistraction/warp-grid/commit/144e1598dfd43e281925dbb1760bf8963c06f305))

## [4.1.1](https://github.com/undistraction/warp-grid/compare/v4.1.0...v4.1.1) (2025-05-20)

## [4.1.0](https://github.com/undistraction/warp-grid/compare/v4.0.4...v4.1.0) (2025-05-20)

### Features

* Switch tests to TS ([44154b3](https://github.com/undistraction/warp-grid/commit/44154b35f0b7bb2ec90a4f6e6d7450f2aa9b7c0a))

### Bug Fixes

* Consolodate step types ([30cd142](https://github.com/undistraction/warp-grid/commit/30cd14203079b0da580f09e58346c1d8ac54582f))

## [4.0.4](https://github.com/undistraction/warp-grid/compare/v4.0.3...v4.0.4) (2025-03-24)

### Bug Fixes

* Prevent edge case with absolute values ([fd6d578](https://github.com/undistraction/warp-grid/commit/fd6d578878f2815623eafd6b41890943c37a4b75))

## [4.0.3](https://github.com/undistraction/warp-grid/compare/v4.0.2...v4.0.3) (2025-03-24)

### Bug Fixes

* Allow fractional pixel values in pixel-string regexp ([46c995f](https://github.com/undistraction/warp-grid/commit/46c995f233e110c2ba1a47f37e0d8de5c22d8e10))

## [4.0.2](https://github.com/undistraction/warp-grid/compare/v4.0.1...v4.0.2) (2025-01-15)

### Bug Fixes

* **deps:** Bump coons-patch for validation fix ([42accc9](https://github.com/undistraction/warp-grid/commit/42accc92a9bb799c96c16cf7f0df0577c75911df))

## [4.0.1](https://github.com/undistraction/warp-grid/compare/v4.0.0...v4.0.1) (2025-01-15)

### Bug Fixes

* Incorrect intersections ([05e3b8a](https://github.com/undistraction/warp-grid/commit/05e3b8a1318da32095f5de4e28ee9a0186879148))

## [4.0.0](https://github.com/undistraction/warp-grid/compare/v3.0.2...v4.0.0) (2025-01-15)

### ⚠ BREAKING CHANGES

* Cheat to make refactor available

### Bug Fixes

* Tell semanitc release to publish ([75b840c](https://github.com/undistraction/warp-grid/commit/75b840c28cb32cada9d85ef83460c9a091053e12))

## [3.0.2](https://github.com/undistraction/warp-grid/compare/v3.0.1...v3.0.2) (2025-01-14)

### Bug Fixes

* Make getCellBounds config optional ([1769d05](https://github.com/undistraction/warp-grid/commit/1769d0537432d82cf46740e12702e92b6ef4d43a))

## [3.0.1](https://github.com/undistraction/warp-grid/compare/v3.0.0...v3.0.1) (2025-01-14)

### Bug Fixes

* Clamp getIntersections params ([afab012](https://github.com/undistraction/warp-grid/commit/afab0126f544728e16ac2848426fbd449c9d632e))

## [3.0.0](https://github.com/undistraction/warp-grid/compare/v2.4.4...v3.0.0) (2025-01-14)

### ⚠ BREAKING CHANGES

* This contains changes to functionality and API.

### Features

* API improvments including adding support for absolute steps and gutters ([#16](https://github.com/undistraction/warp-grid/issues/16)) ([ab0abb0](https://github.com/undistraction/warp-grid/commit/ab0abb0c1262a0232c8ef2160d7c5702ad47ff3d))

## [3.0.0-next.1](https://github.com/undistraction/warp-grid/compare/v2.4.4...v3.0.0-next.1) (2025-01-14)

### ⚠ BREAKING CHANGES

* This is a breaking change
* Update dependencies
* The API has changed.

### Features

* Add clamping ([4617a24](https://github.com/undistraction/warp-grid/commit/4617a247ef4ce1741ba7a30fe15fb3977f8e69aa))
* API changes ([95ef751](https://github.com/undistraction/warp-grid/commit/95ef75186038d8df4a5cad41705b835344b42a2d))
* Integrate coons-patch API changes ([2467802](https://github.com/undistraction/warp-grid/commit/246780286bb5643c6b1d9477139f1f76564ea06d))
* WIP ([5e7f684](https://github.com/undistraction/warp-grid/commit/5e7f6840353d2098525403ddcd14c920d9fec133))
* WIP ([385045a](https://github.com/undistraction/warp-grid/commit/385045aacfab3681fcf29d807107e390d22aa6da))
* WIP ([2bdb4d0](https://github.com/undistraction/warp-grid/commit/2bdb4d0fd89111ff0741b92bd304a9b25e9f0de9))
* WIP ([bcb389e](https://github.com/undistraction/warp-grid/commit/bcb389e4bb63a4e8106738e9860ccb51ae5b16ec))
* WIP ([5c992e9](https://github.com/undistraction/warp-grid/commit/5c992e98c192ed0eb6cd4b5f46e12f730cb3a908))
* WIP ([8222b78](https://github.com/undistraction/warp-grid/commit/8222b782b3f4b5646e088a07c01877780da05696))

### Bug Fixes

* Force publish ([3e015e1](https://github.com/undistraction/warp-grid/commit/3e015e1759eaf586051bbad098ebf4103a5d4f79))
* Update dependencies ([f776dff](https://github.com/undistraction/warp-grid/commit/f776dffdbbb4dc1475d357db0062e59957ddc29f))

## [3.0.0-next.1](https://github.com/undistraction/warp-grid/compare/v2.4.4...v3.0.0-next.1) (2025-01-14)

### ⚠ BREAKING CHANGES

* This is a breaking change
* Update dependencies
* The API has changed.

### Features

* Add clamping ([4617a24](https://github.com/undistraction/warp-grid/commit/4617a247ef4ce1741ba7a30fe15fb3977f8e69aa))
* API changes ([95ef751](https://github.com/undistraction/warp-grid/commit/95ef75186038d8df4a5cad41705b835344b42a2d))
* Integrate coons-patch API changes ([2467802](https://github.com/undistraction/warp-grid/commit/246780286bb5643c6b1d9477139f1f76564ea06d))
* WIP ([5e7f684](https://github.com/undistraction/warp-grid/commit/5e7f6840353d2098525403ddcd14c920d9fec133))
* WIP ([385045a](https://github.com/undistraction/warp-grid/commit/385045aacfab3681fcf29d807107e390d22aa6da))
* WIP ([2bdb4d0](https://github.com/undistraction/warp-grid/commit/2bdb4d0fd89111ff0741b92bd304a9b25e9f0de9))
* WIP ([bcb389e](https://github.com/undistraction/warp-grid/commit/bcb389e4bb63a4e8106738e9860ccb51ae5b16ec))
* WIP ([5c992e9](https://github.com/undistraction/warp-grid/commit/5c992e98c192ed0eb6cd4b5f46e12f730cb3a908))
* WIP ([8222b78](https://github.com/undistraction/warp-grid/commit/8222b782b3f4b5646e088a07c01877780da05696))

### Bug Fixes

* Force publish ([3e015e1](https://github.com/undistraction/warp-grid/commit/3e015e1759eaf586051bbad098ebf4103a5d4f79))
* Update dependencies ([f776dff](https://github.com/undistraction/warp-grid/commit/f776dffdbbb4dc1475d357db0062e59957ddc29f))

## [3.0.0-next.1](https://github.com/undistraction/warp-grid/compare/v2.5.0-next.1...v3.0.0-next.1) (2025-01-13)

### ⚠ BREAKING CHANGES

* The API has changed.

### Features

* API changes ([fb60c36](https://github.com/undistraction/warp-grid/commit/fb60c366788e12caa483fb27b89a9076e78de665))
* WIP ([f07440f](https://github.com/undistraction/warp-grid/commit/f07440f3e9695d8fa4931b3ad5557383303a0086))
* WIP ([75a4478](https://github.com/undistraction/warp-grid/commit/75a447869e122a39cd2fff4c6d99e32bcbeaf2da))

## [2.5.0-next.1](https://github.com/undistraction/warp-grid/compare/v2.4.4...v2.5.0-next.1) (2025-01-09)

### Features

* Integrate coons-patch API changes ([f36dbda](https://github.com/undistraction/warp-grid/commit/f36dbda99de99a7f66dd022a104e2863fd91a85e))
* WIP ([fe1cf30](https://github.com/undistraction/warp-grid/commit/fe1cf30c0e78630f6b9c7739c20ac59e580def5f))
* WIP ([e1a89cf](https://github.com/undistraction/warp-grid/commit/e1a89cffa75f568b0e985db222dd2bb38972f698))

## [2.4.4](https://github.com/undistraction/warp-grid/compare/v2.4.3...v2.4.4) (2024-10-15)

### Bug Fixes

* Inverted gaps ([b048c20](https://github.com/undistraction/warp-grid/commit/b048c203be5d49386f2002c8b4d0bd31bcf17a6e))

## [2.4.3](https://github.com/undistraction/warp-grid/compare/v2.4.2...v2.4.3) (2024-10-14)

### Bug Fixes

- Cell bound order ([da6fe95](https://github.com/undistraction/warp-grid/commit/da6fe956ec0e9af486e1a161bd80c604d99549b3))

## [2.4.2](https://github.com/undistraction/warp-grid/compare/v2.4.1...v2.4.2) (2024-10-13)

### Bug Fixes

- Missing types in GridApi ([04ca8dd](https://github.com/undistraction/warp-grid/commit/04ca8dde9c04751119e79f19062ad9546acd1a25))

## [2.4.1](https://github.com/undistraction/warp-grid/compare/v2.4.0...v2.4.1) (2024-10-13)

### Bug Fixes

- Export new CellBoundsOrder enum ([ea8c8f0](https://github.com/undistraction/warp-grid/commit/ea8c8f05741fb7e3dcc0bea8f10ce2c28195e7f0))

## [2.4.0](https://github.com/undistraction/warp-grid/compare/v2.3.0...v2.4.0) (2024-10-12)

### Features

- Allow control over order cell bounds are returned in ([3d4af07](https://github.com/undistraction/warp-grid/commit/3d4af0712bd924c386e49179c21a4e56b2e49c28))

## [2.3.0](https://github.com/undistraction/warp-grid/compare/v2.2.0...v2.3.0) (2024-10-12)

### Features

- Add config to api funcs to control bounds curve order ([b255096](https://github.com/undistraction/warp-grid/commit/b25509688fa7adf4b2b81288531a56b819346fcb))

## [2.2.0](https://github.com/undistraction/warp-grid/compare/v2.1.2...v2.2.0) (2024-10-11)

### Features

- Expose row and cell indices as meta on BoundingCurves returned from API ([aa5f485](https://github.com/undistraction/warp-grid/commit/aa5f485d40c596acdf1f1f40833f4ce3dd5b9cb6))

### Bug Fixes

- Missing typing for bounding curves meta ([4b1cbc3](https://github.com/undistraction/warp-grid/commit/4b1cbc3a81f3678ab04b01a16d3ef93674dadb43))

## [2.1.2](https://github.com/undistraction/warp-grid/compare/v2.1.1...v2.1.2) (2024-10-10)

### Bug Fixes

- Make bezierEasing optional ([930486a](https://github.com/undistraction/warp-grid/commit/930486a186017b0b72142ee7acaca3317df64ad3))

## [2.1.1](https://github.com/undistraction/warp-grid/compare/v2.1.0...v2.1.1) (2024-09-22)

### Bug Fixes

- Bad import ([a1875be](https://github.com/undistraction/warp-grid/commit/a1875be86fba676da1b0eab6cd3c5e38f3e71cbc))

## [2.1.0](https://github.com/undistraction/warp-grid/compare/v2.0.2...v2.1.0) (2024-09-22)

### Features

- Force new package version ([fe6b539](https://github.com/undistraction/warp-grid/commit/fe6b539b9ead2f58a591dc7ec49590b46dd57d1b))

## [2.0.2](https://github.com/undistraction/warp-grid/compare/v2.0.1...v2.0.2) (2024-09-19)

### Bug Fixes

- Export additional typings used in docs ([cfedabe](https://github.com/undistraction/warp-grid/commit/cfedabefe87d5471d5fe8c98a1baa991ead3d066))

## [2.0.1](https://github.com/undistraction/warp-grid/compare/v2.0.0...v2.0.1) (2024-09-18)

### Bug Fixes

- Only export public types ([21ec420](https://github.com/undistraction/warp-grid/commit/21ec420393ad546021253e313e12cf6e69a16020))
- Re-export types from coons-patch ([12f0934](https://github.com/undistraction/warp-grid/commit/12f09345270208902c7373633b382d8b69571771))

## [2.0.0](https://github.com/undistraction/warp-grid/compare/v1.6.0...v2.0.0) (2024-09-18)

### ⚠ BREAKING CHANGES

- Major changes to the API
- CHANGE

### Features

- Implement support for easing ([7da6f8d](https://github.com/undistraction/warp-grid/commit/7da6f8dd6a378612d3dee47b4c7bcca6c4094e39))
- Transfer API from coons-patch ([d108c3f](https://github.com/undistraction/warp-grid/commit/d108c3f49e141622d390403dfcafe745675839a9))

### Miscellaneous Chores

- Trigger major release ([adfb205](https://github.com/undistraction/warp-grid/commit/adfb205b96b8a8a586089bd5c2861cf40697e8be))

## [1.6.0](https://github.com/undistraction/warp-grid/compare/v1.5.1...v1.6.0) (2024-08-20)

### Features

- Add support for separate u and v gutters ([fb48f7b](https://github.com/undistraction/warp-grid/commit/fb48f7b614fb66c352f5e7abc23ba1aa7c7aa5a5))

## [1.5.1](https://github.com/undistraction/warp-grid/compare/v1.5.0...v1.5.1) (2024-08-05)

### ⚠ BREAKING CHANGES

- CHANGE

### Bug Fixes

- Switch ts module type for single-file type export ([e314ed9](https://github.com/undistraction/warp-grid/commit/e314ed96d9f771c06cf1abe955c2112f8e9954b2))

## [1.5.0](https://github.com/undistraction/warp-grid/compare/v1.4.0...v1.5.0) (2024-08-05)

### Features

- Switch type of columns and rows in Grid def ([0830dc3](https://github.com/undistraction/warp-grid/commit/0830dc30c0bc76c90f8dbd57204956aa9c9a5e20))

## [1.4.0](https://github.com/undistraction/warp-grid/compare/v1.3.0...v1.4.0) (2024-08-05)

### ⚠ BREAKING CHANGES

- CHANGE

### Features

- Force publish ([27b458b](https://github.com/undistraction/warp-grid/commit/27b458bdd59c4307ec4575b4573ce100c72db246))

### Bug Fixes

- Typo in variable name ([1162f2d](https://github.com/undistraction/warp-grid/commit/1162f2da33b2203f7473108e6ef081fdde656d61))

## [1.3.0](https://github.com/undistraction/warp-grid/compare/v1.2.1...v1.3.0) (2024-08-02)

### Features

- Move memoization to internal functions ([348ed42](https://github.com/undistraction/warp-grid/commit/348ed4258697bbab7379f7d604a16bd8c6c7dbf6))

## [1.2.1](https://github.com/undistraction/warp-grid/compare/v1.2.0...v1.2.1) (2024-08-01)

### Bug Fixes

- Types not being correctly built ([edaebc3](https://github.com/undistraction/warp-grid/commit/edaebc30a749b8bb5fdd5f0c1ae7731f33231409))

## [1.2.0](https://github.com/undistraction/warp-grid/compare/v1.1.0...v1.2.0) (2024-08-01)

### ⚠ BREAKING CHANGES

- CHANGE
- CHANGE

### Features

- Force release ([2c86a98](https://github.com/undistraction/warp-grid/commit/2c86a98d448927abe222cb4cc978cf6c257998ad))

### Code Refactoring

- Better naming ([a87589a](https://github.com/undistraction/warp-grid/commit/a87589a6bc2d009b8202609d622a56ac78948961))

## [1.1.0](https://github.com/undistraction/warp-grid/compare/v1.0.0...v1.1.0) (2024-08-01)

### ⚠ BREAKING CHANGES

- CHANGE

### Features

- Integrate API changes ([559322b](https://github.com/undistraction/warp-grid/commit/559322bd69d3e8a17cb8a44e1d337ab50f40c8c3))
- Integrate with coons-patch changes ([cf18b4e](https://github.com/undistraction/warp-grid/commit/cf18b4e900260ef576ce17722c35b09e0cc56f00))
- Switch to typescript ([baad233](https://github.com/undistraction/warp-grid/commit/baad2333a28ea02a9c09c0ecc7d7721090e98190))

## 1.0.0 (2024-07-30)

### Features

- Accept gutters ([c3bfb45](https://github.com/undistraction/warp-grid/commit/c3bfb45e5655d81d56c32b68c5ca2e278b21e7ef))
- Add advanced grid editing mode for arbitrary row and col values ([9efb387](https://github.com/undistraction/warp-grid/commit/9efb387b1f25e4c1ae3dd7201628b042553dc551))
- Add api to return bounds of any grid-square ([a3f8015](https://github.com/undistraction/warp-grid/commit/a3f8015f7a2cb34ef2093ac959c6fc395b85cb17))
- Add back support for arbitrary grid column and row widths ([e797dbb](https://github.com/undistraction/warp-grid/commit/e797dbb50e7fcb7167da11213979ba8df10a693a))
- Add control point mirroring and linking ([1f35f0f](https://github.com/undistraction/warp-grid/commit/1f35f0fc0ef55e7c33f3c34d05ac8a6445acf242))
- Add easing support ([e81d910](https://github.com/undistraction/warp-grid/commit/e81d910cfa2486e462642e4b745cae24c2af86e0))
- Add getAllCellBounds to api ([048f8ce](https://github.com/undistraction/warp-grid/commit/048f8cef2a8e03f6068c25217a3c1992ee13c5d7))
- Add hide/show bounds and corner points ([f59076a](https://github.com/undistraction/warp-grid/commit/f59076a0c915dfd4d7af7c070d8682b59f351d65))
- Add support for straight-line strategy ([00de81f](https://github.com/undistraction/warp-grid/commit/00de81f0edc183c51840bc57934f259e00e4dbdf))
- Add support or arbitrary column widths ([997e8b8](https://github.com/undistraction/warp-grid/commit/997e8b8bf48e78a3a38d7dc3e518caca0ee7982a))
- Add surface abstraction with point interpolation ([da12d44](https://github.com/undistraction/warp-grid/commit/da12d44e96252bad0174063f9c0467f104ba7d05))
- Add switch for rendering intersections ([8257a97](https://github.com/undistraction/warp-grid/commit/8257a9758efae0dd7e0f1caa5fc1a691eb94b13a))
- Allow control point values to be zeroed and linked ([98af06c](https://github.com/undistraction/warp-grid/commit/98af06ccf0925bb4d2806719e2ff08d4c2b652ed))
- Allow grid to be manipulated with controls ([209b98e](https://github.com/undistraction/warp-grid/commit/209b98e7c6e409f1f3c63872a46c93f3e4b721af))
- Begin implementing node editing ([09c44c9](https://github.com/undistraction/warp-grid/commit/09c44c956a94a6ab1f164f97e04eb1abe6607ae6))
- Draw shape with svg and enable drag ([0d57c30](https://github.com/undistraction/warp-grid/commit/0d57c30f68a155d52cd261ef3723430ff9319eee))
- Expand UI for grid ([7bea910](https://github.com/undistraction/warp-grid/commit/7bea910ff40c85f3f6022390e310e71f7cc2d102))
- Expose precsion as config ([d19291d](https://github.com/undistraction/warp-grid/commit/d19291d5cc2f1455cb7f5c5a0af1d6d734f38934))
- Extract to separate repo ([9ea8a07](https://github.com/undistraction/warp-grid/commit/9ea8a077aacb5f9af4f8cdf4b3120d4c247a5380))
- First pass using bilinear interpolation ([cab0842](https://github.com/undistraction/warp-grid/commit/cab084257c3ecbad41a30d0b33a0b827d5d74108))
- Global control point editing ([126e0be](https://github.com/undistraction/warp-grid/commit/126e0be3824b3d20e06f69cc1bccc359886fd7ef))
- Improve perf with useLayoutEffect and debounce ([f059bd3](https://github.com/undistraction/warp-grid/commit/f059bd34c812c41223c649037a4973d6f72d63d3))
- Improve performance of even interpolation strategy ([e25958e](https://github.com/undistraction/warp-grid/commit/e25958e89288bd8079a4dbb9cfe2f987a22a8c5c))
- Improve sidebar ([e31036e](https://github.com/undistraction/warp-grid/commit/e31036efbc1621b7766e665a302b6f393d95f551))
- Make svg shape bounds dynamic ([4fc9b50](https://github.com/undistraction/warp-grid/commit/4fc9b5082b66dc348312f7b3d2400e3438b3020f))
- Minor layout and hover improvements ([3344ff2](https://github.com/undistraction/warp-grid/commit/3344ff216b0219d24fc0b1f06f8209b4c11525db))
- Minor layout tweaks ([82bc393](https://github.com/undistraction/warp-grid/commit/82bc3938c9401d1584c970204a9590c22ee76181))
- Minor UI tweaks ([32a2e57](https://github.com/undistraction/warp-grid/commit/32a2e57aa31f732de209e7c142635564ca2896d0))
- Move control points with owning corner point ([62fb42e](https://github.com/undistraction/warp-grid/commit/62fb42eafd8ea73f4be08e947eee34bb48965cc3))
- Render control stems with svg ([b0a8a29](https://github.com/undistraction/warp-grid/commit/b0a8a293e158297a793d10f789ce9e8bb3a02ddb))
- Switch to more accurate algo for determining curves ([0a87cdd](https://github.com/undistraction/warp-grid/commit/0a87cdd0df7723c114dc50a90c29e8ee802579f8))
- Switch to top-left origin for coons patch calculations ([ddb3124](https://github.com/undistraction/warp-grid/commit/ddb31245f0184555516f877e3c359cb03abe3b72))
- Use new algo to collect intersections ([05b1b11](https://github.com/undistraction/warp-grid/commit/05b1b112a1caf9a5732c8a47a0b5611046916b59))
- Use objects as grid values ([8405183](https://github.com/undistraction/warp-grid/commit/8405183ab8b0c4cd0751dddfbc0748ec27c5e459))
- Use React and Tailwind ([0d0e194](https://github.com/undistraction/warp-grid/commit/0d0e194e80e8fc676a8c579b499e2232b4a15b80))

### Bug Fixes

- Clamp t-value for fractional rounding edgecase ([8208dc5](https://github.com/undistraction/warp-grid/commit/8208dc5fda4d49f64a07a72154ef09e7b8db9c07))
- Control point editing ([8f550a2](https://github.com/undistraction/warp-grid/commit/8f550a28fd4e5181568c0b724d9664132d04bdfd))
- Control point linking ([7d2b94b](https://github.com/undistraction/warp-grid/commit/7d2b94b8b5e1333d25d120526baf469577cf3404))
- Ensure package version is bumped ([40a8ecd](https://github.com/undistraction/warp-grid/commit/40a8ecdac3e435600a20b13d77ba28f77edf9d16))
- Favicon config ([cec58c6](https://github.com/undistraction/warp-grid/commit/cec58c642d6c78c7aad67776c4cda71759ad3279))
- NumericInput value typing ([e3924ae](https://github.com/undistraction/warp-grid/commit/e3924aed05b5e7ad0255e800b60aa37e340648b7))
- Round point coordinates before validating proximity ([9412509](https://github.com/undistraction/warp-grid/commit/9412509c42e1059255f261a27bfa64b7d228ae96))
- Semantic-release file extension ([d98caad](https://github.com/undistraction/warp-grid/commit/d98caadd4567a43c8e5205067fe434eccdf58e0f))
- Shape bounds not taking control points into account ([901a5ec](https://github.com/undistraction/warp-grid/commit/901a5ec4c7a2712ec66c32e510999614ab89448c))
- Wrong build dir name ([08d83a4](https://github.com/undistraction/warp-grid/commit/08d83a49dcd3aed7c59f4f009fdba3a4323fa463))

### Performance Improvements

- Add memoization to api ([ce31489](https://github.com/undistraction/warp-grid/commit/ce314899a45193d0792ec2d54c2b8b73dcd4f29d))
- Fix unecessary lut generation with memoization ([b39110b](https://github.com/undistraction/warp-grid/commit/b39110be3c5896d211208324fa48697b92e3410a))
