<!-- header goes here -->
## [5.1.10](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.9..v5.1.10) - 2027-01-01

### 🐛 Bug Fixes

- *(ci)* Retry the inspection of new remote tags by [Kristof Mattei](https://github.com/kristof-mattei) in [#2871](https://github.com/kristof-mattei/docker-dns-rs/pull/2871) ([`712f4d3`](https://github.com/kristof-mattei/docker-dns-rs/commit/712f4d3e46698527fcced092501af640b82979a1))
- *(deps)* Update rust crate libc to v0.2.192 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2831](https://github.com/kristof-mattei/docker-dns-rs/pull/2831) ([`58765b8`](https://github.com/kristof-mattei/docker-dns-rs/commit/58765b8b0fc53da72a2e937acea8e069f7b37e6b))
- *(deps)* Update rust crate tokio to v1.55.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2855](https://github.com/kristof-mattei/docker-dns-rs/pull/2855) ([`128d6c2`](https://github.com/kristof-mattei/docker-dns-rs/commit/128d6c253dd97679593493ce320e0eeb82351e20))
- *(deps)* Update rust crate async-trait to v0.1.96 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2872](https://github.com/kristof-mattei/docker-dns-rs/pull/2872) ([`6f0eed5`](https://github.com/kristof-mattei/docker-dns-rs/commit/6f0eed5ba1ce833b09bbe4d283b5eed39c5dc350))

### 🚜 Refactor

- *(ci)* Replace the manual retry loops with `retry` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2871](https://github.com/kristof-mattei/docker-dns-rs/pull/2871) ([`a6bf9db`](https://github.com/kristof-mattei/docker-dns-rs/commit/a6bf9db9b647f33fcac344d8e2b3302dc91ac8ad))
- Format the intercept answers with `DebugList::entry_with` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2859](https://github.com/kristof-mattei/docker-dns-rs/pull/2859) ([`f38349f`](https://github.com/kristof-mattei/docker-dns-rs/commit/f38349f34378ec3cfcc9493dd8aab8f9423b4c07))
- Replace the Windows `receive` function with a `#[cfg]` branch in `select!` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2866](https://github.com/kristof-mattei/docker-dns-rs/pull/2866) ([`1c92436`](https://github.com/kristof-mattei/docker-dns-rs/commit/1c9243608b14e5cddfc6e248f8b7bb1c0e9ef9b0))

### ⚙️ Miscellaneous Tasks

- Let Renovate update the rustfmt nightly by [Kristof Mattei](https://github.com/kristof-mattei) in [#2822](https://github.com/kristof-mattei/docker-dns-rs/pull/2822) ([`e9ec860`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9ec860c9b94accafd7f38da33dc0eda74d5eaf0))
- Document the `matchStrings` constraint on `TOOLCHAIN` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2823](https://github.com/kristof-mattei/docker-dns-rs/pull/2823) ([`48a6a65`](https://github.com/kristof-mattei/docker-dns-rs/commit/48a6a655a936173069595cde54723c3d2538cbbf))
- Check the dependency licenses with `cargo-deny` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2824](https://github.com/kristof-mattei/docker-dns-rs/pull/2824) ([`c64e821`](https://github.com/kristof-mattei/docker-dns-rs/commit/c64e821ebfb2c4df617a67070bb6ac6ba0425179))
- Remove the `cargo-deny` license check by [Kristof Mattei](https://github.com/kristof-mattei) in [#2826](https://github.com/kristof-mattei/docker-dns-rs/pull/2826) ([`1d1c4b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/1d1c4b74756612ed2ec4499837839cecc86d9306))
- Set `trim-paths` for release builds by [Kristof Mattei](https://github.com/kristof-mattei) in [#2861](https://github.com/kristof-mattei/docker-dns-rs/pull/2861) ([`54c623d`](https://github.com/kristof-mattei/docker-dns-rs/commit/54c623d0c67d2e84c419c8bf35ca89985b93e640))
- Format double quotes in toml by [Kristof Mattei](https://github.com/kristof-mattei) in [#2863](https://github.com/kristof-mattei/docker-dns-rs/pull/2863) ([`d018104`](https://github.com/kristof-mattei/docker-dns-rs/commit/d018104f2a48fd18cfcb218d1a3d6a2aba7f395c))
- Move `trim-paths` to `.cargo/config.toml` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2864](https://github.com/kristof-mattei/docker-dns-rs/pull/2864) ([`1a5c28d`](https://github.com/kristof-mattei/docker-dns-rs/commit/1a5c28d01b7fec2ab12ba3b8a9ceb85e53be3a9a))
- Format double quotes in toml by [Kristof Mattei](https://github.com/kristof-mattei) in [#2864](https://github.com/kristof-mattei/docker-dns-rs/pull/2864) ([`355af0f`](https://github.com/kristof-mattei/docker-dns-rs/commit/355af0f7e095a8c668d1038f5174fa0a2228896f))
## [5.1.9](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.8..v5.1.9) - 2026-12-16

### 🐛 Bug Fixes

- *(deps)* Update rust crate tokio to v1.54.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2794](https://github.com/kristof-mattei/docker-dns-rs/pull/2794) ([`7ff9714`](https://github.com/kristof-mattei/docker-dns-rs/commit/7ff9714011ec4d67bfe79e94c12bf8a4da625a78))
- *(deps)* Update rust crate itertools to v0.16.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2798](https://github.com/kristof-mattei/docker-dns-rs/pull/2798) ([`c9dde9e`](https://github.com/kristof-mattei/docker-dns-rs/commit/c9dde9e3aa98500f78f9f7771924c55b85896c12))
- *(deps)* Update tokio-tracing monorepo by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2800](https://github.com/kristof-mattei/docker-dns-rs/pull/2800) ([`34cfb6c`](https://github.com/kristof-mattei/docker-dns-rs/commit/34cfb6c8ec215c5f63d0a1b70c355ccd222e7324))
- Await holding invalid tracing types by [Kristof Mattei](https://github.com/kristof-mattei) in [#2805](https://github.com/kristof-mattei/docker-dns-rs/pull/2805) ([`9117bbc`](https://github.com/kristof-mattei/docker-dns-rs/commit/9117bbc5dd38f6a5fedb71d8cef033dd3aad7cc3))

### 🚜 Refactor

- Replace `itertools` with `either` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2803](https://github.com/kristof-mattei/docker-dns-rs/pull/2803) ([`b32e293`](https://github.com/kristof-mattei/docker-dns-rs/commit/b32e293dcce3fae71ebf7dc1f67ac1b086867979))

### ⚙️ Miscellaneous Tasks

- Replace "hold" with "contain" in the workflow comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#2807](https://github.com/kristof-mattei/docker-dns-rs/pull/2807) ([`d255ec6`](https://github.com/kristof-mattei/docker-dns-rs/commit/d255ec67af6e62c325332945f8bf755da4f6a469))
## [5.1.8](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.7..v5.1.8) - 2026-12-10

### 🐛 Bug Fixes

- *(deps)* Replace `mimalloc` with `mimalloc3` for mimalloc v3.7.2 by [Kristof Mattei](https://github.com/kristof-mattei) in [#2783](https://github.com/kristof-mattei/docker-dns-rs/pull/2783) ([`5d30aa7`](https://github.com/kristof-mattei/docker-dns-rs/commit/5d30aa7fd402d0a444607aec3e1ce92bd0910494))

### ⚙️ Miscellaneous Tasks

- *(release)* Link the PR of each changelog and ballot entry by [Kristof Mattei](https://github.com/kristof-mattei) in [#2788](https://github.com/kristof-mattei/docker-dns-rs/pull/2788) ([`b78e86e`](https://github.com/kristof-mattei/docker-dns-rs/commit/b78e86ebb16c5a85983e409c85feea6013321731))
- *(release)* Request only the PR number of each commit by [Kristof Mattei](https://github.com/kristof-mattei) in [#2789](https://github.com/kristof-mattei/docker-dns-rs/pull/2789) ([`45ea4f0`](https://github.com/kristof-mattei/docker-dns-rs/commit/45ea4f095cdb715e6eca49f173054c6b7e15073c))
- *(release)* Batch the PR number lookups with `xargs` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2790](https://github.com/kristof-mattei/docker-dns-rs/pull/2790) ([`babe4b5`](https://github.com/kristof-mattei/docker-dns-rs/commit/babe4b544bd67bda439d527d1bcf5fa1708e877f))
- Newline by [Kristof Mattei](https://github.com/kristof-mattei) in [#2788](https://github.com/kristof-mattei/docker-dns-rs/pull/2788) ([`0e7aa25`](https://github.com/kristof-mattei/docker-dns-rs/commit/0e7aa257aeeb56d3ca4701c243b7f42ae7110444))
- Use the `tar` v8 option name `onEntry` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2789](https://github.com/kristof-mattei/docker-dns-rs/pull/2789) ([`40cfd7c`](https://github.com/kristof-mattei/docker-dns-rs/commit/40cfd7c2c783c122271107bc5f8980681a2b1b47))
## [5.1.7](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.6..v5.1.7) - 2026-12-02

### 🐛 Bug Fixes

- *(deps)* Update rust crate regex to v1.13.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2718](https://github.com/kristof-mattei/docker-dns-rs/pull/2718) ([`bd9b978`](https://github.com/kristof-mattei/docker-dns-rs/commit/bd9b978c71a3e3b1cb0cbcbe6301e96ad98a2942))
- *(deps)* Update hickory-dns monorepo to v0.26.4 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2732](https://github.com/kristof-mattei/docker-dns-rs/pull/2732) ([`6181160`](https://github.com/kristof-mattei/docker-dns-rs/commit/618116086ff3faa4b5f887eec46f11be87516a4b))
- *(deps)* Update rust crate clap to v4.6.10 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2733](https://github.com/kristof-mattei/docker-dns-rs/pull/2733) ([`e7b3c2e`](https://github.com/kristof-mattei/docker-dns-rs/commit/e7b3c2e8d4a8897922d5a5ee016ada98b4a885ca))
- *(deps)* Update rust crate hashbrown to v0.17.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2735](https://github.com/kristof-mattei/docker-dns-rs/pull/2735) ([`880879d`](https://github.com/kristof-mattei/docker-dns-rs/commit/880879d45f43a30bbc55a227408abb6f9f752996))
- *(deps)* Update rust crate ipnet to v2.12.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2747](https://github.com/kristof-mattei/docker-dns-rs/pull/2747) ([`f21c8b0`](https://github.com/kristof-mattei/docker-dns-rs/commit/f21c8b048dee040e66117690fc0b1ee1795ea100))
- Use never type by [Kristof Mattei](https://github.com/kristof-mattei) in [#2728](https://github.com/kristof-mattei/docker-dns-rs/pull/2728) ([`6a45da2`](https://github.com/kristof-mattei/docker-dns-rs/commit/6a45da29d5c378e1fd90f5fd2e378bba6e431de3))

### ⚙️ Miscellaneous Tasks

- Lock actions by [Kristof Mattei](https://github.com/kristof-mattei) in [#2745](https://github.com/kristof-mattei/docker-dns-rs/pull/2745) ([`c1b5320`](https://github.com/kristof-mattei/docker-dns-rs/commit/c1b53203d6d5f90e004b49b5172f674409d0b7f0))
- Reword the `artipacked` ignore and zizmor token comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#2745](https://github.com/kristof-mattei/docker-dns-rs/pull/2745) ([`23ec59d`](https://github.com/kristof-mattei/docker-dns-rs/commit/23ec59d54df5c7b9ff49dd4f4233803427b94d71))
- Run Windows steps sequentially by [Kristof Mattei](https://github.com/kristof-mattei) in [#2754](https://github.com/kristof-mattei/docker-dns-rs/pull/2754) ([`b36d8e7`](https://github.com/kristof-mattei/docker-dns-rs/commit/b36d8e77edb38955d9013de46a8b8c898866fc61))
## [5.1.6](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.5..v5.1.6) - 2026-11-17

### 🐛 Bug Fixes

- *(deps)* Update rust crate clap to v4.6.8 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2712](https://github.com/kristof-mattei/docker-dns-rs/pull/2712) ([`47df0cb`](https://github.com/kristof-mattei/docker-dns-rs/commit/47df0cb47703c88b2936a88ba215c5421f8d875d))

### ⚙️ Miscellaneous Tasks

- Drop unused `time` feature of `tracing-subscriber` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2713](https://github.com/kristof-mattei/docker-dns-rs/pull/2713) ([`1aedc77`](https://github.com/kristof-mattei/docker-dns-rs/commit/1aedc77e901fe0479d150878bdb39309016f8892))
## [5.1.5](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.4..v5.1.5) - 2026-11-11

### 🚜 Refactor

- Move `TaskResult` to the top of `main.rs` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2688](https://github.com/kristof-mattei/docker-dns-rs/pull/2688) ([`7ad9035`](https://github.com/kristof-mattei/docker-dns-rs/commit/7ad9035c1d49bb47bd4a7c24cd237c43fef38dd2))

### ⚙️ Miscellaneous Tasks

- Newline by [Kristof Mattei](https://github.com/kristof-mattei) in [#2687](https://github.com/kristof-mattei/docker-dns-rs/pull/2687) ([`dc11d1b`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc11d1bab9e2c65442c33fcc924e8e2f3ad11729))
## [5.1.4](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.3..v5.1.4) - 2026-11-08

### 🐛 Bug Fixes

- Use a comma instead of a dash in the startup header by [Kristof Mattei](https://github.com/kristof-mattei) in [#2685](https://github.com/kristof-mattei/docker-dns-rs/pull/2685) ([`f762952`](https://github.com/kristof-mattei/docker-dns-rs/commit/f762952fdafa00f0a09d3e4f27b954da439436c0))
## [5.1.3](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.2..v5.1.3) - 2026-11-08

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.13.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2679](https://github.com/kristof-mattei/docker-dns-rs/pull/2679) ([`166b3b5`](https://github.com/kristof-mattei/docker-dns-rs/commit/166b3b50229250448b5ea28d981c19e8d9e2e712))
## [5.1.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.1..v5.1.2) - 2026-11-08

### ⚙️ Miscellaneous Tasks

- *(release)* Show the author's full name in changelog entries by [Kristof Mattei](https://github.com/kristof-mattei) in [#2677](https://github.com/kristof-mattei/docker-dns-rs/pull/2677) ([`b10d44c`](https://github.com/kristof-mattei/docker-dns-rs/commit/b10d44c0a2c2532cd14906055a86f446be0783b8))
- *(release)* Show the author's name on commits without a GitHub account by [Kristof Mattei](https://github.com/kristof-mattei) in [#2677](https://github.com/kristof-mattei/docker-dns-rs/pull/2677) ([`5f04f16`](https://github.com/kristof-mattei/docker-dns-rs/commit/5f04f16dc10a83945789cb1a54bb23bf6e5cd866))
- *(release)* Escape Markdown in changelog author names by [Kristof Mattei](https://github.com/kristof-mattei) in [#2677](https://github.com/kristof-mattei/docker-dns-rs/pull/2677) ([`f0a0080`](https://github.com/kristof-mattei/docker-dns-rs/commit/f0a00802c78ed7dd2cf95324e35790aae9f3f822))
## [5.1.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.1.0..v5.1.1) - 2026-11-07

### 🐛 Bug Fixes

- *(docker)* Restore `docker-clean` and clear the apt lists in build stages by [Kristof Mattei](https://github.com/kristof-mattei) in [#2670](https://github.com/kristof-mattei/docker-dns-rs/pull/2670) ([`ef0a0a4`](https://github.com/kristof-mattei/docker-dns-rs/commit/ef0a0a42bb7090fe532f65183fe115ee0ba00a1f))
- Add context to bind, Docker API, and DNS name errors by [Kristof Mattei](https://github.com/kristof-mattei) in [#2675](https://github.com/kristof-mattei/docker-dns-rs/pull/2675) ([`214f58a`](https://github.com/kristof-mattei/docker-dns-rs/commit/214f58ae00fecda04d259c45478cc85028768f33))

### 📚 Documentation

- Rewrite narrating and hard-wrapped comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#2665](https://github.com/kristof-mattei/docker-dns-rs/pull/2665) ([`4c4488c`](https://github.com/kristof-mattei/docker-dns-rs/commit/4c4488c9bd01ee491a771f582c493fcae855204b))

### 🎨 Styling

- *(docker)* Quote `${TARGET}` and `${APPLICATION_NAME}` in `RUN` instructions by [Kristof Mattei](https://github.com/kristof-mattei) in [#2670](https://github.com/kristof-mattei/docker-dns-rs/pull/2670) ([`11eab77`](https://github.com/kristof-mattei/docker-dns-rs/commit/11eab77be3ab09c087d326f937540367eb751748))

### ⚙️ Miscellaneous Tasks

- Use the shared Qlty source from `qlty-config` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2672](https://github.com/kristof-mattei/docker-dns-rs/pull/2672) ([`222c681`](https://github.com/kristof-mattei/docker-dns-rs/commit/222c68110b2e908f821d3b40b76b88c3d050e643))
- Record nightly-only `implicit_provenance_casts` lint by [Kristof Mattei](https://github.com/kristof-mattei) in [#2673](https://github.com/kristof-mattei/docker-dns-rs/pull/2673) ([`a051591`](https://github.com/kristof-mattei/docker-dns-rs/commit/a051591df2161a987760a081cbc77254f341ad2c))

### 💼 Other

- *(docker)* Declare `ARG TARGET` in `rust-cargo-build` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2672](https://github.com/kristof-mattei/docker-dns-rs/pull/2672) ([`39704b1`](https://github.com/kristof-mattei/docker-dns-rs/commit/39704b141237d7c46d5270cdf9c07594ed8b97e1))
## [5.1.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.0.3..v5.1.0) - 2026-11-05

### 🚀 Features

- Add `SECURITY.md` to explain our policy by [Kristof Mattei](https://github.com/kristof-mattei) in [#2656](https://github.com/kristof-mattei/docker-dns-rs/pull/2656) ([`4ba9eb3`](https://github.com/kristof-mattei/docker-dns-rs/commit/4ba9eb3250980e436ba5e23540489544f9dfdf02))

### 📚 Documentation

- Correct stale comments and remove narrating ones by [Kristof Mattei](https://github.com/kristof-mattei) in [#2658](https://github.com/kristof-mattei/docker-dns-rs/pull/2658) ([`30c1cde`](https://github.com/kristof-mattei/docker-dns-rs/commit/30c1cdedc17ca0866819b055d8ea17f9de3b4d73))
## [5.0.3](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.0.2..v5.0.3) - 2026-11-05

### 🐛 Bug Fixes

- *(ci)* Re-enable zizmore ref-pin, now that zizmor supports actions-lock by [Kristof Mattei](https://github.com/kristof-mattei) in [#2650](https://github.com/kristof-mattei/docker-dns-rs/pull/2650) ([`471d815`](https://github.com/kristof-mattei/docker-dns-rs/commit/471d815fe58c37310aabf030769ccbbb4a48d631))
## [5.0.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.0.1..v5.0.2) - 2026-11-03

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.12.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2643](https://github.com/kristof-mattei/docker-dns-rs/pull/2643) ([`f97bf01`](https://github.com/kristof-mattei/docker-dns-rs/commit/f97bf0151a18bfe4f1f42d53aae5ac340937d10c))

### ⚙️ Miscellaneous Tasks

- Report container layer sizes to Codecov bundle analysis by [Kristof Mattei](https://github.com/kristof-mattei) in [#2637](https://github.com/kristof-mattei/docker-dns-rs/pull/2637) ([`dd9a929`](https://github.com/kristof-mattei/docker-dns-rs/commit/dd9a929b110c40a34242f2e12b6c54ae49fd9782))
- Make `report-container-size.js` pass oxlint by [Kristof Mattei](https://github.com/kristof-mattei) in [#2638](https://github.com/kristof-mattei/docker-dns-rs/pull/2638) ([`f704727`](https://github.com/kristof-mattei/docker-dns-rs/commit/f704727f63c6ac16ed7cff7dfa8ba91af1440549))
- Drop duplicate fork checks from `docker-attest` and rewrite job condition comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#2638](https://github.com/kristof-mattei/docker-dns-rs/pull/2638) ([`8e57c97`](https://github.com/kristof-mattei/docker-dns-rs/commit/8e57c97652f7409476f84c885c6ab52b074d064e))
## [5.0.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v5.0.0..v5.0.1) - 2026-11-01

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.12.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2631](https://github.com/kristof-mattei/docker-dns-rs/pull/2631) ([`05adab0`](https://github.com/kristof-mattei/docker-dns-rs/commit/05adab0510eac065cb71aaeec4f74f2f29f4b735))
- *(deps)* Address `twistlock` v0.12.0 breaking changes by [Kristof Mattei](https://github.com/kristof-mattei) in [#2631](https://github.com/kristof-mattei/docker-dns-rs/pull/2631) ([`0b5e42f`](https://github.com/kristof-mattei/docker-dns-rs/commit/0b5e42fe09ffd47dcea71a0a3ba5265c68ea5088))

### 💼 Other

- Declare the `sync` feature of `tokio` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2632](https://github.com/kristof-mattei/docker-dns-rs/pull/2632) ([`b3264aa`](https://github.com/kristof-mattei/docker-dns-rs/commit/b3264aad15934b46f7192640b99b7563f76fe263))
## [5.0.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v4.0.0..v5.0.0) - 2026-10-30

### ⚠️ Breaking Changes

- Drop the `DOCKER_DNS_RS_` prefix from the environment variables by [Kristof Mattei](https://github.com/kristof-mattei) in [#2627](https://github.com/kristof-mattei/docker-dns-rs/pull/2627) ([`e9e615c`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9e615cdabb60f53058016c94c752e99625c59ce))
## [4.0.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v3.0.1..v4.0.0) - 2026-10-30

### ⚠️ Breaking Changes

- *(cli)* Rename `--dns-bind` to `--bind` and `DNS_BIND` to `BIND` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2622](https://github.com/kristof-mattei/docker-dns-rs/pull/2622) ([`54207c3`](https://github.com/kristof-mattei/docker-dns-rs/commit/54207c3efeb6fa6d21494ffc9d02c75e7e8436f5))
- Prefix the environment variables with `DOCKER_DNS_RS_` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2625](https://github.com/kristof-mattei/docker-dns-rs/pull/2625) ([`2c725b6`](https://github.com/kristof-mattei/docker-dns-rs/commit/2c725b6c8a4259d7b2df097821ff200b9ca702db))

### ⚡ Performance

- Remove the redundant workspace build from `Dockerfile` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2624](https://github.com/kristof-mattei/docker-dns-rs/pull/2624) ([`23c6dc3`](https://github.com/kristof-mattei/docker-dns-rs/commit/23c6dc32e5e06e82e0129b22eb99221233fd73cb))
## [3.0.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v3.0.0..v3.0.1) - 2026-10-29

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.11.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2620](https://github.com/kristof-mattei/docker-dns-rs/pull/2620) ([`bb6e0c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/bb6e0c09ac9dd28c9a4c173486012642aa7c20e0))
## [3.0.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v2.0.0..v3.0.0) - 2026-10-29

### ⚠️ Breaking Changes

- Parse durations with humantime by [Kristof Mattei](https://github.com/kristof-mattei) in [#2617](https://github.com/kristof-mattei/docker-dns-rs/pull/2617) ([`28da9ed`](https://github.com/kristof-mattei/docker-dns-rs/commit/28da9edf46254c0d2726ef54dc46926958cb87ed))

### 🐛 Bug Fixes

- Replace misspelled `rerun-if-changed-env` build script directives by [Kristof Mattei](https://github.com/kristof-mattei) in [#2618](https://github.com/kristof-mattei/docker-dns-rs/pull/2618) ([`e23e057`](https://github.com/kristof-mattei/docker-dns-rs/commit/e23e057297597154b6281adcc4e399ac428df530))

### 🚜 Refactor

- Return `Result<Infallible, Shutdown>` from `start_tasks` so startup failures propagate with `?` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2556](https://github.com/kristof-mattei/docker-dns-rs/pull/2556) ([`75531ce`](https://github.com/kristof-mattei/docker-dns-rs/commit/75531ce0a26305d8a08c6808c0492c84f0d70810))
## [2.0.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v1.0.1..v2.0.0) - 2026-10-29

### ⚠️ Breaking Changes

- *(cli)* Rename `--docker` to `--docker-host` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2615](https://github.com/kristof-mattei/docker-dns-rs/pull/2615) ([`54e6a9e`](https://github.com/kristof-mattei/docker-dns-rs/commit/54e6a9e92dcbd5b8caeae7da6f7515265276b14d))
- Update `twistlock` to 0.10.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#2613](https://github.com/kristof-mattei/docker-dns-rs/pull/2613) ([`60ee3e0`](https://github.com/kristof-mattei/docker-dns-rs/commit/60ee3e0c4ea9209e25ba7438e5d703247ed38021))

### 🐛 Bug Fixes

- *(deps)* Update rust crate tokio to v1.54.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2579](https://github.com/kristof-mattei/docker-dns-rs/pull/2579) ([`fd61f82`](https://github.com/kristof-mattei/docker-dns-rs/commit/fd61f822cf4fded810d6d3826f9f39082f019b81))

### ⚙️ Miscellaneous Tasks

- *(ci)* Github Actions lockfile by [Kristof Mattei](https://github.com/kristof-mattei) in [#2577](https://github.com/kristof-mattei/docker-dns-rs/pull/2577) ([`cbb2c25`](https://github.com/kristof-mattei/docker-dns-rs/commit/cbb2c25d049203198a0d136334cf72546363c1e6))
- *(ci)* Allow ref-pinned actions in `zizmor` since `actions.lock` pins them by [Kristof Mattei](https://github.com/kristof-mattei) in [#2577](https://github.com/kristof-mattei/docker-dns-rs/pull/2577) ([`7b78db9`](https://github.com/kristof-mattei/docker-dns-rs/commit/7b78db9c9c257e04524ad83949334b7bc1af6ecc))
- *(ci)* Github Actions lockfile by [Kristof Mattei](https://github.com/kristof-mattei) in [#2577](https://github.com/kristof-mattei/docker-dns-rs/pull/2577) ([`c473571`](https://github.com/kristof-mattei/docker-dns-rs/commit/c4735712eea99e1f6af8db5beb2d3bffeed434eb))
- *(lint)* Address new lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#2592](https://github.com/kristof-mattei/docker-dns-rs/pull/2592) ([`54636bd`](https://github.com/kristof-mattei/docker-dns-rs/commit/54636bdb54a23d7b4db746ca7b23cec8d66266e7))
- *(lint)* Address new lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`b941636`](https://github.com/kristof-mattei/docker-dns-rs/commit/b941636003f09cfc4a5fdfa300bd377ff1a6c9d0))
- *(release)* Render the breaking change description as a paragraph, not a list item by [Kristof Mattei](https://github.com/kristof-mattei) in [#2590](https://github.com/kristof-mattei/docker-dns-rs/pull/2590) ([`639bae2`](https://github.com/kristof-mattei/docker-dns-rs/commit/639bae2d5d5fbeec2a97b950b044af86bbbe8ff6))
- Deny allow-by-default `rustc` lints without a `clippy` equivalent by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`94b0f18`](https://github.com/kristof-mattei/docker-dns-rs/commit/94b0f1828518c3aa3d64b75dded6c80c0d505f2e))
- Track Clippy 1.97 and 1.99 restriction lints, deny `inline_modules` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`c06adf7`](https://github.com/kristof-mattei/docker-dns-rs/commit/c06adf7d6eb1c68e64c9de790e50c159c562e3f2))
- Move the next-version calculation into `calculate-next-version` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`2afb59c`](https://github.com/kristof-mattei/docker-dns-rs/commit/2afb59c01fdbb35748fdab8de0715c3e40b27001))
- Check the public API against the latest release with `cargo semver-checks` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`b72d110`](https://github.com/kristof-mattei/docker-dns-rs/commit/b72d1106cf6c65384f63a6277ffc2c2eecb63af3))
- Stop denying `unused_results`, too noisy by [Kristof Mattei](https://github.com/kristof-mattei) in [#2591](https://github.com/kristof-mattei/docker-dns-rs/pull/2591) ([`ea0ba8d`](https://github.com/kristof-mattei/docker-dns-rs/commit/ea0ba8d39e52203f388338255ebc1e2f52c582c6))
- Set up sccache before installing `cargo-edit` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2593](https://github.com/kristof-mattei/docker-dns-rs/pull/2593) ([`f6bdb23`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6bdb23a4d4a441d85d77c70e5450461fd129415))

### ◀️ Revert

- "chore: disable sccache for windows builds" by [Kristof Mattei](https://github.com/kristof-mattei) in [#2564](https://github.com/kristof-mattei/docker-dns-rs/pull/2564) ([`95ac39a`](https://github.com/kristof-mattei/docker-dns-rs/commit/95ac39a493102b7f86f5dbb92b24545229b8155d))
## [1.0.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v1.0.0..v1.0.1) - 2026-10-20

### ⚙️ Miscellaneous Tasks

- *(release)* List breaking changes in a section of their own by [Kristof Mattei](https://github.com/kristof-mattei) in [#2569](https://github.com/kristof-mattei/docker-dns-rs/pull/2569) ([`e2a4a21`](https://github.com/kristof-mattei/docker-dns-rs/commit/e2a4a2167f6921d49bc2b7d43b62b3c13a9d1e11))
- Shorten the retag run wait below the `ubuntu-slim` 15-minute job limit by [Kristof Mattei](https://github.com/kristof-mattei) in [#2569](https://github.com/kristof-mattei/docker-dns-rs/pull/2569) ([`e847e26`](https://github.com/kristof-mattei/docker-dns-rs/commit/e847e266d79c0a7e97558b09659652cc2a58aed9))
## [1.0.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.14.1..v1.0.0) - 2026-10-20

### ⚠️ Breaking Changes

- Graduate to v1.0.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#2567](https://github.com/kristof-mattei/docker-dns-rs/pull/2567) ([`739650e`](https://github.com/kristof-mattei/docker-dns-rs/commit/739650eedcf2c5732e66161108e31b0c5b51768f))
## [0.14.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.14.0..v0.14.1) - 2026-10-20

### 🐛 Bug Fixes

- *(deps)* Update rust crate tokio to v1.54.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2565](https://github.com/kristof-mattei/docker-dns-rs/pull/2565) ([`cb10f28`](https://github.com/kristof-mattei/docker-dns-rs/commit/cb10f2853cc82a4132e157f1e318801dce7e2408))

### ⚙️ Miscellaneous Tasks

- Update only schannel by [Kristof Mattei](https://github.com/kristof-mattei) in [#2561](https://github.com/kristof-mattei/docker-dns-rs/pull/2561) ([`23d73f9`](https://github.com/kristof-mattei/docker-dns-rs/commit/23d73f9fe0cbc5c6bb34cfe31f5b40148862d5a2))
- Update only find-msvc-tools by [Kristof Mattei](https://github.com/kristof-mattei) in [#2560](https://github.com/kristof-mattei/docker-dns-rs/pull/2560) ([`e771afa`](https://github.com/kristof-mattei/docker-dns-rs/commit/e771afa53912e6f33704528620da30f4ffc46c73))
- Disable sccache for windows builds by [Kristof Mattei](https://github.com/kristof-mattei) in [#2563](https://github.com/kristof-mattei/docker-dns-rs/pull/2563) ([`6647c67`](https://github.com/kristof-mattei/docker-dns-rs/commit/6647c678064b2a9dbcb7aa51dbabb075ce549d58))
## [0.14.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.11..v0.14.0) - 2026-10-17

### ⚠️ Breaking Changes

- Let clap handle `--help`, `--version` and usage errors by [Kristof Mattei](https://github.com/kristof-mattei) in [#2541](https://github.com/kristof-mattei/docker-dns-rs/pull/2541) ([`c2c1f4e`](https://github.com/kristof-mattei/docker-dns-rs/commit/c2c1f4e07ad7e6f0a57830da2a08ced63c65c86a))

  Usage errors exit with code 2 instead of 1

### 🚀 Features

- Log the error that ends the process through tracing by [Kristof Mattei](https://github.com/kristof-mattei) in [#2552](https://github.com/kristof-mattei/docker-dns-rs/pull/2552) ([`c50cf84`](https://github.com/kristof-mattei/docker-dns-rs/commit/c50cf840cf0d98e5e445a53d80d7d3a9c00f14cd))
- Log when the shutdown completes by [Kristof Mattei](https://github.com/kristof-mattei) in [#2554](https://github.com/kristof-mattei/docker-dns-rs/pull/2554) ([`b3f4e72`](https://github.com/kristof-mattei/docker-dns-rs/commit/b3f4e7230b939486241f56a3cd450543786d35f7))

### 🐛 Bug Fixes

- *(deps)* Update rust crate tokio to v1.53.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2530](https://github.com/kristof-mattei/docker-dns-rs/pull/2530) ([`da11457`](https://github.com/kristof-mattei/docker-dns-rs/commit/da11457379afb034072beb5fba0131322d8e863b))
- *(deps)* Update rust crate libc to v0.2.191 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2557](https://github.com/kristof-mattei/docker-dns-rs/pull/2557) ([`010dd05`](https://github.com/kristof-mattei/docker-dns-rs/commit/010dd05b1785e44016362d402f6ddeec76910fb8))
- Flush stdout before re-raising the signal by [Kristof Mattei](https://github.com/kristof-mattei) in [#2535](https://github.com/kristof-mattei/docker-dns-rs/pull/2535) ([`a119f4a`](https://github.com/kristof-mattei/docker-dns-rs/commit/a119f4a6d74121ebf32992fb239bf9d58ec161ca))
- Report an invalid `RUST_LOG` as an operational failure by [Kristof Mattei](https://github.com/kristof-mattei) in [#2537](https://github.com/kristof-mattei/docker-dns-rs/pull/2537) ([`b9c08a7`](https://github.com/kristof-mattei/docker-dns-rs/commit/b9c08a7d61f85de30c85e7f073f40ae6f1d8381d))
- Separate `error=true` from the `skip` list in the Dockerfile `check` directive by [Kristof Mattei](https://github.com/kristof-mattei) in [#2543](https://github.com/kristof-mattei/docker-dns-rs/pull/2543) ([`a2d3c17`](https://github.com/kristof-mattei/docker-dns-rs/commit/a2d3c17ccf0b8155d91fb1861f92a09056706246))
- Register signal listeners before startup by [Kristof Mattei](https://github.com/kristof-mattei) in [#2544](https://github.com/kristof-mattei/docker-dns-rs/pull/2544) ([`e558e3d`](https://github.com/kristof-mattei/docker-dns-rs/commit/e558e3dd76fc0b5a16a674278c17a18189494bfb))
- Log the full error chain in `wrap_and_report!` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2552](https://github.com/kristof-mattei/docker-dns-rs/pull/2552) ([`d09eadb`](https://github.com/kristof-mattei/docker-dns-rs/commit/d09eadb40d64fcc84badbe10c111757fb286e442))
- Report the `Shutdown::from` caller as the error's location by [Kristof Mattei](https://github.com/kristof-mattei) in [#2552](https://github.com/kristof-mattei/docker-dns-rs/pull/2552) ([`c8b2f96`](https://github.com/kristof-mattei/docker-dns-rs/commit/c8b2f96133d707a507f49bad430f171c77e099e0))

### 🚜 Refactor

- Remove the unused `Display` impl for `Shutdown` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2534](https://github.com/kristof-mattei/docker-dns-rs/pull/2534) ([`5ea0fbf`](https://github.com/kristof-mattei/docker-dns-rs/commit/5ea0fbfeccccdad92e6e5a1867c83d0e0d0ee309))
- Return `Shutdown` from `main` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2536](https://github.com/kristof-mattei/docker-dns-rs/pull/2536) ([`5bd7771`](https://github.com/kristof-mattei/docker-dns-rs/commit/5bd77715da5299865857cead3fbda82022b022c1))
- Split `Cli` out of `config.rs` and rename `AppConfig` to `Config` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2540](https://github.com/kristof-mattei/docker-dns-rs/pull/2540) ([`93e9de5`](https://github.com/kristof-mattei/docker-dns-rs/commit/93e9de5ca3b720bff75d7b2eac9f3328a2c94452))
- Pass `Config` to `start_tasks` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2542](https://github.com/kristof-mattei/docker-dns-rs/pull/2542) ([`5eefa9f`](https://github.com/kristof-mattei/docker-dns-rs/commit/5eefa9f5fb6b37560e8cd7035174f0ce4775731c))
- Rename `RawRecord` to `StaticRecord` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2553](https://github.com/kristof-mattei/docker-dns-rs/pull/2553) ([`6fd8470`](https://github.com/kristof-mattei/docker-dns-rs/commit/6fd8470868c131a6168e8c5918fc251cb30a7013))
- Import `wrap_and_report!` only outside Miri by [Kristof Mattei](https://github.com/kristof-mattei) in [#2554](https://github.com/kristof-mattei/docker-dns-rs/pull/2554) ([`19683ec`](https://github.com/kristof-mattei/docker-dns-rs/commit/19683ec04c723b98b1f33ac1d5554f9f86d5f12e))
- Return the `match` from `build_filter` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2554](https://github.com/kristof-mattei/docker-dns-rs/pull/2554) ([`f4085a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/f4085a5e75353c55cfa01574bc2c889635a6b294))

### 🧪 Testing

- Skip the signal tests under Miri by [Kristof Mattei](https://github.com/kristof-mattei) in [#2554](https://github.com/kristof-mattei/docker-dns-rs/pull/2554) ([`4023e53`](https://github.com/kristof-mattei/docker-dns-rs/commit/4023e53bfe4bcb224da713c7dc94514add3b225e))
- Rename the raised-signal test and drop the crate name from its child marker by [Kristof Mattei](https://github.com/kristof-mattei) in [#2554](https://github.com/kristof-mattei/docker-dns-rs/pull/2554) ([`c6801e3`](https://github.com/kristof-mattei/docker-dns-rs/commit/c6801e368790ff6b9320dc49a8010d633d61eee3))

### ⚙️ Miscellaneous Tasks

- *(release)* Check new ballot entries by default by [Kristof Mattei](https://github.com/kristof-mattei) in [#2543](https://github.com/kristof-mattei/docker-dns-rs/pull/2543) ([`5289fde`](https://github.com/kristof-mattei/docker-dns-rs/commit/5289fde59cfc0439d843f2c8f37df2f7e91fac56))
- *(release)* Verify the release commit against the rendered ballot by [Kristof Mattei](https://github.com/kristof-mattei) in [#2555](https://github.com/kristof-mattei/docker-dns-rs/pull/2555) ([`4de328a`](https://github.com/kristof-mattei/docker-dns-rs/commit/4de328a3550b5e4972c766d8c36296d4ca8ce8be))
- *(release)* Exclude superseded dependency bumps through `.cliffignore` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2555](https://github.com/kristof-mattei/docker-dns-rs/pull/2555) ([`029c3c1`](https://github.com/kristof-mattei/docker-dns-rs/commit/029c3c143158eef954188717243b1a6abc37839e))
- Preload the `docker/scout-action` binary with a token by [Kristof Mattei](https://github.com/kristof-mattei) in [#2551](https://github.com/kristof-mattei/docker-dns-rs/pull/2551) ([`590641a`](https://github.com/kristof-mattei/docker-dns-rs/commit/590641abb20536d4b3d3d522513dbc806d6ba24e))
## [0.13.11](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.10..v0.13.11) - 2026-10-10

### 🐛 Bug Fixes

- *(deps)* Update rust crate tokio-util to v0.7.20 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2519](https://github.com/kristof-mattei/docker-dns-rs/pull/2519) ([`78dea06`](https://github.com/kristof-mattei/docker-dns-rs/commit/78dea061c8d75d7751d4878558288b2c10d14f66))

### ⚙️ Miscellaneous Tasks

- Remove the merge-SHA `TODO` that the retag base check covers by [Kristof Mattei](https://github.com/kristof-mattei) in [#2521](https://github.com/kristof-mattei/docker-dns-rs/pull/2521) ([`cfebda2`](https://github.com/kristof-mattei/docker-dns-rs/commit/cfebda2941093385c351175c27760fff87bc5681))
## [0.13.10](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.9..v0.13.10) - 2026-10-08

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.8.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2514](https://github.com/kristof-mattei/docker-dns-rs/pull/2514) ([`29c171b`](https://github.com/kristof-mattei/docker-dns-rs/commit/29c171b230493439f45915beda6e201119d144e2))
- Exit with the failing task's error instead of a canned message by [Kristof Mattei](https://github.com/kristof-mattei) in [#2512](https://github.com/kristof-mattei/docker-dns-rs/pull/2512) ([`02fb771`](https://github.com/kristof-mattei/docker-dns-rs/commit/02fb771bfb10bbb2f766ccab9712fb5f10248adb))
## [0.13.9](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.8..v0.13.9) - 2026-10-07

### 🚜 Refactor

- Replace `Shutdown::Signal(u8)` with a two-variant `Signal` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2510](https://github.com/kristof-mattei/docker-dns-rs/pull/2510) ([`e9600df`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9600df8e9bf323ff1aa41a52a33e84fc4d617c6))
## [0.13.8](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.7..v0.13.8) - 2026-10-07

### ⚙️ Miscellaneous Tasks

- Remove CodeQL by [Kristof Mattei](https://github.com/kristof-mattei) in [#2508](https://github.com/kristof-mattei/docker-dns-rs/pull/2508) ([`e065d20`](https://github.com/kristof-mattei/docker-dns-rs/commit/e065d201dcd7901fa879e98f95795dd22adaec55))

### 💼 Other

- Inline `build-scripts` into the `Dockerfile` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2508](https://github.com/kristof-mattei/docker-dns-rs/pull/2508) ([`9fcfac0`](https://github.com/kristof-mattei/docker-dns-rs/commit/9fcfac00d115a651c6de13c257c33ab217aef0e0))
## [0.13.7](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.6..v0.13.7) - 2026-10-07

### 🐛 Bug Fixes

- Exit with 128+n as PID 1 instead of warning about a failed re-raise by [Kristof Mattei](https://github.com/kristof-mattei) in [#2503](https://github.com/kristof-mattei/docker-dns-rs/pull/2503) ([`1cf0060`](https://github.com/kristof-mattei/docker-dns-rs/commit/1cf0060db9fd5cc8bbb5a9e84adf3346089819e9))
## [0.13.6](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.5..v0.13.6) - 2026-10-07

### 🐛 Bug Fixes

- *(deps)* Update rust crate libc to v0.2.190 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2484](https://github.com/kristof-mattei/docker-dns-rs/pull/2484) ([`c19f169`](https://github.com/kristof-mattei/docker-dns-rs/commit/c19f16950c028b485d492fb512f869bce9d24184))
- *(deps)* Update rust crate tokio to v1.53.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2485](https://github.com/kristof-mattei/docker-dns-rs/pull/2485) ([`056ecd6`](https://github.com/kristof-mattei/docker-dns-rs/commit/056ecd66a7c78d3a305e9f19ffe15c88c8a20716))

### ⚙️ Miscellaneous Tasks

- *(ci)* Increase timeouts by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`afdcbb4`](https://github.com/kristof-mattei/docker-dns-rs/commit/afdcbb4ad0875a47571030915a6e00c07283b90e))
- *(docker)* Compare the PR image against its base commit's image instead of `edge` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`73bd78b`](https://github.com/kristof-mattei/docker-dns-rs/commit/73bd78b97674f97a64d1b60f3fa294d8fcf5cf3a))
- *(github)* Lint the pull request title by [Kristof Mattei](https://github.com/kristof-mattei) in [#2474](https://github.com/kristof-mattei/docker-dns-rs/pull/2474) ([`35a772a`](https://github.com/kristof-mattei/docker-dns-rs/commit/35a772aaf4901097a0d8c27bd681515f8f1f9bea))
- *(release)* Compare the release commit's base image instead of `edge` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`08f21ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/08f21ab3ca6724b24275b69c9479a49fba0823a2))
- Shfmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#2474](https://github.com/kristof-mattei/docker-dns-rs/pull/2474) ([`6fbb336`](https://github.com/kristof-mattei/docker-dns-rs/commit/6fbb3360eb67cbb99bd16caf8ba3b51e8e1af54f))
- Support GitHub stacked PRs by [Kristof Mattei](https://github.com/kristof-mattei) in [#2480](https://github.com/kristof-mattei/docker-dns-rs/pull/2480) ([`5f43637`](https://github.com/kristof-mattei/docker-dns-rs/commit/5f43637d79da34027396a78034bc9618e9d1aaf8))
- Run the changelog selection check on stacked PRs by [Kristof Mattei](https://github.com/kristof-mattei) in [#2480](https://github.com/kristof-mattei/docker-dns-rs/pull/2480) ([`02e9dd7`](https://github.com/kristof-mattei/docker-dns-rs/commit/02e9dd7b88a57134eadcf5034a1cdc9418d1c928))
- Fail the retag when the PR's artifacts were built against another base by [Kristof Mattei](https://github.com/kristof-mattei) in [#2480](https://github.com/kristof-mattei/docker-dns-rs/pull/2480) ([`4f413a3`](https://github.com/kristof-mattei/docker-dns-rs/commit/4f413a3ee58db1614ba3437e6ee9188be9668dc8))
- Identify the build cache's PR from the incoming PR's image by [Kristof Mattei](https://github.com/kristof-mattei) in [#2480](https://github.com/kristof-mattei/docker-dns-rs/pull/2480) ([`adfa27a`](https://github.com/kristof-mattei/docker-dns-rs/commit/adfa27aa44c8f8a8ac1d0e7437d05e4cb96842ce))
- End the Windows `grcov` test-module exclusion at the closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2499](https://github.com/kristof-mattei/docker-dns-rs/pull/2499) ([`e0a715e`](https://github.com/kristof-mattei/docker-dns-rs/commit/e0a715e6f207f2852d280e329ae203e279ba99fb))
- End the Windows `grcov` test-module branch exclusion at the closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2500](https://github.com/kristof-mattei/docker-dns-rs/pull/2500) ([`a48075f`](https://github.com/kristof-mattei/docker-dns-rs/commit/a48075fbbe808a46efef5d64030975d7e69257fd))
- End the Windows `grcov` test-module exclusions only at a bare closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2501](https://github.com/kristof-mattei/docker-dns-rs/pull/2501) ([`273d270`](https://github.com/kristof-mattei/docker-dns-rs/commit/273d270c3e78ce678769cefb62e1362b558d343c))
- End the `grcov` test-module exclusion at the closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`12d6daf`](https://github.com/kristof-mattei/docker-dns-rs/commit/12d6daf7f488ff326e1ce0f0015c17b80a7a0971))
- End the `grcov` test-module branch exclusion at the closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`2a9d642`](https://github.com/kristof-mattei/docker-dns-rs/commit/2a9d6424a522b62e6c9f5bdd9b11c44bb8239dd1))
- End the `grcov` test-module exclusions only at a bare closing brace by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`0e0176f`](https://github.com/kristof-mattei/docker-dns-rs/commit/0e0176f7f2120fa4ea73e52e1ad987ba62319b8f))
- Consolidate the coverage pipeline into `generate-test-report.sh` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2502](https://github.com/kristof-mattei/docker-dns-rs/pull/2502) ([`a30c4db`](https://github.com/kristof-mattei/docker-dns-rs/commit/a30c4dbb2df96934f42afd83df484c328e3eeba0))

### ◀️ Revert

- *(github)* Lint the pull request title by [Kristof Mattei](https://github.com/kristof-mattei) in [#2474](https://github.com/kristof-mattei/docker-dns-rs/pull/2474) ([`d5d1305`](https://github.com/kristof-mattei/docker-dns-rs/commit/d5d1305b1026c616cc8a12e141e9f32546fca5eb))
## [0.13.5](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.4..v0.13.5) - 2026-09-23

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to v0.8.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2451](https://github.com/kristof-mattei/docker-dns-rs/pull/2451) ([`2f44ac2`](https://github.com/kristof-mattei/docker-dns-rs/commit/2f44ac2fe434d06edfedf1a83a74d3b2200195d9))
- *(deps)* Update rust crate twistlock to v0.8.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#2451](https://github.com/kristof-mattei/docker-dns-rs/pull/2451) ([`81b6945`](https://github.com/kristof-mattei/docker-dns-rs/commit/81b69450491bfc08c1ff7ad37f1723b332c34722))
- *(monitor)* Remove only the addresses that are gone on a network reconnect by [Kristof Mattei](https://github.com/kristof-mattei) in [#2456](https://github.com/kristof-mattei/docker-dns-rs/pull/2456) ([`6194a30`](https://github.com/kristof-mattei/docker-dns-rs/commit/6194a3033e456dc9950b44ebdba11bad90daf721))

### 📚 Documentation

- Add run instructions and a configuration table by [Kristof Mattei](https://github.com/kristof-mattei) in [#2452](https://github.com/kristof-mattei/docker-dns-rs/pull/2452) ([`4fcf3e0`](https://github.com/kristof-mattei/docker-dns-rs/commit/4fcf3e001e361730e5d08d0848081a738f05f7dc))

### 🚜 Refactor

- *(monitor)* Rename `NetworkIps` to `ContainerNetworkIps` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2456](https://github.com/kristof-mattei/docker-dns-rs/pull/2456) ([`ee9e5aa`](https://github.com/kristof-mattei/docker-dns-rs/commit/ee9e5aa2688dac8b24d38a1822faad3bc2244d5a))
- *(monitor)* Store `ContainerNetworkIps` as two optional addresses by [Kristof Mattei](https://github.com/kristof-mattei) in [#2456](https://github.com/kristof-mattei/docker-dns-rs/pull/2456) ([`ac6c4db`](https://github.com/kristof-mattei/docker-dns-rs/commit/ac6c4db99c7bf7e697030e92dbebde4fa60fc5c2))

### ⚙️ Miscellaneous Tasks

- *(codeql)* Install mold before the Rust analysis by [Kristof Mattei](https://github.com/kristof-mattei) in [#2431](https://github.com/kristof-mattei/docker-dns-rs/pull/2431) ([`57ea65e`](https://github.com/kristof-mattei/docker-dns-rs/commit/57ea65e196db2aa5643351b8f5de254ad035cba6))
- *(devcontainer)* Install mold from the GitHub release by [Kristof Mattei](https://github.com/kristof-mattei) in [#2445](https://github.com/kristof-mattei/docker-dns-rs/pull/2445) ([`6cece4f`](https://github.com/kristof-mattei/docker-dns-rs/commit/6cece4fb9cca8839d21090057728982422f1b1f9))
- *(release)* Copy the container to Docker Hub from a `docker-io` environment that links to the released tags by [Kristof Mattei](https://github.com/kristof-mattei) in [#2431](https://github.com/kristof-mattei/docker-dns-rs/pull/2431) ([`0e842b0`](https://github.com/kristof-mattei/docker-dns-rs/commit/0e842b00a4b6b771dfc406af570eae697cf3337e))

### 💼 Other

- Link the container binaries with mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#2445](https://github.com/kristof-mattei/docker-dns-rs/pull/2445) ([`525e8a0`](https://github.com/kristof-mattei/docker-dns-rs/commit/525e8a0bed4f69ffeb72679c79ff7ba10fc034b2))
## [0.13.4](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.3..v0.13.4) - 2026-09-18

### 🐛 Bug Fixes

- Treat an empty or blank `RUST_LOG` like an absent one by [Kristof Mattei](https://github.com/kristof-mattei) in [#2414](https://github.com/kristof-mattei/docker-dns-rs/pull/2414) ([`e7ab29e`](https://github.com/kristof-mattei/docker-dns-rs/commit/e7ab29e1925615b53a008555ab95395fb6d7ed53))

### ⚙️ Miscellaneous Tasks

- Add the `authors` and `vendor` OCI labels to the container by [Kristof Mattei](https://github.com/kristof-mattei) in [#2421](https://github.com/kristof-mattei/docker-dns-rs/pull/2421) ([`c99a47a`](https://github.com/kristof-mattei/docker-dns-rs/commit/c99a47add3497590e832ec4c69e4027a13afa808))
## [0.13.3](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.2..v0.13.3) - 2026-09-15

### 🐛 Bug Fixes

- *(monitor)* Demote the "network has no IP addresses" connect warning, it is expected by [Kristof Mattei](https://github.com/kristof-mattei) in [#2406](https://github.com/kristof-mattei/docker-dns-rs/pull/2406) ([`a98bcbe`](https://github.com/kristof-mattei/docker-dns-rs/commit/a98bcbec953c07161ba0af7636c948be2a21044a))
## [0.13.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.1..v0.13.2) - 2026-09-15

### 🐛 Bug Fixes

- *(monitor)* The initial scan skipped compose names and paused containers by [Kristof Mattei](https://github.com/kristof-mattei) in [#2388](https://github.com/kristof-mattei/docker-dns-rs/pull/2388) ([`547016d`](https://github.com/kristof-mattei/docker-dns-rs/commit/547016de2ff61bc00df4173956d7037126ed7cae))
- *(monitor)* Demote the disconnect warnings, these are expected by [Kristof Mattei](https://github.com/kristof-mattei) in [#2394](https://github.com/kristof-mattei/docker-dns-rs/pull/2394) ([`379d15e`](https://github.com/kristof-mattei/docker-dns-rs/commit/379d15e551f4686113b7732e531d33471e2a33d0))
- *(monitor)* Demote the disconnect warnings and shorten the logged ids by [Kristof Mattei](https://github.com/kristof-mattei) in [#2396](https://github.com/kristof-mattei/docker-dns-rs/pull/2396) ([`789a37a`](https://github.com/kristof-mattei/docker-dns-rs/commit/789a37a7185c14281398c3c78ddcd313ee78ebde))
- *(table)* Only log "Added record" when the zone changed by [Kristof Mattei](https://github.com/kristof-mattei) in [#2392](https://github.com/kristof-mattei/docker-dns-rs/pull/2392) ([`28e6f5e`](https://github.com/kristof-mattei/docker-dns-rs/commit/28e6f5e2cf927bbdc77d072730151371d0cfea90))
- Queries during the initial scan were answered from an empty zone by [Kristof Mattei](https://github.com/kristof-mattei) in [#2390](https://github.com/kristof-mattei/docker-dns-rs/pull/2390) ([`ab4b0ca`](https://github.com/kristof-mattei/docker-dns-rs/commit/ab4b0cacb939cf8c0f883ae0c0be0cca6f46b77d))

### 🚜 Refactor

- *(monitor)* Stop skipping the add when the ips didn't change by [Kristof Mattei](https://github.com/kristof-mattei) in [#2392](https://github.com/kristof-mattei/docker-dns-rs/pull/2392) ([`c7d2e2b`](https://github.com/kristof-mattei/docker-dns-rs/commit/c7d2e2bde711e53c7430bcff2487ae393fe9e698))
## [0.13.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.13.0..v0.13.1) - 2026-09-13

### 💼 Other

- Name the entrypoint binary after the application by [Kristof Mattei](https://github.com/kristof-mattei) in [#2382](https://github.com/kristof-mattei/docker-dns-rs/pull/2382) ([`31126fc`](https://github.com/kristof-mattei/docker-dns-rs/commit/31126fc1e47b47022d7fd6f7a190cde21ccd93b5))
## [0.13.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.7..v0.13.0) - 2026-09-12

### 🚀 Features

- *(monitor)* Identify the Docker event behind every record log line by [Kristof Mattei](https://github.com/kristof-mattei) in [#2378](https://github.com/kristof-mattei/docker-dns-rs/pull/2378) ([`7917ca1`](https://github.com/kristof-mattei/docker-dns-rs/commit/7917ca1ec2bd5b8ebdc59aa9b97675f9c279bbce))
## [0.12.7](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.6..v0.12.7) - 2026-09-12

### 🐛 Bug Fixes

- *(deps)* Update hickory-dns monorepo to v0.26.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2369](https://github.com/kristof-mattei/docker-dns-rs/pull/2369) ([`dd89eb4`](https://github.com/kristof-mattei/docker-dns-rs/commit/dd89eb43720091150f0c02e849a2b811a5bc07ae))
- Re-raise fatal signals instead of exiting 128+n by [Kristof Mattei](https://github.com/kristof-mattei) in [#2377](https://github.com/kristof-mattei/docker-dns-rs/pull/2377) ([`65b5062`](https://github.com/kristof-mattei/docker-dns-rs/commit/65b50627a610ae77e2ef01a7e1139eb9c4b84cc6))
## [0.12.6](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.5..v0.12.6) - 2026-09-03

### ⚙️ Miscellaneous Tasks

- Set workspace `description` in `Cargo.toml` by [Kristof Mattei](https://github.com/kristof-mattei) in [#2345](https://github.com/kristof-mattei/docker-dns-rs/pull/2345) ([`4f2c371`](https://github.com/kristof-mattei/docker-dns-rs/commit/4f2c371073ac7614e06fe39b503fcc0f97a76f92))
## [0.12.5](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.4..v0.12.5) - 2026-09-03

### 🐛 Bug Fixes

- *(config)* Require `--client-key` and `--client-cert` together by [Kristof Mattei](https://github.com/kristof-mattei) in [#2339](https://github.com/kristof-mattei/docker-dns-rs/pull/2339) ([`f8010aa`](https://github.com/kristof-mattei/docker-dns-rs/commit/f8010aa57bcbbbcf6e7315b2ed06627828ca6050))
- *(deps)* Update hickory-dns monorepo to v0.26.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2342](https://github.com/kristof-mattei/docker-dns-rs/pull/2342) ([`41f9345`](https://github.com/kristof-mattei/docker-dns-rs/commit/41f93452d3cfd63b03869b646ef9f7e149fe6c15))

### ⚙️ Miscellaneous Tasks

- Update dictionary by [Kristof Mattei](https://github.com/kristof-mattei) in [#2272](https://github.com/kristof-mattei/docker-dns-rs/pull/2272) ([`7d8dfb3`](https://github.com/kristof-mattei/docker-dns-rs/commit/7d8dfb3132bff15ec3d5f0a8f79279fcceb0a5a7))
## [0.12.4](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.3..v0.12.4) - 2026-08-01

### 🐛 Bug Fixes

- *(ci)* Poll for the release source tag instead of racing the push retag by [Kristof Mattei](https://github.com/kristof-mattei) in [#2245](https://github.com/kristof-mattei/docker-dns-rs/pull/2245) ([`c0be1d5`](https://github.com/kristof-mattei/docker-dns-rs/commit/c0be1d5486cbb92bf8772e4aff991b4da9861f99))
- *(ci)* Skip Docker Hub tags that already exist with the expected digest by [Kristof Mattei](https://github.com/kristof-mattei) in [#2245](https://github.com/kristof-mattei/docker-dns-rs/pull/2245) ([`784a607`](https://github.com/kristof-mattei/docker-dns-rs/commit/784a607d54f6872e85ed0fc069377ae347530858))
- *(ci)* Give untagged container versions a grace period before cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#2246](https://github.com/kristof-mattei/docker-dns-rs/pull/2246) ([`9ee8d74`](https://github.com/kristof-mattei/docker-dns-rs/commit/9ee8d74bd0d58c14a23d09343a26efe31527a8b7))
## [0.12.3](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.2..v0.12.3) - 2026-07-31

### 🐛 Bug Fixes

- *(ci)* Disable asking for funds when installing pnpm by [Kristof Mattei](https://github.com/kristof-mattei) in [#2185](https://github.com/kristof-mattei/docker-dns-rs/pull/2185) ([`b661b33`](https://github.com/kristof-mattei/docker-dns-rs/commit/b661b336aeed70395e1a0a25484b48d88f6d3cb4))
- *(ci)* Merge the PR based on the branch name, not the url by [Kristof Mattei](https://github.com/kristof-mattei) in [#2222](https://github.com/kristof-mattei/docker-dns-rs/pull/2222) ([`b0af60a`](https://github.com/kristof-mattei/docker-dns-rs/commit/b0af60a01b2f10665e3d2ffaf658fc5e9f4c1cff))
- *(ci)* Address actionlint by [Kristof Mattei](https://github.com/kristof-mattei) in [#2239](https://github.com/kristof-mattei/docker-dns-rs/pull/2239) ([`3d8e464`](https://github.com/kristof-mattei/docker-dns-rs/commit/3d8e4648ec20159a31b930c0a6a6f39fa5b0eb6e))
- *(deps)* Update rust crate regex to v1.13.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2177](https://github.com/kristof-mattei/docker-dns-rs/pull/2177) ([`ce3d765`](https://github.com/kristof-mattei/docker-dns-rs/commit/ce3d76559351b3b4a06f55473efb40a144fb575c))
- *(deps)* Update rust crate async-trait to v0.1.91 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2188](https://github.com/kristof-mattei/docker-dns-rs/pull/2188) ([`72af37a`](https://github.com/kristof-mattei/docker-dns-rs/commit/72af37a829c920e7510b926ff0af38d9f5248dc7))
- *(deps)* Update rust crate tokio to v1.53.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2198](https://github.com/kristof-mattei/docker-dns-rs/pull/2198) ([`25e2e65`](https://github.com/kristof-mattei/docker-dns-rs/commit/25e2e65ef57861d838828954997b2f683a42e352))
- *(deps)* Update rust crate tokio-util to v0.7.19 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2203](https://github.com/kristof-mattei/docker-dns-rs/pull/2203) ([`58b3330`](https://github.com/kristof-mattei/docker-dns-rs/commit/58b333065a85f155341a57775f3a49fde5400f3a))
- *(deps)* Update rust crate libc to v0.2.189 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2205](https://github.com/kristof-mattei/docker-dns-rs/pull/2205) ([`448d488`](https://github.com/kristof-mattei/docker-dns-rs/commit/448d488e46269ff549fb961f26841a9d67aede57))
- *(deps)* Update rust crate clap to v4.6.5 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2241](https://github.com/kristof-mattei/docker-dns-rs/pull/2241) ([`06f595e`](https://github.com/kristof-mattei/docker-dns-rs/commit/06f595e3aa9986f24d85facd5f2856104eddafb3))
- Prettier config typescript version by [Kristof Mattei](https://github.com/kristof-mattei) in [#2222](https://github.com/kristof-mattei/docker-dns-rs/pull/2222) ([`9a04bc8`](https://github.com/kristof-mattei/docker-dns-rs/commit/9a04bc814c428efb9b1af82b6395e8a08fb69caa))
- For markdown, decrease tabwidth by [Kristof Mattei](https://github.com/kristof-mattei) in [#2222](https://github.com/kristof-mattei/docker-dns-rs/pull/2222) ([`775286c`](https://github.com/kristof-mattei/docker-dns-rs/commit/775286c57e10452aa3580f168399f48f50066e40))

### ⚙️ Miscellaneous Tasks

- *(ci)* Long-form options by [Kristof Mattei](https://github.com/kristof-mattei) in [#2192](https://github.com/kristof-mattei/docker-dns-rs/pull/2192) ([`8cc89ce`](https://github.com/kristof-mattei/docker-dns-rs/commit/8cc89ce310fd951216ebb9bf5dad46a9eb5b4cab))
- *(ci)* Create release commits with the api so they're signed by [Kristof Mattei](https://github.com/kristof-mattei) in [#2231](https://github.com/kristof-mattei/docker-dns-rs/pull/2231) ([`0cacc4c`](https://github.com/kristof-mattei/docker-dns-rs/commit/0cacc4cfff7e3e44eaaa27a9fcdf0d7006720c8b))
- *(ci)* Let release runs finish and clean up stranded branches by [Kristof Mattei](https://github.com/kristof-mattei) in [#2231](https://github.com/kristof-mattei/docker-dns-rs/pull/2231) ([`09c302f`](https://github.com/kristof-mattei/docker-dns-rs/commit/09c302fef81815f523c7a8fa2b849b02222d3bdc))
- *(ci)* Pass the github token to git-cliff via the environment by [Kristof Mattei](https://github.com/kristof-mattei) in [#2232](https://github.com/kristof-mattei/docker-dns-rs/pull/2232) ([`73fe1c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/73fe1c0d32e7de5d97b90a7ee7433ef7edb75959))
- *(ci)* Only mark stable releases as latest by [Kristof Mattei](https://github.com/kristof-mattei) in [#2232](https://github.com/kristof-mattei/docker-dns-rs/pull/2232) ([`357e974`](https://github.com/kristof-mattei/docker-dns-rs/commit/357e974a1e321345048fc53d805da083c191149e))
- *(ci)* Update the release PR body via the rest api by [Kristof Mattei](https://github.com/kristof-mattei) in [#2238](https://github.com/kristof-mattei/docker-dns-rs/pull/2238) ([`0358506`](https://github.com/kristof-mattei/docker-dns-rs/commit/035850687f39ce852128a059f83f596cba9fab40))
- *(ci)* Upload images sequentially by [Kristof Mattei](https://github.com/kristof-mattei) in [#2239](https://github.com/kristof-mattei/docker-dns-rs/pull/2239) ([`128f6d4`](https://github.com/kristof-mattei/docker-dns-rs/commit/128f6d4a0436cec8aeba4754262307ff0274b9df))
- Ban more macros by [Kristof Mattei](https://github.com/kristof-mattei) in [#2152](https://github.com/kristof-mattei/docker-dns-rs/pull/2152) ([`602457a`](https://github.com/kristof-mattei/docker-dns-rs/commit/602457a4d5bcd65f5214d48e5601836041bebc0f))
- Cspell by [Kristof Mattei](https://github.com/kristof-mattei) in [#2192](https://github.com/kristof-mattei/docker-dns-rs/pull/2192) ([`9f5797a`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f5797a16adf5f2880b5bbdea2827ad7cf465688))
- Remove copilot instructions as copilot is now behind a paywall by [Kristof Mattei](https://github.com/kristof-mattei) in [#2222](https://github.com/kristof-mattei/docker-dns-rs/pull/2222) ([`8a34ae2`](https://github.com/kristof-mattei/docker-dns-rs/commit/8a34ae290dfdb5ddf5d2b73eeca90a14146f3e9b))
- Remove unused word by [Kristof Mattei](https://github.com/kristof-mattei) in [#2240](https://github.com/kristof-mattei/docker-dns-rs/pull/2240) ([`4cf5b2d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4cf5b2dbd13e7d5f8143634ffaa773f10175141c))
- Update dictionary by [Kristof Mattei](https://github.com/kristof-mattei) in [#2240](https://github.com/kristof-mattei/docker-dns-rs/pull/2240) ([`e7f3adf`](https://github.com/kristof-mattei/docker-dns-rs/commit/e7f3adf73bd90fcf5c8312052e247aafa3bb5dea))

### 💼 Other

- Generate SBOM & provenance attestations, embedding the actual crate list via cargo-auditable by [Kristof Mattei](https://github.com/kristof-mattei) in [#2238](https://github.com/kristof-mattei/docker-dns-rs/pull/2238) ([`7069ac7`](https://github.com/kristof-mattei/docker-dns-rs/commit/7069ac7c50b8a9c3eab63e1b31ebf77164141d7c))
## [0.12.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.1..v0.12.2) - 2026-07-07

### 🐛 Bug Fixes

- *(ci)* Parallel upload by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`c690c06`](https://github.com/kristof-mattei/docker-dns-rs/commit/c690c0622b43647b20f2f31e5a2b8fcab6418b3c))
- *(ci)* Disable caching ./target by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`b9452ad`](https://github.com/kristof-mattei/docker-dns-rs/commit/b9452adde2041cfb056b250b9dc1fe33ff81347b))
- *(ci)* `warm-up-cache` does not need mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`b1f29a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/b1f29a5cf0d51fb9b9d5c86f3a437548832b04e9))
- *(ci)* Don't cache cargo registry by [Kristof Mattei](https://github.com/kristof-mattei) in [#2140](https://github.com/kristof-mattei/docker-dns-rs/pull/2140) ([`4122327`](https://github.com/kristof-mattei/docker-dns-rs/commit/41223274ed701eafd121660d73c9d77bb073167d))
- *(ci)* Disable registry caching in crate release by [Kristof Mattei](https://github.com/kristof-mattei) in [#2140](https://github.com/kristof-mattei/docker-dns-rs/pull/2140) ([`227ac02`](https://github.com/kristof-mattei/docker-dns-rs/commit/227ac0201fe4cf8ad8a6f8d5df08c1c369b11df5))
- *(ci)* No verbose by [Kristof Mattei](https://github.com/kristof-mattei) in [#2142](https://github.com/kristof-mattei/docker-dns-rs/pull/2142) ([`9f5c5d2`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f5c5d2d9af8f09f1ecfb29a539d0e9bbfcb2695))
- *(ci)* Add missing read permissions by [Kristof Mattei](https://github.com/kristof-mattei) in [#2143](https://github.com/kristof-mattei/docker-dns-rs/pull/2143) ([`0272238`](https://github.com/kristof-mattei/docker-dns-rs/commit/027223880c30bf615630839cf7913ba63549b4fd))
- *(ci)* Retry installing spellcheck, it's sometimes flaky, also disable compile when the HTTP request fails by [Kristof Mattei](https://github.com/kristof-mattei) in [#2148](https://github.com/kristof-mattei/docker-dns-rs/pull/2148) ([`1dd49a7`](https://github.com/kristof-mattei/docker-dns-rs/commit/1dd49a7b7cda4f75ec810e29fdea0c7e7357abd5))
- *(deps)* Pin dependencies by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`6e3faf5`](https://github.com/kristof-mattei/docker-dns-rs/commit/6e3faf5afa52deaeb3d8539dc6e2f79268559d11))
- `cargo-fmt` does not need cache, and shouldn't try to restore it, worse, it could save a broken cache should `warm-up-cache` fail by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`f30035a`](https://github.com/kristof-mattei/docker-dns-rs/commit/f30035a937be4e0f0ff705beb239c300b7d7c3a4))
- Remove the `-build` in the cache name by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`ec0649f`](https://github.com/kristof-mattei/docker-dns-rs/commit/ec0649fb55579105c509cadd533d83e0143eb150))
- Only restore by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`cb8f178`](https://github.com/kristof-mattei/docker-dns-rs/commit/cb8f1786ae3b72f919f13b8a73410ba63c0b2b86))
- Use parameterized CARGO_FEATURES by [Kristof Mattei](https://github.com/kristof-mattei) in [#2141](https://github.com/kristof-mattei/docker-dns-rs/pull/2141) ([`c6ef9ca`](https://github.com/kristof-mattei/docker-dns-rs/commit/c6ef9ca76047baa97930b091300229e4bf9fd2c6))

### ⚙️ Miscellaneous Tasks

- Tasks.json should not be executable by [Kristof Mattei](https://github.com/kristof-mattei) in [#2138](https://github.com/kristof-mattei/docker-dns-rs/pull/2138) ([`5527290`](https://github.com/kristof-mattei/docker-dns-rs/commit/552729080cf37c4ef92e90228e73971c42540bd9))
- Missing codeql.yml permission by [Kristof Mattei](https://github.com/kristof-mattei) in [#2143](https://github.com/kristof-mattei/docker-dns-rs/pull/2143) ([`760bd59`](https://github.com/kristof-mattei/docker-dns-rs/commit/760bd592b94e4b01b2220f40a96ff8430a312015))
- Missing attestation permission by [Kristof Mattei](https://github.com/kristof-mattei) in [#2144](https://github.com/kristof-mattei/docker-dns-rs/pull/2144) ([`babe2a3`](https://github.com/kristof-mattei/docker-dns-rs/commit/babe2a3c30a87c76a47a9429c24330ab8fb09859))
## [0.12.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.12.0..v0.12.1) - 2026-07-01

### 🐛 Bug Fixes

- *(deps)* Update hickory-dns monorepo to 0.26.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1959](https://github.com/kristof-mattei/docker-dns-rs/pull/1959) ([`955c2a7`](https://github.com/kristof-mattei/docker-dns-rs/commit/955c2a71bf4b5cbd5873891f85bd364de67f0d02))
- *(deps)* Update rust crate tokio to 1.52.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1980](https://github.com/kristof-mattei/docker-dns-rs/pull/1980) ([`a598ae0`](https://github.com/kristof-mattei/docker-dns-rs/commit/a598ae03b14e7e2a4f5feabf7a9e6bd17023f003))
- *(deps)* Update rust crate hashbrown to 0.17.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1985](https://github.com/kristof-mattei/docker-dns-rs/pull/1985) ([`6da7df0`](https://github.com/kristof-mattei/docker-dns-rs/commit/6da7df03ba646c516cf607ee6b7cbfaf0aa270a1))
- *(deps)* Update rust crate mimalloc to 0.1.52 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`1890f97`](https://github.com/kristof-mattei/docker-dns-rs/commit/1890f97240cf108d41c370179666282ebe343759))
- *(deps)* Update rust crate regex to 1.12.4 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2072](https://github.com/kristof-mattei/docker-dns-rs/pull/2072) ([`015ec25`](https://github.com/kristof-mattei/docker-dns-rs/commit/015ec25e11b0316c48671c2ebf7dccbf4c9184e0))
- *(deps)* Update rust crate itertools to 0.15.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2090](https://github.com/kristof-mattei/docker-dns-rs/pull/2090) ([`f0578b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/f0578b7de92b0089e28be4e430a0235a98dfea93))
- *(deps)* Pin dependencies by [renovate\[bot\]](https://github.com/renovate[bot]) in [#2120](https://github.com/kristof-mattei/docker-dns-rs/pull/2120) ([`c4df6fe`](https://github.com/kristof-mattei/docker-dns-rs/commit/c4df6fe0b59044b2db09de77d9be0066fc9a1a36))

### ⚙️ Miscellaneous Tasks

- Node v26 and pnpm 11.2.2 by [Kristof Mattei](https://github.com/kristof-mattei) in [#2020](https://github.com/kristof-mattei/docker-dns-rs/pull/2020) ([`16139f7`](https://github.com/kristof-mattei/docker-dns-rs/commit/16139f7f5ad75af955e9cb7cce9a5968d478ee04))
- Enable `as_conversions` lint by [Kristof Mattei](https://github.com/kristof-mattei) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`3bfb7bb`](https://github.com/kristof-mattei/docker-dns-rs/commit/3bfb7bb6d1a60f11ecfa7c46b7b6f3d5f4e795a0))
- Re-establish link by [Kristof Mattei](https://github.com/kristof-mattei) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`77821ca`](https://github.com/kristof-mattei/docker-dns-rs/commit/77821cac69a3d9628e52337ba2ed58c71e2737b2))
- Re-establish contents by [Kristof Mattei](https://github.com/kristof-mattei) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`5ed9c5f`](https://github.com/kristof-mattei/docker-dns-rs/commit/5ed9c5f8e0343057cf7b104a2ca480c70d1b21d6))
- Fix botched merge by [Kristof Mattei](https://github.com/kristof-mattei) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`6f7a385`](https://github.com/kristof-mattei/docker-dns-rs/commit/6f7a385889f78052f535d8674070f6e7bdb747e5))
- Address new lint by [Kristof Mattei](https://github.com/kristof-mattei) in [#2033](https://github.com/kristof-mattei/docker-dns-rs/pull/2033) ([`d93f82d`](https://github.com/kristof-mattei/docker-dns-rs/commit/d93f82de471b35cf8e048f5eaf720052a9ce89ec))
- Mandate `pretty_assertions::assert_matches` over `std` version by [Kristof Mattei](https://github.com/kristof-mattei) in [#2048](https://github.com/kristof-mattei/docker-dns-rs/pull/2048) ([`d5e030c`](https://github.com/kristof-mattei/docker-dns-rs/commit/d5e030cf9a767a50b2c10ad5eac80bf2257c49ab))
## [0.12.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.6..v0.12.0) - 2026-04-25

### 🚀 Features

- Checkbox to allow for auto-merging a release PR by [Kristof Mattei](https://github.com/kristof-mattei) in [#1947](https://github.com/kristof-mattei/docker-dns-rs/pull/1947) ([`8b67c89`](https://github.com/kristof-mattei/docker-dns-rs/commit/8b67c89b30a8d6b3d4822110734fa4497caabe28))

### 🐛 Bug Fixes

- More biased by [Kristof Mattei](https://github.com/kristof-mattei) in [#1944](https://github.com/kristof-mattei/docker-dns-rs/pull/1944) ([`8d9beb4`](https://github.com/kristof-mattei/docker-dns-rs/commit/8d9beb4db8dbfb0bad0b9ab906430e5bb80d7f73))
- Improve logging for intercepted queries by [Kristof Mattei](https://github.com/kristof-mattei) in [#1945](https://github.com/kristof-mattei/docker-dns-rs/pull/1945) ([`07d2218`](https://github.com/kristof-mattei/docker-dns-rs/commit/07d22183246932b6d74a9cf15b9106123da5b9d7))
## [0.11.6](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.5..v0.11.6) - 2026-04-25

### 🐛 Bug Fixes

- Added / updated log message by [Kristof Mattei](https://github.com/kristof-mattei) in [#1942](https://github.com/kristof-mattei/docker-dns-rs/pull/1942) ([`60928e3`](https://github.com/kristof-mattei/docker-dns-rs/commit/60928e3b624afb37909189882ca360ea7da6e4da))
## [0.11.5](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.4..v0.11.5) - 2026-04-25

### 🐛 Bug Fixes

- *(deps)* Update rust crate mimalloc to 0.1.50 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1933](https://github.com/kristof-mattei/docker-dns-rs/pull/1933) ([`f488e9c`](https://github.com/kristof-mattei/docker-dns-rs/commit/f488e9c023782304221631029603e77be7779648))
- *(deps)* Update rust crate libc to 0.2.186 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1934](https://github.com/kristof-mattei/docker-dns-rs/pull/1934) ([`55f9b51`](https://github.com/kristof-mattei/docker-dns-rs/commit/55f9b519bf8cb352f11dc078149f473dc5944722))
- *(deps)* Update rust crate twistlock to 0.2.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1935](https://github.com/kristof-mattei/docker-dns-rs/pull/1935) ([`aee6259`](https://github.com/kristof-mattei/docker-dns-rs/commit/aee6259f8e32a32ce92fb8fc5d6f0e52e7ae4341))

### ⚙️ Miscellaneous Tasks

- Move to keep track by [Kristof Mattei](https://github.com/kristof-mattei) in [#1933](https://github.com/kristof-mattei/docker-dns-rs/pull/1933) ([`4f61f4d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4f61f4da5e8d031e0a86a0170176c516dc536ea9))
- Restore by [Kristof Mattei](https://github.com/kristof-mattei) in [#1933](https://github.com/kristof-mattei/docker-dns-rs/pull/1933) ([`a85832f`](https://github.com/kristof-mattei/docker-dns-rs/commit/a85832f19cfb956554bc32814d469b6d56a6b35a))
## [0.11.4](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.3..v0.11.4) - 2026-04-23

### 🐛 Bug Fixes

- *(deps)* Update rust crate mimalloc to 0.1.50 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1928](https://github.com/kristof-mattei/docker-dns-rs/pull/1928) ([`25511ec`](https://github.com/kristof-mattei/docker-dns-rs/commit/25511ecd3bd3aee2f8e99a0fe107e15639f1ba88))
## [0.11.3](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.2..v0.11.3) - 2026-04-20

### 🐛 Bug Fixes

- *(deps)* Update rust crate mimalloc to 0.1.49 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1916](https://github.com/kristof-mattei/docker-dns-rs/pull/1916) ([`777864a`](https://github.com/kristof-mattei/docker-dns-rs/commit/777864aaed682d6a2edf97bba57d440e4ba46a85))
- *(deps)* `mimalloc` by default now is v3, removing flag by [Kristof Mattei](https://github.com/kristof-mattei) in [#1916](https://github.com/kristof-mattei/docker-dns-rs/pull/1916) ([`d5cb301`](https://github.com/kristof-mattei/docker-dns-rs/commit/d5cb301fff45d6c867fc08292984b9114c6e55cc))
- *(deps)* `mimalloc` by default now is v3, removing flag by [Kristof Mattei](https://github.com/kristof-mattei) in [#1920](https://github.com/kristof-mattei/docker-dns-rs/pull/1920) ([`c0fdb8a`](https://github.com/kristof-mattei/docker-dns-rs/commit/c0fdb8aa5fae0dd08bcfb2441388bd458dd23a0c))

### ⚙️ Miscellaneous Tasks

- Remove outdated comment by [Kristof Mattei](https://github.com/kristof-mattei) in [#1914](https://github.com/kristof-mattei/docker-dns-rs/pull/1914) ([`53bdf4a`](https://github.com/kristof-mattei/docker-dns-rs/commit/53bdf4a8a5ff6175a649602f60b9db257dfe1c37))
- Consolidate with other projects by [Kristof Mattei](https://github.com/kristof-mattei) in [#1921](https://github.com/kristof-mattei/docker-dns-rs/pull/1921) ([`e80e925`](https://github.com/kristof-mattei/docker-dns-rs/commit/e80e925e33998f6e1e4ec8fc496acb66f873bf49))
## [0.11.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.1..v0.11.2) - 2026-04-18

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to 0.2.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1910](https://github.com/kristof-mattei/docker-dns-rs/pull/1910) ([`645fb18`](https://github.com/kristof-mattei/docker-dns-rs/commit/645fb18272f2dff77cfe869ede67b15067c05115))
- Disable plugins by [Kristof Mattei](https://github.com/kristof-mattei) in [#1911](https://github.com/kristof-mattei/docker-dns-rs/pull/1911) ([`3725751`](https://github.com/kristof-mattei/docker-dns-rs/commit/37257510cce405e0426a57c6e76ec53d73454c91))

### ⚙️ Miscellaneous Tasks

- *(release)* Link in release proposal now points to sha as tag doesn't exist yet by [Kristof Mattei](https://github.com/kristof-mattei) in [#1911](https://github.com/kristof-mattei/docker-dns-rs/pull/1911) ([`f2bcfc8`](https://github.com/kristof-mattei/docker-dns-rs/commit/f2bcfc8ed61488c9863b26533432becd6e7267df))
## [0.11.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.11.0..v0.11.1) - 2026-04-17

### 🐛 Bug Fixes

- *(deps)* Update rust crate twistlock to 0.1.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1904](https://github.com/kristof-mattei/docker-dns-rs/pull/1904) ([`5453899`](https://github.com/kristof-mattei/docker-dns-rs/commit/545389949b6bf1e2c19bf0fc0a154d8c414036e0))
- Don't inline in message, clearer for when we do json logging by [Kristof Mattei](https://github.com/kristof-mattei) in [#1906](https://github.com/kristof-mattei/docker-dns-rs/pull/1906) ([`38ea3b2`](https://github.com/kristof-mattei/docker-dns-rs/commit/38ea3b2079c92ac30f774b7485e18df53fda909f))

### ⚙️ Miscellaneous Tasks

- Twistlock update by [Kristof Mattei](https://github.com/kristof-mattei) in [#1905](https://github.com/kristof-mattei/docker-dns-rs/pull/1905) ([`91c3d03`](https://github.com/kristof-mattei/docker-dns-rs/commit/91c3d037a54d199ead2de646af6c8a409c4b8415))
## [0.11.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.10.0..v0.11.0) - 2026-04-17

### 🚀 Features

- Use twistlock for shared docker interactions by [Kristof Mattei](https://github.com/kristof-mattei) in [#1895](https://github.com/kristof-mattei/docker-dns-rs/pull/1895) ([`4e140a0`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e140a0152cd3ec332aea378e9234dcb09f5b632))

### 🐛 Bug Fixes

- *(deps)* Update rust crate hashbrown to 0.17.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1856](https://github.com/kristof-mattei/docker-dns-rs/pull/1856) ([`8d421f3`](https://github.com/kristof-mattei/docker-dns-rs/commit/8d421f3f6eea7cc826dd3ede5278cb1a65f59733))
- *(deps)* Update rust crate hyper-unix-socket to 0.6.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1871](https://github.com/kristof-mattei/docker-dns-rs/pull/1871) ([`cb55407`](https://github.com/kristof-mattei/docker-dns-rs/commit/cb554077b48b8ad778cfb8da468455f97894a94d))
- *(deps)* Update rust crate hyper-rustls to 0.27.9 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1879](https://github.com/kristof-mattei/docker-dns-rs/pull/1879) ([`bcc07c8`](https://github.com/kristof-mattei/docker-dns-rs/commit/bcc07c8ecc3ff35e2449b0bc43619c6e90bc5dda))
- *(deps)* Update rust crate tokio to 1.52.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1894](https://github.com/kristof-mattei/docker-dns-rs/pull/1894) ([`96e9eab`](https://github.com/kristof-mattei/docker-dns-rs/commit/96e9eabfbc804156e71b5210f8d3e6d07c0b7d5e))
- *(deps)* Update rust crate clap to 4.6.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1895](https://github.com/kristof-mattei/docker-dns-rs/pull/1895) ([`4a9ea4f`](https://github.com/kristof-mattei/docker-dns-rs/commit/4a9ea4f276e7b534ad228d426f2d7f72ee02dab1))
- *(deps)* Update rust crate hickory-server to 0.26.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1900](https://github.com/kristof-mattei/docker-dns-rs/pull/1900) ([`449348c`](https://github.com/kristof-mattei/docker-dns-rs/commit/449348c4d692f9b72d896d4860543290701f72c4))
- We can now release without having ANY tags on the repo by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`80cbc44`](https://github.com/kristof-mattei/docker-dns-rs/commit/80cbc44189bf721637640dbf7257f852ca82f877))
- Hashbrown 0.17.0 changed trait restrictions, need to explicitly create key now, see https://github.com/rust-lang/hashbrown/issues/711 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1856](https://github.com/kristof-mattei/docker-dns-rs/pull/1856) ([`cfea160`](https://github.com/kristof-mattei/docker-dns-rs/commit/cfea160633327656d404b191dccf016916dbdeec))
- Hickory 0.26.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1900](https://github.com/kristof-mattei/docker-dns-rs/pull/1900) ([`dc4d514`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc4d514dbc85494c444e4d082c8fcecac5d15549))
- Twistlock is now on crates.io by [Kristof Mattei](https://github.com/kristof-mattei) in [#1902](https://github.com/kristof-mattei/docker-dns-rs/pull/1902) ([`8b62125`](https://github.com/kristof-mattei/docker-dns-rs/commit/8b62125428e220005fea8f23bde4fd091bcdc61f))

### ⚙️ Miscellaneous Tasks

- *(ci)* Upload edge to docker.io by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`f235bac`](https://github.com/kristof-mattei/docker-dns-rs/commit/f235bac7e7bf720a4c42711f12fa57cb361c6adf))
- *(ci)* Reattest every stage by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`19c7f04`](https://github.com/kristof-mattei/docker-dns-rs/commit/19c7f048fad6474f798c9d810dbe1d2278731d6d))
- *(ci)* Use skopeo wherever possible by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`50a6786`](https://github.com/kristof-mattei/docker-dns-rs/commit/50a678665fd200021293e938c0b493891077a5ef))
- *(ci)* Scout for visualizing cves etc by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`2fe6e06`](https://github.com/kristof-mattei/docker-dns-rs/commit/2fe6e06ada42423eeacec95be6a29ccbd3806068))
- *(ci)* Username is not secret by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`7d168f4`](https://github.com/kristof-mattei/docker-dns-rs/commit/7d168f446d7bbdabaf2bd58c2818af2a65b07c41))
- *(ci)* Restore ability to do prerelease versions by [Kristof Mattei](https://github.com/kristof-mattei) in [#1860](https://github.com/kristof-mattei/docker-dns-rs/pull/1860) ([`7c5b0ea`](https://github.com/kristof-mattei/docker-dns-rs/commit/7c5b0ea895c5e92aa3c69fec62e3a7156f2ca183))
- *(ci)* Allow re-release pre-release without having to add features by [Kristof Mattei](https://github.com/kristof-mattei) in [#1860](https://github.com/kristof-mattei/docker-dns-rs/pull/1860) ([`657a7db`](https://github.com/kristof-mattei/docker-dns-rs/commit/657a7db145169f1dd3cd17b587324fae32ec4d04))
- Fix fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1841](https://github.com/kristof-mattei/docker-dns-rs/pull/1841) ([`1c63af5`](https://github.com/kristof-mattei/docker-dns-rs/commit/1c63af585079ee98e0b241fc6683c31982159106))
- Wip, moving to twistlock by [Kristof Mattei](https://github.com/kristof-mattei) in [#1895](https://github.com/kristof-mattei/docker-dns-rs/pull/1895) ([`9f1c881`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f1c881d631404fdf80f999de57f26348cbbcce8))
- Clean up unused packages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1895](https://github.com/kristof-mattei/docker-dns-rs/pull/1895) ([`4b6be0b`](https://github.com/kristof-mattei/docker-dns-rs/commit/4b6be0bf0e1b8c761062a148e9c867c6f94a5c1f))
- Bump twistlock by [Kristof Mattei](https://github.com/kristof-mattei) in [#1895](https://github.com/kristof-mattei/docker-dns-rs/pull/1895) ([`dbb137c`](https://github.com/kristof-mattei/docker-dns-rs/commit/dbb137cde283f101a0deac73e925bd5ef890d604))
- From secs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1900](https://github.com/kristof-mattei/docker-dns-rs/pull/1900) ([`3f9bfbd`](https://github.com/kristof-mattei/docker-dns-rs/commit/3f9bfbd87a3cb96cbdfc419930d098c4a03232f4))
- Update twistlock to version that works on windows by [Kristof Mattei](https://github.com/kristof-mattei) in [#1899](https://github.com/kristof-mattei/docker-dns-rs/pull/1899) ([`4313371`](https://github.com/kristof-mattei/docker-dns-rs/commit/43133711d200504b022d1371cb5773d5b907ce81))
- From secs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1899](https://github.com/kristof-mattei/docker-dns-rs/pull/1899) ([`b3ed02c`](https://github.com/kristof-mattei/docker-dns-rs/commit/b3ed02cb0231a4500a4e0e0193c5bb711a57d0c8))
## [0.10.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.9.0..v0.10.0) - 2026-04-02

### 🚀 Features

- Dump config on startup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1834](https://github.com/kristof-mattei/docker-dns-rs/pull/1834) ([`e938f2f`](https://github.com/kristof-mattei/docker-dns-rs/commit/e938f2f539f15cf6fef851c257bc741ac5057009))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.10.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1835](https://github.com/kristof-mattei/docker-dns-rs/pull/1835) ([`8a5a373`](https://github.com/kristof-mattei/docker-dns-rs/commit/8a5a3737ab8b43aeb7b30712adc8e0bcd4ef28f0))
## [0.9.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.8.2..v0.9.0) - 2026-04-02

### 🚀 Features

- Allow passing in static FQDNs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`67c3770`](https://github.com/kristof-mattei/docker-dns-rs/commit/67c37708c03991a45cf62a56b75e6f12971a8df8))

### 🐛 Bug Fixes

- Parameter takes in seconds, no milliseconds by [Kristof Mattei](https://github.com/kristof-mattei) in [#1830](https://github.com/kristof-mattei/docker-dns-rs/pull/1830) ([`52bdc76`](https://github.com/kristof-mattei/docker-dns-rs/commit/52bdc7672571d47eef21889ad4e3c289423fe39a))
- Update parameter wording by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`d02b33d`](https://github.com/kristof-mattei/docker-dns-rs/commit/d02b33db2d33c143b16cd083db8085e36501cfde))
- Fallthrough by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`7dc23b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/7dc23b7ec2c98bb595f07501e01ef734e7de959e))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.9.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1832](https://github.com/kristof-mattei/docker-dns-rs/pull/1832) ([`0a2117f`](https://github.com/kristof-mattei/docker-dns-rs/commit/0a2117fe6ec56646241ed3ac269d1ca757ab3aba))
- Sort tags by creation time by [Kristof Mattei](https://github.com/kristof-mattei) in [#1828](https://github.com/kristof-mattei/docker-dns-rs/pull/1828) ([`39ce04b`](https://github.com/kristof-mattei/docker-dns-rs/commit/39ce04bd2b02ef17d869c2828bf3e641854a25b1))
- Increase ttl by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`6b7480c`](https://github.com/kristof-mattei/docker-dns-rs/commit/6b7480cf04ea2ab379aa0a3831cd9d0c4c493d29))
- Remove double space by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`e2b0a9f`](https://github.com/kristof-mattei/docker-dns-rs/commit/e2b0a9f5ef01fbc390e910d3bc331a47f30999e3))
- Naming by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`84ed7bd`](https://github.com/kristof-mattei/docker-dns-rs/commit/84ed7bdceead40e553747480b9ffffbe49302ddd))
- Match is authoritive. No fall-through by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`56504b5`](https://github.com/kristof-mattei/docker-dns-rs/commit/56504b563ab662d0fd926d16741217baeffe2726))
- Reword by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`254cba9`](https://github.com/kristof-mattei/docker-dns-rs/commit/254cba90120f015e88bade9ec5f0df79d4efcdcb))
- Store records as hash to detect duplicates by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`4ff2453`](https://github.com/kristof-mattei/docker-dns-rs/commit/4ff245314c82d0698d378197b10072ed163101da))
- Address clippy warning by [Kristof Mattei](https://github.com/kristof-mattei) in [#1829](https://github.com/kristof-mattei/docker-dns-rs/pull/1829) ([`4de4856`](https://github.com/kristof-mattei/docker-dns-rs/commit/4de4856a1b92943c9856035a20fcba73b9bb08ba))
## [0.8.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.8.1..v0.8.2) - 2026-04-01

### 🐛 Bug Fixes

- Allow recover from failed publish by [Kristof Mattei](https://github.com/kristof-mattei) in [#1823](https://github.com/kristof-mattei/docker-dns-rs/pull/1823) ([`4a6232d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4a6232df706f61d1ea6bd7e74262ed468bf8d2aa))
- Docker none network has a `null` config by [Kristof Mattei](https://github.com/kristof-mattei) in [#1824](https://github.com/kristof-mattei/docker-dns-rs/pull/1824) ([`a2a7334`](https://github.com/kristof-mattei/docker-dns-rs/commit/a2a7334a03aa4062183890507df9cc00e6605c91))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.8.2 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1825](https://github.com/kristof-mattei/docker-dns-rs/pull/1825) ([`8714e09`](https://github.com/kristof-mattei/docker-dns-rs/commit/8714e0974bd79e2d126ae927439a7b1ca9f3ef79))
- Render username link by [Kristof Mattei](https://github.com/kristof-mattei) in [#1823](https://github.com/kristof-mattei/docker-dns-rs/pull/1823) ([`19debe7`](https://github.com/kristof-mattei/docker-dns-rs/commit/19debe713ec00dc8f6534a65bab8f1f9ef5dccec))
## [0.8.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.8.0..v0.8.1) - 2026-03-31

### 🐛 Bug Fixes

- *(deps)* Update rust crate hyper to 1.9.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1819](https://github.com/kristof-mattei/docker-dns-rs/pull/1819) ([`5447109`](https://github.com/kristof-mattei/docker-dns-rs/commit/544710907901c3852cb053db9960a3ecf3ad43c9))
- Properly handle ip6.arpa. and in-addr.arpa. by [Kristof Mattei](https://github.com/kristof-mattei) in [#1817](https://github.com/kristof-mattei/docker-dns-rs/pull/1817) ([`8236262`](https://github.com/kristof-mattei/docker-dns-rs/commit/8236262dcda97e72dc8258445eefc9f41e696086))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.8.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1822](https://github.com/kristof-mattei/docker-dns-rs/pull/1822) ([`d43846d`](https://github.com/kristof-mattei/docker-dns-rs/commit/d43846d4f79ca1988f459a188d07b59cce413e32))
- Foundational code for listing and inspecting networks by [Kristof Mattei](https://github.com/kristof-mattei) in [#1820](https://github.com/kristof-mattei/docker-dns-rs/pull/1820) ([`80e7383`](https://github.com/kristof-mattei/docker-dns-rs/commit/80e738390aa8288fe52b7069b6db6bb63c384268))
- Add foundational code to parse subnets into zones by [Kristof Mattei](https://github.com/kristof-mattei) in [#1821](https://github.com/kristof-mattei/docker-dns-rs/pull/1821) ([`133c791`](https://github.com/kristof-mattei/docker-dns-rs/commit/133c791581f393d3d615c7d008911a005738bf5b))
## [0.8.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.7.2..v0.8.0) - 2026-03-30

### 🚀 Features

- Support for IPv6 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1811](https://github.com/kristof-mattei/docker-dns-rs/pull/1811) ([`10ea8c6`](https://github.com/kristof-mattei/docker-dns-rs/commit/10ea8c63fccd51ed5117e97217dd2d43a629954a))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.8.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1816](https://github.com/kristof-mattei/docker-dns-rs/pull/1816) ([`b33074b`](https://github.com/kristof-mattei/docker-dns-rs/commit/b33074bdf5caa44499bdedbc93271875cccf150c))
- Add network name in logs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1812](https://github.com/kristof-mattei/docker-dns-rs/pull/1812) ([`d31f6b9`](https://github.com/kristof-mattei/docker-dns-rs/commit/d31f6b9a968f6802f0c1f319eda1cc4d2d91c981))
- Prepare doesn't need the cache & toolchain by [Kristof Mattei](https://github.com/kristof-mattei) in [#1815](https://github.com/kristof-mattei/docker-dns-rs/pull/1815) ([`a255daf`](https://github.com/kristof-mattei/docker-dns-rs/commit/a255daf9066d8a79c834e73fee97a89c7d32b1a2))
- Tests for ipv4/ipv6 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1814](https://github.com/kristof-mattei/docker-dns-rs/pull/1814) ([`12cbea8`](https://github.com/kristof-mattei/docker-dns-rs/commit/12cbea8bdaa939b6692599b07e2e636696e2d121))
## [0.7.2](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.7.1..v0.7.2) - 2026-03-30

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.7.2 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1810](https://github.com/kristof-mattei/docker-dns-rs/pull/1810) ([`10b55c7`](https://github.com/kristof-mattei/docker-dns-rs/commit/10b55c7ae3f659e46d579ca932d9eca5fae2aa1e))
- Update oldname / name parsing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1805](https://github.com/kristof-mattei/docker-dns-rs/pull/1805) ([`e85c886`](https://github.com/kristof-mattei/docker-dns-rs/commit/e85c886d957577a016429b86de68a9d316302cf8))
- Remove pretty_print_iter by [Kristof Mattei](https://github.com/kristof-mattei) in [#1807](https://github.com/kristof-mattei/docker-dns-rs/pull/1807) ([`1cebc05`](https://github.com/kristof-mattei/docker-dns-rs/commit/1cebc05c87f971e54ba47fa29ba4b3340deb4206))
- Clean up comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#1808](https://github.com/kristof-mattei/docker-dns-rs/pull/1808) ([`841d1f7`](https://github.com/kristof-mattei/docker-dns-rs/commit/841d1f7f41ac6cc307d71195d3b8ab47ed792210))
- Use internal cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1804](https://github.com/kristof-mattei/docker-dns-rs/pull/1804) ([`f10ea74`](https://github.com/kristof-mattei/docker-dns-rs/commit/f10ea746fd2fbe6bf59d88f5235e872e43998d4f))
## [0.7.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.7.0..v0.7.1) - 2026-03-29

### 🐛 Bug Fixes

- Rename and remove now handle a & aaaa by [Kristof Mattei](https://github.com/kristof-mattei) in [#1791](https://github.com/kristof-mattei/docker-dns-rs/pull/1791) ([`9c5aec2`](https://github.com/kristof-mattei/docker-dns-rs/commit/9c5aec2fb5f7356cb08c59ccf76b2c616571e45e))
- Add is infallible, no need for Result by [Kristof Mattei](https://github.com/kristof-mattei) in [#1792](https://github.com/kristof-mattei/docker-dns-rs/pull/1792) ([`77bb17b`](https://github.com/kristof-mattei/docker-dns-rs/commit/77bb17b5e86747cdfab2e0893dba2e4110bba77b))

### ⚙️ Miscellaneous Tasks

- *(build)* Switch to annotations by [Kristof Mattei](https://github.com/kristof-mattei) in [#1800](https://github.com/kristof-mattei/docker-dns-rs/pull/1800) ([`c041c69`](https://github.com/kristof-mattei/docker-dns-rs/commit/c041c6948bd7f7318ad320659d8233d416bcbd6a))
- *(release)* Release v0.7.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1802](https://github.com/kristof-mattei/docker-dns-rs/pull/1802) ([`c584bb1`](https://github.com/kristof-mattei/docker-dns-rs/commit/c584bb1ac2ec21d53fa0474f06199760b39e6d27))
- Remove needless clone by [Kristof Mattei](https://github.com/kristof-mattei) in [#1792](https://github.com/kristof-mattei/docker-dns-rs/pull/1792) ([`064708f`](https://github.com/kristof-mattei/docker-dns-rs/commit/064708fa887f37daca58f5c503a7e4e912f00416))
- Improve log messages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1789](https://github.com/kristof-mattei/docker-dns-rs/pull/1789) ([`39a5427`](https://github.com/kristof-mattei/docker-dns-rs/commit/39a5427e1dbb8a53961460ceb0f4f2dda06ffa1c))
- Add more logging in the failure cases, and when tracing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1795](https://github.com/kristof-mattei/docker-dns-rs/pull/1795) ([`11bba48`](https://github.com/kristof-mattei/docker-dns-rs/commit/11bba48d939216d73143f8571b8f330778952aef))
- Update pretty-print to not allocate strings needlessly by [Kristof Mattei](https://github.com/kristof-mattei) in [#1793](https://github.com/kristof-mattei/docker-dns-rs/pull/1793) ([`766cbe7`](https://github.com/kristof-mattei/docker-dns-rs/commit/766cbe71042ed002f2b6d3d274741206ffbc2c92))
- Use Box<str> by [Kristof Mattei](https://github.com/kristof-mattei) in [#1797](https://github.com/kristof-mattei/docker-dns-rs/pull/1797) ([`608e2f9`](https://github.com/kristof-mattei/docker-dns-rs/commit/608e2f98db1da01bdd52fd81d9aecb6a96e2baeb))
- Convert manifest to index annotations by [Kristof Mattei](https://github.com/kristof-mattei) in [#1800](https://github.com/kristof-mattei/docker-dns-rs/pull/1800) ([`affcb0a`](https://github.com/kristof-mattei/docker-dns-rs/commit/affcb0a26c6f809ad3d355a997a62075ed22b827))
- Don't run machete on push by [Kristof Mattei](https://github.com/kristof-mattei) in [#1800](https://github.com/kristof-mattei/docker-dns-rs/pull/1800) ([`f6bdbd8`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6bdbd887606edbc9ed3a52615afe69de39ed220))
- If no component bumps, bump patch by [Kristof Mattei](https://github.com/kristof-mattei) in [#1800](https://github.com/kristof-mattei/docker-dns-rs/pull/1800) ([`fd4eca7`](https://github.com/kristof-mattei/docker-dns-rs/commit/fd4eca7deceb7d644a16cb69879411090ed9e599))
- Add labels to the image too by [Kristof Mattei](https://github.com/kristof-mattei) in [#1801](https://github.com/kristof-mattei/docker-dns-rs/pull/1801) ([`ba1cd05`](https://github.com/kristof-mattei/docker-dns-rs/commit/ba1cd0507337529bdf19dbd8da2bd78014f79ced))
- Ability to publish to docker hub as well by [Kristof Mattei](https://github.com/kristof-mattei) in [#1801](https://github.com/kristof-mattei/docker-dns-rs/pull/1801) ([`99103ff`](https://github.com/kristof-mattei/docker-dns-rs/commit/99103ffedc5d4a2322609d3ce9f7e11af58bb1cd))
- Clarify name by [Kristof Mattei](https://github.com/kristof-mattei) in [#1801](https://github.com/kristof-mattei/docker-dns-rs/pull/1801) ([`4ea320e`](https://github.com/kristof-mattei/docker-dns-rs/commit/4ea320e830a0c69560e9ebc67fcdcca0f4687605))
## [0.7.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.6.0..v0.7.0) - 2026-03-28

### 🚀 Features

- Initialize with existing containers on startup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1787](https://github.com/kristof-mattei/docker-dns-rs/pull/1787) ([`edd52e4`](https://github.com/kristof-mattei/docker-dns-rs/commit/edd52e4cbd23c1b76e85e836af93d5c2b867dfa4))

### 🐛 Bug Fixes

- Reo cli reading, arg parsing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1785](https://github.com/kristof-mattei/docker-dns-rs/pull/1785) ([`13bc53b`](https://github.com/kristof-mattei/docker-dns-rs/commit/13bc53b8d72d4523498bfd4a2014548c6815cdef))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.7.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1788](https://github.com/kristof-mattei/docker-dns-rs/pull/1788) ([`648217e`](https://github.com/kristof-mattei/docker-dns-rs/commit/648217e593ad05a9d63d01995cbd95e0e24150a1))
## [0.6.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.5.1..v0.6.0) - 2026-03-28

### 🚀 Features

- Remove crane by [Kristof Mattei](https://github.com/kristof-mattei) in [#1713](https://github.com/kristof-mattei/docker-dns-rs/pull/1713) ([`073ba68`](https://github.com/kristof-mattei/docker-dns-rs/commit/073ba68f70d54c2adebaa489958e9527f20b6c9f))

### 🐛 Bug Fixes

- *(deps)* Update rust crate clap to 4.6.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1719](https://github.com/kristof-mattei/docker-dns-rs/pull/1719) ([`d003db5`](https://github.com/kristof-mattei/docker-dns-rs/commit/d003db5c2367f1bea7229c6f06c78945e5da8bb2))
- *(deps)* Update rust crate tracing-subscriber to 0.3.23 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1724](https://github.com/kristof-mattei/docker-dns-rs/pull/1724) ([`528ade7`](https://github.com/kristof-mattei/docker-dns-rs/commit/528ade76d9fb84085c65275e4b5f6b612fb5acbc))
- Use wildcard by [Kristof Mattei](https://github.com/kristof-mattei) in [#1715](https://github.com/kristof-mattei/docker-dns-rs/pull/1715) ([`3cc4efe`](https://github.com/kristof-mattei/docker-dns-rs/commit/3cc4efefaa8d6b3363f8ebbf0c677c82933571bb))
- Embed the calculated version in the image label, not the PR it came from by [Kristof Mattei](https://github.com/kristof-mattei) in [#1723](https://github.com/kristof-mattei/docker-dns-rs/pull/1723) ([`654a96c`](https://github.com/kristof-mattei/docker-dns-rs/commit/654a96c34a4b33e89f2b6eecc443d8097b5cd1c2))
- Use skopeo to copy the image, as buildx wrapped the image in an OCI image index by [Kristof Mattei](https://github.com/kristof-mattei) in [#1762](https://github.com/kristof-mattei/docker-dns-rs/pull/1762) ([`7c179a2`](https://github.com/kristof-mattei/docker-dns-rs/commit/7c179a2ac1aeda46e08cb54383d904aed5dc5c8b))

### ⚙️ Miscellaneous Tasks

- *(ci)* Allow empty by [Kristof Mattei](https://github.com/kristof-mattei) in [#1706](https://github.com/kristof-mattei/docker-dns-rs/pull/1706) ([`e6ce7fb`](https://github.com/kristof-mattei/docker-dns-rs/commit/e6ce7fbb2a3ceb423c1c822dca92049f70f43ea2))
- *(ci)* Comment cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1706](https://github.com/kristof-mattei/docker-dns-rs/pull/1706) ([`4fa99d9`](https://github.com/kristof-mattei/docker-dns-rs/commit/4fa99d9cace57656b0c725fa995cbf85cedd07b4))
- *(release)* Release v0.6.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1784](https://github.com/kristof-mattei/docker-dns-rs/pull/1784) ([`dfb97e4`](https://github.com/kristof-mattei/docker-dns-rs/commit/dfb97e49677b576f4484649644893d325f14e299))
- Clean up ignore by [Kristof Mattei](https://github.com/kristof-mattei) in [#1687](https://github.com/kristof-mattei/docker-dns-rs/pull/1687) ([`404a01e`](https://github.com/kristof-mattei/docker-dns-rs/commit/404a01e12c18e72240ce1f85a49ee6aa8fc9e403))
- Rust 1.94.0 Docker by [Kristof Mattei](https://github.com/kristof-mattei) in [#1696](https://github.com/kristof-mattei/docker-dns-rs/pull/1696) ([`9427eb1`](https://github.com/kristof-mattei/docker-dns-rs/commit/9427eb18b46bf01da1357e3d83312f0846aa42ae))
- Pin sha for Rust image by [Kristof Mattei](https://github.com/kristof-mattei) in [#1696](https://github.com/kristof-mattei/docker-dns-rs/pull/1696) ([`e2986db`](https://github.com/kristof-mattei/docker-dns-rs/commit/e2986db43914999be69f279056fd5be0908f7216))
- Use trixie as dev image by [Kristof Mattei](https://github.com/kristof-mattei) in [#1713](https://github.com/kristof-mattei/docker-dns-rs/pull/1713) ([`caa35f4`](https://github.com/kristof-mattei/docker-dns-rs/commit/caa35f407f67a6bf86e45f83735ec9a5d31df207))
- Devcontainer mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#1713](https://github.com/kristof-mattei/docker-dns-rs/pull/1713) ([`d4a14c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/d4a14c05f92ed61bad93d07ce0ab095b282d0111))
- Skip more when releasing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1714](https://github.com/kristof-mattei/docker-dns-rs/pull/1714) ([`762a3bc`](https://github.com/kristof-mattei/docker-dns-rs/commit/762a3bcfe9b2c625e41b5020939e9bcdb3fb8815))
- Lowercase variables by [Kristof Mattei](https://github.com/kristof-mattei) in [#1723](https://github.com/kristof-mattei/docker-dns-rs/pull/1723) ([`dff26ac`](https://github.com/kristof-mattei/docker-dns-rs/commit/dff26ac37a1826cf3b57c9c848aba1a9de9e5d67))
- Lowercase variables & path hygiene by [Kristof Mattei](https://github.com/kristof-mattei) in [#1723](https://github.com/kristof-mattei/docker-dns-rs/pull/1723) ([`668015d`](https://github.com/kristof-mattei/docker-dns-rs/commit/668015dbabaf3cf2f2480896ed7737e4b8f7490c))
- Disable formatting on push to main, different array syntax by [Kristof Mattei](https://github.com/kristof-mattei) in [#1728](https://github.com/kristof-mattei/docker-dns-rs/pull/1728) ([`c1d61b0`](https://github.com/kristof-mattei/docker-dns-rs/commit/c1d61b06948c3bde697272a21bd27c66d0cb5fd8))
- Use same [] syntax everywhere for yaml by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`a90eeff`](https://github.com/kristof-mattei/docker-dns-rs/commit/a90eefffd10960f09c14efb2200161ef2663f6d2))
- Move / add mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`639f3a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/639f3a50a697763fc25b8e0c4934a16ad8e83cd6))
- Improve caching by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`6841817`](https://github.com/kristof-mattei/docker-dns-rs/commit/6841817ca0e5927b21745c8608c9e2a972ea92fc))
- Test by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`222103f`](https://github.com/kristof-mattei/docker-dns-rs/commit/222103f074c48ae8645cb5ae37c4fed4fcea447d))
- Remove test by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`c73b6d6`](https://github.com/kristof-mattei/docker-dns-rs/commit/c73b6d6d7181b52e65b4e94f37bbde8ddeabac74))
- Not needed by [Kristof Mattei](https://github.com/kristof-mattei) in [#1755](https://github.com/kristof-mattei/docker-dns-rs/pull/1755) ([`e92df85`](https://github.com/kristof-mattei/docker-dns-rs/commit/e92df85de4a37e42e9774e6f983c27ebdf09b3c2))
- Remove suprious newline by [Kristof Mattei](https://github.com/kristof-mattei) in [#1756](https://github.com/kristof-mattei/docker-dns-rs/pull/1756) ([`be7faa7`](https://github.com/kristof-mattei/docker-dns-rs/commit/be7faa7228268d8f0b97fdb7348ac2a552e3c6c6))
- Sort by [Kristof Mattei](https://github.com/kristof-mattei) in [#1759](https://github.com/kristof-mattei/docker-dns-rs/pull/1759) ([`a8b16ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/a8b16abc3b307557d1728ff6a5d6f8f217498382))
- Move build cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1760](https://github.com/kristof-mattei/docker-dns-rs/pull/1760) ([`0ab1328`](https://github.com/kristof-mattei/docker-dns-rs/commit/0ab1328687c12bf15ae3e21bb031a2d38632c4c8))
- Rename by [Kristof Mattei](https://github.com/kristof-mattei) in [#1761](https://github.com/kristof-mattei/docker-dns-rs/pull/1761) ([`6544b67`](https://github.com/kristof-mattei/docker-dns-rs/commit/6544b67f89b757a1a86986291fd1efef42f07445))
- Stop skopeo from trying to infer type by [Kristof Mattei](https://github.com/kristof-mattei) in [#1765](https://github.com/kristof-mattei/docker-dns-rs/pull/1765) ([`66ca282`](https://github.com/kristof-mattei/docker-dns-rs/commit/66ca282f0a4adcd2a4ee63f8ad69c9c822ac88ac))
- Ensure we copy all layers by [Kristof Mattei](https://github.com/kristof-mattei) in [#1765](https://github.com/kristof-mattei/docker-dns-rs/pull/1765) ([`6428eb8`](https://github.com/kristof-mattei/docker-dns-rs/commit/6428eb84930a25d7c8d4fda31d0f32dc4ad55f9f))
- Also run build & spellcheck once merged, this warms up the cache for subsequent builds by [Kristof Mattei](https://github.com/kristof-mattei) in [#1778](https://github.com/kristof-mattei/docker-dns-rs/pull/1778) ([`e6db1ca`](https://github.com/kristof-mattei/docker-dns-rs/commit/e6db1ca9fa9b6353c81e9c3870a31fdde32303ce))
- Speed up spellcheck compilation with sccache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1778](https://github.com/kristof-mattei/docker-dns-rs/pull/1778) ([`5e53dcd`](https://github.com/kristof-mattei/docker-dns-rs/commit/5e53dcd877309fafb5cf123c5a39697ccd2f47d7))
- Enable sccache for spellcheck by [Kristof Mattei](https://github.com/kristof-mattei) in [#1778](https://github.com/kristof-mattei/docker-dns-rs/pull/1778) ([`d99fa01`](https://github.com/kristof-mattei/docker-dns-rs/commit/d99fa01ce7d28befefea7882be13557a9d9ffc24))
- Remove cache cargo for spellcheck, as it doesn't do anything by [Kristof Mattei](https://github.com/kristof-mattei) in [#1778](https://github.com/kristof-mattei/docker-dns-rs/pull/1778) ([`565017e`](https://github.com/kristof-mattei/docker-dns-rs/commit/565017e04b68ad7de0efad32f98ba111041d773a))
- Use a spellcheck fork for quicker installation by [Kristof Mattei](https://github.com/kristof-mattei) in [#1779](https://github.com/kristof-mattei/docker-dns-rs/pull/1779) ([`93bfd69`](https://github.com/kristof-mattei/docker-dns-rs/commit/93bfd695bd0a871fbdb10a269b4d266194303729))
- No need to do spellcheck on push anymore, as we use pre-built binaries by [Kristof Mattei](https://github.com/kristof-mattei) in [#1779](https://github.com/kristof-mattei/docker-dns-rs/pull/1779) ([`afa2005`](https://github.com/kristof-mattei/docker-dns-rs/commit/afa2005227a8ac9fb078efe5abf6f9cad8f52c37))
- Rename variable by [Kristof Mattei](https://github.com/kristof-mattei) in [#1780](https://github.com/kristof-mattei/docker-dns-rs/pull/1780) ([`6df48ae`](https://github.com/kristof-mattei/docker-dns-rs/commit/6df48aec948a406fecd5c0dfbf285623279d4a3f))
- Fix container build not having tokio_unstable by [Kristof Mattei](https://github.com/kristof-mattei) in [#1781](https://github.com/kristof-mattei/docker-dns-rs/pull/1781) ([`35b8add`](https://github.com/kristof-mattei/docker-dns-rs/commit/35b8add80ab0512853c2dc9fe8b6dc15142d0b10))
## [0.5.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.5.0..v0.5.1) - 2026-03-03

### 🚀 Features

- Prerelease types by [Kristof Mattei](https://github.com/kristof-mattei) in [#1633](https://github.com/kristof-mattei/docker-dns-rs/pull/1633) ([`c27ba7c`](https://github.com/kristof-mattei/docker-dns-rs/commit/c27ba7c358bec30b3332520cd8aca88b73dafebf))

### 🐛 Bug Fixes

- *(deps)* Update rust crate clap to 4.5.60 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1636](https://github.com/kristof-mattei/docker-dns-rs/pull/1636) ([`ead4aa7`](https://github.com/kristof-mattei/docker-dns-rs/commit/ead4aa73b59cc9b9d39775d92fcee94cb9763649))
- *(deps)* Update rust crate tokio to 1.50.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1677](https://github.com/kristof-mattei/docker-dns-rs/pull/1677) ([`f78418e`](https://github.com/kristof-mattei/docker-dns-rs/commit/f78418ef3074d285a37b681698983e80f5aa6e38))
- Truncate changelog when too long by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`d06dc1c`](https://github.com/kristof-mattei/docker-dns-rs/commit/d06dc1c8f9e10be96f3bf88aca729b2886c5ca31))
- Also truncate the release notes in the release by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`5c05c13`](https://github.com/kristof-mattei/docker-dns-rs/commit/5c05c13dfee4524b931f1879804cdff9e80c6a33))
- Long form options by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`55c52d6`](https://github.com/kristof-mattei/docker-dns-rs/commit/55c52d64284913d31a02cbc831c82b0b94465176))
- Truncation on total size, not characters per line by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`62df253`](https://github.com/kristof-mattei/docker-dns-rs/commit/62df253e9217379e282005a81983159343359b1e))
- Add , for readability by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`910b62f`](https://github.com/kristof-mattei/docker-dns-rs/commit/910b62fbdf9c3ba6895f9d2945d3be90f33fb9c3))
- Ensure pre-release and release tags on containers are emitted with the 'v' prefix by [Kristof Mattei](https://github.com/kristof-mattei) in [#1644](https://github.com/kristof-mattei/docker-dns-rs/pull/1644) ([`6edac00`](https://github.com/kristof-mattei/docker-dns-rs/commit/6edac007d710b502d0db3c6e95a644eaf6a2044a))
- Skip spellcheck on release/ branches by [Kristof Mattei](https://github.com/kristof-mattei) in [#1644](https://github.com/kristof-mattei/docker-dns-rs/pull/1644) ([`736f013`](https://github.com/kristof-mattei/docker-dns-rs/commit/736f01396b30052e9f01927fd93f321f49ffeb8a))
- Don't render commit id if it doesn't exist yet by [Kristof Mattei](https://github.com/kristof-mattei) in [#1679](https://github.com/kristof-mattei/docker-dns-rs/pull/1679) ([`3528d32`](https://github.com/kristof-mattei/docker-dns-rs/commit/3528d32c7ccb599a9611741fb36736298b36ffde))
- Disable pre-release by [Kristof Mattei](https://github.com/kristof-mattei) in [#1679](https://github.com/kristof-mattei/docker-dns-rs/pull/1679) ([`79d7dd0`](https://github.com/kristof-mattei/docker-dns-rs/commit/79d7dd0d0b7dea0e7e5fa1a737e845dea6caa14a))
- Set default to `none` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1679](https://github.com/kristof-mattei/docker-dns-rs/pull/1679) ([`8f01df9`](https://github.com/kristof-mattei/docker-dns-rs/commit/8f01df921bd091f5230f2721a078de8981ee8265))
- Fix trailing spaces by [Kristof Mattei](https://github.com/kristof-mattei) in [#1680](https://github.com/kristof-mattei/docker-dns-rs/pull/1680) ([`9341634`](https://github.com/kristof-mattei/docker-dns-rs/commit/934163416392000dddfdea80a3cdb1e7156acb47))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.5.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1681](https://github.com/kristof-mattei/docker-dns-rs/pull/1681) ([`21357c5`](https://github.com/kristof-mattei/docker-dns-rs/commit/21357c5543a6d7564815d00f7c75c9f8b1478a95))
- Remove colon by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`635bd83`](https://github.com/kristof-mattei/docker-dns-rs/commit/635bd8386a4c2e47f7cace63f54341234c80218f))
- Decrease verbosity by [Kristof Mattei](https://github.com/kristof-mattei) in [#1643](https://github.com/kristof-mattei/docker-dns-rs/pull/1643) ([`64c0473`](https://github.com/kristof-mattei/docker-dns-rs/commit/64c04739ca3f7bb5711c2adc38a690f6413f48e7))
- `attest-build-provenance` is deprecated by [Kristof Mattei](https://github.com/kristof-mattei) in [#1661](https://github.com/kristof-mattei/docker-dns-rs/pull/1661) ([`26fa46a`](https://github.com/kristof-mattei/docker-dns-rs/commit/26fa46a6ed449dddd256e1817aa81300cd374346))
- Typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#1672](https://github.com/kristof-mattei/docker-dns-rs/pull/1672) ([`59e98b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/59e98b7382ca6c0a220af8fdbe468ef70b21128c))
## [0.5.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.5.0-rc.1..v0.5.0) - 2026-02-18

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.5.0 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1631](https://github.com/kristof-mattei/docker-dns-rs/pull/1631) ([`1dffaab`](https://github.com/kristof-mattei/docker-dns-rs/commit/1dffaabf41b225418e43ec2185ba14aa87b6ac63))
## [0.5.0-rc.1](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.4.0..v0.5.0-rc.1) - 2026-02-18

### 🚀 Features

- Use `CARGO_TARGET_DIR` to separate caches by [Kristof Mattei](https://github.com/kristof-mattei) in [#1594](https://github.com/kristof-mattei/docker-dns-rs/pull/1594) ([`d6a7766`](https://github.com/kristof-mattei/docker-dns-rs/commit/d6a776643631728c2ca8e02fd87eaf46328f6d45))
- Use PRs to control releases by [Kristof Mattei](https://github.com/kristof-mattei) in [#1616](https://github.com/kristof-mattei/docker-dns-rs/pull/1616) ([`6025b82`](https://github.com/kristof-mattei/docker-dns-rs/commit/6025b8250b0e659104ea0a86a46bc48ba025cb15))
- Add username & PR by [Kristof Mattei](https://github.com/kristof-mattei) in [#1628](https://github.com/kristof-mattei/docker-dns-rs/pull/1628) ([`e20ac88`](https://github.com/kristof-mattei/docker-dns-rs/commit/e20ac88c0fa5c191e6f82a3e292060074a7acbb6))

### 🐛 Bug Fixes

- *(deps)* Update rust crate clap to 4.5.59 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1622](https://github.com/kristof-mattei/docker-dns-rs/pull/1622) ([`79c082d`](https://github.com/kristof-mattei/docker-dns-rs/commit/79c082d1167e190bfd7b6a7e076d4da89d9678cf))
- Don't delete images referenced by multiplatform images by [Kristof Mattei](https://github.com/kristof-mattei) ([`ba51fd7`](https://github.com/kristof-mattei/docker-dns-rs/commit/ba51fd7fe5d1ed1a08917d219e96bddd18c046a2))
- Botched merge by [Kristof Mattei](https://github.com/kristof-mattei) in [#1592](https://github.com/kristof-mattei/docker-dns-rs/pull/1592) ([`cc60492`](https://github.com/kristof-mattei/docker-dns-rs/commit/cc60492c9966f4d63c1ecf04b2c7f8450fa93336))
- Use frozen by [Kristof Mattei](https://github.com/kristof-mattei) in [#1594](https://github.com/kristof-mattei/docker-dns-rs/pull/1594) ([`b83181e`](https://github.com/kristof-mattei/docker-dns-rs/commit/b83181e3a58ca79f8ffd24d1de3361d4325b27e9))
- Quotes & reorder by [Kristof Mattei](https://github.com/kristof-mattei) in [#1594](https://github.com/kristof-mattei/docker-dns-rs/pull/1594) ([`4d3399d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4d3399dfbaec8bcf300acca43fdd72e9ad27dbd8))
- Name by [Kristof Mattei](https://github.com/kristof-mattei) in [#1596](https://github.com/kristof-mattei/docker-dns-rs/pull/1596) ([`dc479a1`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc479a1ba61a84416c7e6c31c6ff297b474c9f68))
- Copy into cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1596](https://github.com/kristof-mattei/docker-dns-rs/pull/1596) ([`3de174a`](https://github.com/kristof-mattei/docker-dns-rs/commit/3de174a45d3275b82def24db1eecc8d2d36ac52a))
- The subsequent rust builds need to come from the warmed up cache, and nothing else by [Kristof Mattei](https://github.com/kristof-mattei) in [#1596](https://github.com/kristof-mattei/docker-dns-rs/pull/1596) ([`2236525`](https://github.com/kristof-mattei/docker-dns-rs/commit/2236525cd347dfd60455884374e0781256aab014))
- More caches by [Kristof Mattei](https://github.com/kristof-mattei) in [#1596](https://github.com/kristof-mattei/docker-dns-rs/pull/1596) ([`df84e19`](https://github.com/kristof-mattei/docker-dns-rs/commit/df84e1901142303569f4360152934c207ea90bfc))
- Ensure the build fails when the detect changes task fails by [Kristof Mattei](https://github.com/kristof-mattei) in [#1603](https://github.com/kristof-mattei/docker-dns-rs/pull/1603) ([`6a6d4c9`](https://github.com/kristof-mattei/docker-dns-rs/commit/6a6d4c959d983c819c2d75037b57e70da3ac6c7f))
- Also depend on calculate-version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1603](https://github.com/kristof-mattei/docker-dns-rs/pull/1603) ([`1e633b6`](https://github.com/kristof-mattei/docker-dns-rs/commit/1e633b6795d6f4f5ce99d6de5c146151ddaf9d63))
- Add `env_vars`, set name by [Kristof Mattei](https://github.com/kristof-mattei) in [#1603](https://github.com/kristof-mattei/docker-dns-rs/pull/1603) ([`712dfd2`](https://github.com/kristof-mattei/docker-dns-rs/commit/712dfd2bbc1b0d0c9ffd613a6a9174e05b590c46))
- Disable flags when not needed by [Kristof Mattei](https://github.com/kristof-mattei) in [#1603](https://github.com/kristof-mattei/docker-dns-rs/pull/1603) ([`6d2faf0`](https://github.com/kristof-mattei/docker-dns-rs/commit/6d2faf0a5ce7dddc927dcf37d26b1935e6e8e297))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#1603](https://github.com/kristof-mattei/docker-dns-rs/pull/1603) ([`62ee9cf`](https://github.com/kristof-mattei/docker-dns-rs/commit/62ee9cf47b5b4754efa0bf6b6fca92c0e6b5ca9f))
- Remove semgrep, it's useless by [Kristof Mattei](https://github.com/kristof-mattei) in [#1610](https://github.com/kristof-mattei/docker-dns-rs/pull/1610) ([`ab83edc`](https://github.com/kristof-mattei/docker-dns-rs/commit/ab83edcd3f5b0ed0aaa87a74c863ca4f45bfb2cc))
- Versions have v-prefix by [Kristof Mattei](https://github.com/kristof-mattei) in [#1616](https://github.com/kristof-mattei/docker-dns-rs/pull/1616) ([`75f32fe`](https://github.com/kristof-mattei/docker-dns-rs/commit/75f32fef1fc511587187c93475915de1266351a4))
- Prevent injection by [Kristof Mattei](https://github.com/kristof-mattei) in [#1616](https://github.com/kristof-mattei/docker-dns-rs/pull/1616) ([`59671e9`](https://github.com/kristof-mattei/docker-dns-rs/commit/59671e96be74e797298077dca7e0f43c170b4174))
- Exclude more, fix path, output by [Kristof Mattei](https://github.com/kristof-mattei) in [#1619](https://github.com/kristof-mattei/docker-dns-rs/pull/1619) ([`960f0b9`](https://github.com/kristof-mattei/docker-dns-rs/commit/960f0b9c1cdd36cba6821a5a23fe3f9b849866e9))
- Spacing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1619](https://github.com/kristof-mattei/docker-dns-rs/pull/1619) ([`b9e5c3c`](https://github.com/kristof-mattei/docker-dns-rs/commit/b9e5c3cf40a3abca5eee0d36ee1c0eeb74041ab6))
- Added comments by [Kristof Mattei](https://github.com/kristof-mattei) in [#1620](https://github.com/kristof-mattei/docker-dns-rs/pull/1620) ([`a967b76`](https://github.com/kristof-mattei/docker-dns-rs/commit/a967b76d0648c9348938d08b5eb85f6eb78e8183))
- Temp file by [Kristof Mattei](https://github.com/kristof-mattei) in [#1625](https://github.com/kristof-mattei/docker-dns-rs/pull/1625) ([`98d9e13`](https://github.com/kristof-mattei/docker-dns-rs/commit/98d9e1349616df02e11404b6501bd5844253eec2))
- Delete test-release.yml workflow by [Kristof Mattei](https://github.com/kristof-mattei) in [#1625](https://github.com/kristof-mattei/docker-dns-rs/pull/1625) ([`5473330`](https://github.com/kristof-mattei/docker-dns-rs/commit/5473330ead5d036a76efea837e0e5b56ef40173f))
- Backticks by [Kristof Mattei](https://github.com/kristof-mattei) in [#1628](https://github.com/kristof-mattei/docker-dns-rs/pull/1628) ([`fbe5412`](https://github.com/kristof-mattei/docker-dns-rs/commit/fbe5412a6da2f25cb5d06320d8b16ffa65b7bbcd))
- Push with token that can trigger workflows, otherwise force pushes don't trigger the PR by [Kristof Mattei](https://github.com/kristof-mattei) in [#1629](https://github.com/kristof-mattei/docker-dns-rs/pull/1629) ([`2384e4e`](https://github.com/kristof-mattei/docker-dns-rs/commit/2384e4e356e2f516f343409b5a311fb9a4b7cd08))
- Remove `-` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1629](https://github.com/kristof-mattei/docker-dns-rs/pull/1629) ([`b8df04c`](https://github.com/kristof-mattei/docker-dns-rs/commit/b8df04cf2d1f4f1abe9f8c670882cdbf4837f1d6))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v0.5.0-rc.1 by [github\-actions\[bot\]](https://github.com/github-actions[bot]) in [#1626](https://github.com/kristof-mattei/docker-dns-rs/pull/1626) ([`5a7bae9`](https://github.com/kristof-mattei/docker-dns-rs/commit/5a7bae92a126db1daac923e335da094bdbd48538))
- Bump packages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1596](https://github.com/kristof-mattei/docker-dns-rs/pull/1596) ([`a140b6d`](https://github.com/kristof-mattei/docker-dns-rs/commit/a140b6def975c1696cb36fa6c3f41ef0ac2b5fe9))
## [0.4.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.3.0..v0.4.0) - 2026-02-09

### 🚀 Features

- *(ci)* Multi level by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`eb36e7a`](https://github.com/kristof-mattei/docker-dns-rs/commit/eb36e7acf6ab747376cddd1d67e917262d6627dd))
- Use target cpu for optimal builds by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`0cf1732`](https://github.com/kristof-mattei/docker-dns-rs/commit/0cf17329e505ee5fd266a1777147321d6618a3ec))
- Mimalloc by [Kristof Mattei](https://github.com/kristof-mattei) in [#1304](https://github.com/kristof-mattei/docker-dns-rs/pull/1304) ([`20ef31e`](https://github.com/kristof-mattei/docker-dns-rs/commit/20ef31e5fb4015f96f1df19c7107c10ed2afcf69))
- Buildscript to embed targetted platform by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`40464d9`](https://github.com/kristof-mattei/docker-dns-rs/commit/40464d910ef834a24b9e16f1007b742fbc496595))
- Make clippy more strict by [Kristof Mattei](https://github.com/kristof-mattei) in [#1409](https://github.com/kristof-mattei/docker-dns-rs/pull/1409) ([`17f9b68`](https://github.com/kristof-mattei/docker-dns-rs/commit/17f9b68bafb0b8b550fac341f8a429e8480cdf69))
- Remove cargo-get, use cargo metadata by [Kristof Mattei](https://github.com/kristof-mattei) in [#1424](https://github.com/kristof-mattei/docker-dns-rs/pull/1424) ([`5c3ba9b`](https://github.com/kristof-mattei/docker-dns-rs/commit/5c3ba9b2d608d3bf1917c0a61f8e3e00c3645b53))
- Add spell-checking by [Kristof Mattei](https://github.com/kristof-mattei) in [#1466](https://github.com/kristof-mattei/docker-dns-rs/pull/1466) ([`aafed8a`](https://github.com/kristof-mattei/docker-dns-rs/commit/aafed8a7e54b88066c1c5feb66b2b003873ecd1c))
- Clippy 1.93 lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#1521](https://github.com/kristof-mattei/docker-dns-rs/pull/1521) ([`f13cef9`](https://github.com/kristof-mattei/docker-dns-rs/commit/f13cef988195cc51a3fc02715bca40f5a117cdf1))
- Move to crates by [Kristof Mattei](https://github.com/kristof-mattei) in [#1567](https://github.com/kristof-mattei/docker-dns-rs/pull/1567) ([`51ff0f0`](https://github.com/kristof-mattei/docker-dns-rs/commit/51ff0f0005f659b594dca4a7e007e7b11e00dc9a))
- Modernize build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1582](https://github.com/kristof-mattei/docker-dns-rs/pull/1582) ([`80a409e`](https://github.com/kristof-mattei/docker-dns-rs/commit/80a409e515740565941b92c6694d7ef4470f6ba9))

### 🐛 Bug Fixes

- *(ci)* Only pre-build cargo-edit when we actually build a container by [Kristof Mattei](https://github.com/kristof-mattei) in [#1258](https://github.com/kristof-mattei/docker-dns-rs/pull/1258) ([`9bfd2a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/9bfd2a517d7b9a9081211c94e124de3ddcf19fc3))
- *(ci)* Surpress "warning: be sure to add `/output/bin` to your PATH to be able to run the installed binaries" by [Kristof Mattei](https://github.com/kristof-mattei) in [#1259](https://github.com/kristof-mattei/docker-dns-rs/pull/1259) ([`77f6810`](https://github.com/kristof-mattei/docker-dns-rs/commit/77f681080fb7d2b399ba3944c63db8d1bbfaa169))
- *(ci)* Use --list-different to actually list the files different by [Kristof Mattei](https://github.com/kristof-mattei) in [#1261](https://github.com/kristof-mattei/docker-dns-rs/pull/1261) ([`37e5d53`](https://github.com/kristof-mattei/docker-dns-rs/commit/37e5d53fe82cf449cc43fed4a8ff33bd1e7635b4))
- *(deps)* Update rust crate serde to 1.0.228 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1243](https://github.com/kristof-mattei/docker-dns-rs/pull/1243) ([`3752e8f`](https://github.com/kristof-mattei/docker-dns-rs/commit/3752e8f85214b39f05096c04668d384f76d2658f))
- *(deps)* Update rust crate console-subscriber to 0.5.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1311](https://github.com/kristof-mattei/docker-dns-rs/pull/1311) ([`7ef1a50`](https://github.com/kristof-mattei/docker-dns-rs/commit/7ef1a50348b3f3deb84c0ef1dabb91016e6c29a3))
- *(deps)* Update rust crate hyper to 1.8.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1349](https://github.com/kristof-mattei/docker-dns-rs/pull/1349) ([`9719220`](https://github.com/kristof-mattei/docker-dns-rs/commit/971922035e3a1249c8a3ee6639f003b10596ba4e))
- *(deps)* Update rust crate http to 1.4.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1375](https://github.com/kristof-mattei/docker-dns-rs/pull/1375) ([`9d759cf`](https://github.com/kristof-mattei/docker-dns-rs/commit/9d759cf5d4a44c542200a7028827694356f7ba8a))
- *(deps)* Update tokio-tracing monorepo by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1388](https://github.com/kristof-mattei/docker-dns-rs/pull/1388) ([`68a5a3a`](https://github.com/kristof-mattei/docker-dns-rs/commit/68a5a3acb1fc1459a2cd4f7b941beac72cbb0b9a))
- *(deps)* Update rust crate tracing to 0.1.44 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1442](https://github.com/kristof-mattei/docker-dns-rs/pull/1442) ([`297d50f`](https://github.com/kristof-mattei/docker-dns-rs/commit/297d50f00abfcd04b23e2b6151cb263173785cd9))
- *(deps)* Update rust crate tokio to 1.49.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1463](https://github.com/kristof-mattei/docker-dns-rs/pull/1463) ([`3b8b17b`](https://github.com/kristof-mattei/docker-dns-rs/commit/3b8b17b23c6f45db05bcc1438642bf5333df8929))
- *(deps)* Update rust crate tokio-util to 0.7.18 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1465](https://github.com/kristof-mattei/docker-dns-rs/pull/1465) ([`e58b64f`](https://github.com/kristof-mattei/docker-dns-rs/commit/e58b64f7a91fcab8b3e27ecaa5aed35858aabaea))
- *(deps)* Update rust crate serde_json to 1.0.149 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1474](https://github.com/kristof-mattei/docker-dns-rs/pull/1474) ([`982dfcc`](https://github.com/kristof-mattei/docker-dns-rs/commit/982dfccaaf0d1a3f91431151184f3d011a6df529))
- *(deps)* Update rust crate hyper-util to 0.1.20 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1555](https://github.com/kristof-mattei/docker-dns-rs/pull/1555) ([`669c7ad`](https://github.com/kristof-mattei/docker-dns-rs/commit/669c7ad609c674272b5f7f815fb6f020c491da72))
- *(deps)* Update rust crate regex to 1.12.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1558](https://github.com/kristof-mattei/docker-dns-rs/pull/1558) ([`9472c55`](https://github.com/kristof-mattei/docker-dns-rs/commit/9472c55ad75c5b25dba1c5a7f31242cf5c39d552))
- *(deps)* Update rust crate clap to 4.5.57 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1559](https://github.com/kristof-mattei/docker-dns-rs/pull/1559) ([`0797503`](https://github.com/kristof-mattei/docker-dns-rs/commit/07975035a53f66accc779b35fafa3d6f35e3a32c))
- Breaking doesn't make us go from 0->1 by default by [Kristof Mattei](https://github.com/kristof-mattei) in [#1230](https://github.com/kristof-mattei/docker-dns-rs/pull/1230) ([`b6c3182`](https://github.com/kristof-mattei/docker-dns-rs/commit/b6c3182ca96730a0d6adb3cea886d4dabc39b8d4))
- Bump packages, fixes #1239 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1240](https://github.com/kristof-mattei/docker-dns-rs/pull/1240) ([`92df988`](https://github.com/kristof-mattei/docker-dns-rs/commit/92df988cb6ee1c3ece4b5080799b1e6e069a4818))
- Cleanup script by [Kristof Mattei](https://github.com/kristof-mattei) in [#1245](https://github.com/kristof-mattei/docker-dns-rs/pull/1245) ([`9b6dc8b`](https://github.com/kristof-mattei/docker-dns-rs/commit/9b6dc8bf460824cb8510719e191a5d5cb03b9f93))
- Removed erroneous space, added name by [Kristof Mattei](https://github.com/kristof-mattei) in [#1245](https://github.com/kristof-mattei/docker-dns-rs/pull/1245) ([`fbed64f`](https://github.com/kristof-mattei/docker-dns-rs/commit/fbed64f4e620ab45862d7ed38b1b8cc5477662eb))
- Clean up build-cache as well, and run every day by [Kristof Mattei](https://github.com/kristof-mattei) in [#1246](https://github.com/kristof-mattei/docker-dns-rs/pull/1246) ([`1d6a0a4`](https://github.com/kristof-mattei/docker-dns-rs/commit/1d6a0a4181be25b94c08af55da3d69f4c4846e69))
- Also delete from build cache if expired (right now 30 days) by [Kristof Mattei](https://github.com/kristof-mattei) in [#1247](https://github.com/kristof-mattei/docker-dns-rs/pull/1247) ([`70b2624`](https://github.com/kristof-mattei/docker-dns-rs/commit/70b2624ed0eae2e920c0a0733faa8b4531c85557))
- Full version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1300](https://github.com/kristof-mattei/docker-dns-rs/pull/1300) ([`95902e1`](https://github.com/kristof-mattei/docker-dns-rs/commit/95902e1100aca1c5fc03d4c4b73e4fb6d12d7751))
- Regenerate launch.json by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`401c374`](https://github.com/kristof-mattei/docker-dns-rs/commit/401c374aacc2a2d46c65dad30537dace5f8f5849))
- String_to_string is deprecated and fails in 1.91.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`ebfba18`](https://github.com/kristof-mattei/docker-dns-rs/commit/ebfba184701e819f7b0700d0e86b55c06f20c55c))
- Regenerate launch.json by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`bf8b4b3`](https://github.com/kristof-mattei/docker-dns-rs/commit/bf8b4b3d753ab0690b1670efa31370df4e837f94))
- Update build_env by [Kristof Mattei](https://github.com/kristof-mattei) in [#1313](https://github.com/kristof-mattei/docker-dns-rs/pull/1313) ([`75149fe`](https://github.com/kristof-mattei/docker-dns-rs/commit/75149fea98ba64e5679877bf4669c25ebdfac96a))
- Limit amount of concurrent builds to reduce pressure by [Kristof Mattei](https://github.com/kristof-mattei) in [#1329](https://github.com/kristof-mattei/docker-dns-rs/pull/1329) ([`8f67f94`](https://github.com/kristof-mattei/docker-dns-rs/commit/8f67f94909e191e8ba75a2d21f8d415d779ef5a5))
- Retry final docker push by [Kristof Mattei](https://github.com/kristof-mattei) in [#1331](https://github.com/kristof-mattei/docker-dns-rs/pull/1331) ([`c49e870`](https://github.com/kristof-mattei/docker-dns-rs/commit/c49e870692a536f7f261fb47ef14b1921aac16ab))
- More timeout defense by [Kristof Mattei](https://github.com/kristof-mattei) in [#1337](https://github.com/kristof-mattei/docker-dns-rs/pull/1337) ([`06820af`](https://github.com/kristof-mattei/docker-dns-rs/commit/06820afdccce9bdc8cac5aa8e1c7e6178f647f43))
- Disable collapsible-if lint, it decreases legibility by [Kristof Mattei](https://github.com/kristof-mattei) in [#1340](https://github.com/kristof-mattei/docker-dns-rs/pull/1340) ([`2274bcd`](https://github.com/kristof-mattei/docker-dns-rs/commit/2274bcd883877479f663fe526ed3732d91ad606e))
- Move the attestation to a separate job for easier retries by [Kristof Mattei](https://github.com/kristof-mattei) in [#1347](https://github.com/kristof-mattei/docker-dns-rs/pull/1347) ([`11bb234`](https://github.com/kristof-mattei/docker-dns-rs/commit/11bb2345f62fcfdac4946c53581ce05e423bfdb5))
- Separate push and inspection by [Kristof Mattei](https://github.com/kristof-mattei) in [#1347](https://github.com/kristof-mattei/docker-dns-rs/pull/1347) ([`91903f9`](https://github.com/kristof-mattei/docker-dns-rs/commit/91903f95b8d84a6726caffef9aadbd7ba2773697))
- No attestation for building initial images by [Kristof Mattei](https://github.com/kristof-mattei) in [#1350](https://github.com/kristof-mattei/docker-dns-rs/pull/1350) ([`f174a10`](https://github.com/kristof-mattei/docker-dns-rs/commit/f174a10ad48b6d4ea02b685854966ffc18d08f3f))
- Push image with imagetools create by [Kristof Mattei](https://github.com/kristof-mattei) in [#1355](https://github.com/kristof-mattei/docker-dns-rs/pull/1355) ([`9e58649`](https://github.com/kristof-mattei/docker-dns-rs/commit/9e586493dfd7fac05e70787914d50cdc43fd95a2))
- Untagged containers is broken, they are actually multiplatform sources, but not detected as such by [Kristof Mattei](https://github.com/kristof-mattei) in [#1361](https://github.com/kristof-mattei/docker-dns-rs/pull/1361) ([`8138918`](https://github.com/kristof-mattei/docker-dns-rs/commit/8138918a0acae18f6c62ff126b5ae89c482d72cf))
- Re-enable attestation by [Kristof Mattei](https://github.com/kristof-mattei) in [#1361](https://github.com/kristof-mattei/docker-dns-rs/pull/1361) ([`b0bd3e1`](https://github.com/kristof-mattei/docker-dns-rs/commit/b0bd3e1d07a88c229cace8f93fb7cc0f6f0ba534))
- Make spellcheck mandatory by [Kristof Mattei](https://github.com/kristof-mattei) in [#1466](https://github.com/kristof-mattei/docker-dns-rs/pull/1466) ([`1eae461`](https://github.com/kristof-mattei/docker-dns-rs/commit/1eae4611b34bcf58630fbe8457e9ebc1cee26e0f))
- More " by [Kristof Mattei](https://github.com/kristof-mattei) in [#1466](https://github.com/kristof-mattei/docker-dns-rs/pull/1466) ([`e9630d4`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9630d4e66b7212a52ce156218ac06ca56b2f85d))
- Simplify installs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1468](https://github.com/kristof-mattei/docker-dns-rs/pull/1468) ([`9444a11`](https://github.com/kristof-mattei/docker-dns-rs/commit/9444a1152476575d51e514c3166da394c4fd30ef))
- Make spellcheck mandatory by [Kristof Mattei](https://github.com/kristof-mattei) in [#1470](https://github.com/kristof-mattei/docker-dns-rs/pull/1470) ([`c88f4d1`](https://github.com/kristof-mattei/docker-dns-rs/commit/c88f4d121ed0d18202dcafaa5c06b23e92d250b0))
- Use slim by [Kristof Mattei](https://github.com/kristof-mattei) in [#1521](https://github.com/kristof-mattei/docker-dns-rs/pull/1521) ([`d592167`](https://github.com/kristof-mattei/docker-dns-rs/commit/d5921679e2109283e49fb99be46c0ebd21013f66))
- Use apt-get instaed of apt, as we're not supposed to use apt in scripts by [Kristof Mattei](https://github.com/kristof-mattei) in [#1563](https://github.com/kristof-mattei/docker-dns-rs/pull/1563) ([`4e73341`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e73341deee8d0e1f7134b2fbcba1c2075b011fd))
- Copying a directory copies the contents into the destination, so we have to repeat the name, meaning we cannot mix it with files by [Kristof Mattei](https://github.com/kristof-mattei) in [#1563](https://github.com/kristof-mattei/docker-dns-rs/pull/1563) ([`4e5cf88`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e5cf882676b9d2382754fa70f4e081d64d992a2))
- Add . by [Kristof Mattei](https://github.com/kristof-mattei) in [#1565](https://github.com/kristof-mattei/docker-dns-rs/pull/1565) ([`bfa3e2b`](https://github.com/kristof-mattei/docker-dns-rs/commit/bfa3e2b4fedd8868d07a67c99fd918af43bec31e))
- Don't wait for codecov, it sometimes blocks by [Kristof Mattei](https://github.com/kristof-mattei) in [#1580](https://github.com/kristof-mattei/docker-dns-rs/pull/1580) ([`62f2501`](https://github.com/kristof-mattei/docker-dns-rs/commit/62f250176d914b20cc8ddc1f9ac45dd1835b48f3))
- `TARGETARCH` is already the arch, the `//\//-` was for `TARGETPLATFORM` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1580](https://github.com/kristof-mattei/docker-dns-rs/pull/1580) ([`3b8ca47`](https://github.com/kristof-mattei/docker-dns-rs/commit/3b8ca4789fa67ba8503dd0837f48378be974d3c9))
- Reorganize crates by [Kristof Mattei](https://github.com/kristof-mattei) in [#1580](https://github.com/kristof-mattei/docker-dns-rs/pull/1580) ([`db451c3`](https://github.com/kristof-mattei/docker-dns-rs/commit/db451c334731fa8931f104bf4baad02643a27519))
- Quotes for safety by [Kristof Mattei](https://github.com/kristof-mattei) in [#1582](https://github.com/kristof-mattei/docker-dns-rs/pull/1582) ([`f623589`](https://github.com/kristof-mattei/docker-dns-rs/commit/f62358982e5c848e077d9527bc9a12390d3523e5))
- Version casing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1582](https://github.com/kristof-mattei/docker-dns-rs/pull/1582) ([`ea0d1c8`](https://github.com/kristof-mattei/docker-dns-rs/commit/ea0d1c8bf7171c98e68aeeb5311e3c0cd3973fc7))
- Spellcheck builds from source, so cache cargo by [Kristof Mattei](https://github.com/kristof-mattei) in [#1582](https://github.com/kristof-mattei/docker-dns-rs/pull/1582) ([`0d5f4da`](https://github.com/kristof-mattei/docker-dns-rs/commit/0d5f4da8842d65c1d3f93d02f9fc9955b43f6893))
- Restore missing windows tests by [Kristof Mattei](https://github.com/kristof-mattei) in [#1584](https://github.com/kristof-mattei/docker-dns-rs/pull/1584) ([`4677cb9`](https://github.com/kristof-mattei/docker-dns-rs/commit/4677cb95e1dec027bdd65f6f5d86bfa96c49c41e))
- Be explicit about copying as a file by [Kristof Mattei](https://github.com/kristof-mattei) in [#1585](https://github.com/kristof-mattei/docker-dns-rs/pull/1585) ([`fbf153f`](https://github.com/kristof-mattei/docker-dns-rs/commit/fbf153fa9467a304906144d0c8e7e9bf05b5c3b0))
- Missing mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#1585](https://github.com/kristof-mattei/docker-dns-rs/pull/1585) ([`24d2d64`](https://github.com/kristof-mattei/docker-dns-rs/commit/24d2d64bacda3238c932f1d080504ea2785cb4a8))
- Generically touch files by [Kristof Mattei](https://github.com/kristof-mattei) in [#1585](https://github.com/kristof-mattei/docker-dns-rs/pull/1585) ([`087abda`](https://github.com/kristof-mattei/docker-dns-rs/commit/087abdaad3bd02f274f25c6b7a9b417b93fafd71))
- Don't hang should there be a question by [Kristof Mattei](https://github.com/kristof-mattei) in [#1585](https://github.com/kristof-mattei/docker-dns-rs/pull/1585) ([`61daade`](https://github.com/kristof-mattei/docker-dns-rs/commit/61daade12a64cdfd76ff4455a70e85be94204ef1))
- Fix touch not relying on /bin/bash by [Kristof Mattei](https://github.com/kristof-mattei) in [#1585](https://github.com/kristof-mattei/docker-dns-rs/pull/1585) ([`ca5f315`](https://github.com/kristof-mattei/docker-dns-rs/commit/ca5f3154fa175d6f179cb60d7c225db0a0014925))
- Success cannot be cancelled by [Kristof Mattei](https://github.com/kristof-mattei) in [#1586](https://github.com/kristof-mattei/docker-dns-rs/pull/1586) ([`ff32f1f`](https://github.com/kristof-mattei/docker-dns-rs/commit/ff32f1f2a5249a9fd1fa9f4c99d8edef8127f737))
- Re-enable container cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1591](https://github.com/kristof-mattei/docker-dns-rs/pull/1591) ([`3681a0b`](https://github.com/kristof-mattei/docker-dns-rs/commit/3681a0bca2c2ad0057c77917856e91c1ade74587))

### ⚙️ Miscellaneous Tasks

- *(ci)* Add step that builds cargo-edit and cargo-get before the docker build. Docker build will then pick up cached version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`a0c20d6`](https://github.com/kristof-mattei/docker-dns-rs/commit/a0c20d6543ef13d301721a66f75250cfeacc491a))
- *(ci)* Add comment ensuring the non-standard action gets updated by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`af60f14`](https://github.com/kristof-mattei/docker-dns-rs/commit/af60f143907c0fc3a3e1ddcc37ccc02784e0394e))
- *(ci)* Split builds again for speed by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`a33e1ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/a33e1ab61073a555dd707ca7cfc0d1efa275ef6f))
- *(ci)* Reduce platforms for qemu by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`e67fe57`](https://github.com/kristof-mattei/docker-dns-rs/commit/e67fe57673bcdb67648141144b6fb077d3df3e0e))
- *(ci)* Use github-scripts@v8 by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`7495be9`](https://github.com/kristof-mattei/docker-dns-rs/commit/7495be94fc8a75dfcfef52a5deb5dd76f096825a))
- *(ci)* Add machete by [Kristof Mattei](https://github.com/kristof-mattei) in [#1247](https://github.com/kristof-mattei/docker-dns-rs/pull/1247) ([`08bd0ef`](https://github.com/kristof-mattei/docker-dns-rs/commit/08bd0efd204b4b7ba7994ce4f9bfb985e0692cc0))
- *(ci)* Enforce machete by [Kristof Mattei](https://github.com/kristof-mattei) in [#1247](https://github.com/kristof-mattei/docker-dns-rs/pull/1247) ([`38c2d3b`](https://github.com/kristof-mattei/docker-dns-rs/commit/38c2d3b8949c898688c4edeca898da735d6f90cd))
- *(ci)* Rename format to machete by [Kristof Mattei](https://github.com/kristof-mattei) in [#1247](https://github.com/kristof-mattei/docker-dns-rs/pull/1247) ([`d8e6d9f`](https://github.com/kristof-mattei/docker-dns-rs/commit/d8e6d9f0ef133cee5f38e5c6641e79a26d99cfaf))
- *(ci)* Enforce nightly fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1284](https://github.com/kristof-mattei/docker-dns-rs/pull/1284) ([`3ec2ad1`](https://github.com/kristof-mattei/docker-dns-rs/commit/3ec2ad14ee4b4dd97b161ce62d37871f42f78dd7))
- *(ci)* Kill enforcement of nightly fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1284](https://github.com/kristof-mattei/docker-dns-rs/pull/1284) ([`ba7dfda`](https://github.com/kristof-mattei/docker-dns-rs/commit/ba7dfdaedabe7840657c288075ee4796fd31faf4))
- *(ci)* Make coverage optional by [Kristof Mattei](https://github.com/kristof-mattei) in [#1481](https://github.com/kristof-mattei/docker-dns-rs/pull/1481) ([`3400180`](https://github.com/kristof-mattei/docker-dns-rs/commit/34001803940dedc56564b839d4abf55ab6d94299))
- *(fmt)* Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`f7b0a11`](https://github.com/kristof-mattei/docker-dns-rs/commit/f7b0a1189c2e2b834199e2fc876b95aa63c8a246))
- *(release)* Release 0.0.1 by rust\-seed\-release\[bot\] in [#1350](https://github.com/kristof-mattei/docker-dns-rs/pull/1350) ([`a075d2d`](https://github.com/kristof-mattei/docker-dns-rs/commit/a075d2d69cd0202de3d42c8a888ca14b49e0051f))
- *(release)* Release v0.4.0 by docker\-dns\-rs\-release\[bot\] ([`c2cfdd6`](https://github.com/kristof-mattei/docker-dns-rs/commit/c2cfdd6672f7308710e92ff8cef08b4ba4627962))
- Use slim-trixie instead of trixie by [Kristof Mattei](https://github.com/kristof-mattei) in [#1242](https://github.com/kristof-mattei/docker-dns-rs/pull/1242) ([`ecd2b0e`](https://github.com/kristof-mattei/docker-dns-rs/commit/ecd2b0e978c392b1ed12726877de4e78f19980e7))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1245](https://github.com/kristof-mattei/docker-dns-rs/pull/1245) ([`fb181c3`](https://github.com/kristof-mattei/docker-dns-rs/commit/fb181c3e899c70d21a4d0081ebf2ddf44192012e))
- Don't show progress by [Kristof Mattei](https://github.com/kristof-mattei) in [#1245](https://github.com/kristof-mattei/docker-dns-rs/pull/1245) ([`e08f1a3`](https://github.com/kristof-mattei/docker-dns-rs/commit/e08f1a3f42403d0c564f2672cffea0c22709897a))
- Prebuild -> pre-build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1258](https://github.com/kristof-mattei/docker-dns-rs/pull/1258) ([`9cd7f51`](https://github.com/kristof-mattei/docker-dns-rs/commit/9cd7f51513126a751427be4f4e5cfa2fe9a2a875))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1258](https://github.com/kristof-mattei/docker-dns-rs/pull/1258) ([`54866c7`](https://github.com/kristof-mattei/docker-dns-rs/commit/54866c7e83be6676c455beba5ff83f92985c25ac))
- Test script for local coverage display by [Kristof Mattei](https://github.com/kristof-mattei) in [#1284](https://github.com/kristof-mattei/docker-dns-rs/pull/1284) ([`37ee7be`](https://github.com/kristof-mattei/docker-dns-rs/commit/37ee7bed77437a8f2ce2d3a7f1d72b9cbbd77bbf))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1284](https://github.com/kristof-mattei/docker-dns-rs/pull/1284) ([`dc64562`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc6456255c2f810edf5d774400065f5e9edcd1a5))
- Full (semantic) version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1284](https://github.com/kristof-mattei/docker-dns-rs/pull/1284) ([`57c3c2b`](https://github.com/kristof-mattei/docker-dns-rs/commit/57c3c2b3941327f56dd19f67d44bfdb784084103))
- Update lints, keep the ones we allow to allow for tracking new ones by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`357ce57`](https://github.com/kristof-mattei/docker-dns-rs/commit/357ce572bc03bd7e2c9810b8216e8d36006b47c9))
- Update lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#1312](https://github.com/kristof-mattei/docker-dns-rs/pull/1312) ([`df8ba12`](https://github.com/kristof-mattei/docker-dns-rs/commit/df8ba122d9772796479bfaf7b1ef1440219f20e8))
- Ensure both jobs have a setup docker and setup buildx by [Kristof Mattei](https://github.com/kristof-mattei) in [#1325](https://github.com/kristof-mattei/docker-dns-rs/pull/1325) ([`b780ecc`](https://github.com/kristof-mattei/docker-dns-rs/commit/b780eccdf762e5996ab2ee2a96a733345b4b9f2a))
- Allow parallel by [Kristof Mattei](https://github.com/kristof-mattei) in [#1329](https://github.com/kristof-mattei/docker-dns-rs/pull/1329) ([`ebf9517`](https://github.com/kristof-mattei/docker-dns-rs/commit/ebf95176c678741fa9387c70a82d2b7441f6054d))
- Bump packages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1361](https://github.com/kristof-mattei/docker-dns-rs/pull/1361) ([`481ae4d`](https://github.com/kristof-mattei/docker-dns-rs/commit/481ae4d9f47dd84535564aa183fa4c073b679a56))
- Use full version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1367](https://github.com/kristof-mattei/docker-dns-rs/pull/1367) ([`2ee89b2`](https://github.com/kristof-mattei/docker-dns-rs/commit/2ee89b29b22b1d42de8fc8a062c5ea8257e38c4f))
- Use full version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1367](https://github.com/kristof-mattei/docker-dns-rs/pull/1367) ([`8c4c444`](https://github.com/kristof-mattei/docker-dns-rs/commit/8c4c444ffac801dd72db7804dd15b53ef09f49fd))
- Bump packages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1368](https://github.com/kristof-mattei/docker-dns-rs/pull/1368) ([`ea0dd80`](https://github.com/kristof-mattei/docker-dns-rs/commit/ea0dd805c88282a76f65307b6c58840384af159c))
- Update from upstream by [Kristof Mattei](https://github.com/kristof-mattei) in [#1408](https://github.com/kristof-mattei/docker-dns-rs/pull/1408) ([`41308e2`](https://github.com/kristof-mattei/docker-dns-rs/commit/41308e2922609530e69f4c5c56e1cfb7f5b31326))
- Squash incoming commits, don't pollute history by [Kristof Mattei](https://github.com/kristof-mattei) in [#1409](https://github.com/kristof-mattei/docker-dns-rs/pull/1409) ([`a884a35`](https://github.com/kristof-mattei/docker-dns-rs/commit/a884a353507118f35d9184117ababfbf8937cd94))
- Back to the good old merge by [Kristof Mattei](https://github.com/kristof-mattei) in [#1409](https://github.com/kristof-mattei/docker-dns-rs/pull/1409) ([`c0cbd14`](https://github.com/kristof-mattei/docker-dns-rs/commit/c0cbd14804d02d9b17a22849a3e4398e1f88a294))
- Restore script by [Kristof Mattei](https://github.com/kristof-mattei) in [#1410](https://github.com/kristof-mattei/docker-dns-rs/pull/1410) ([`f2bd38a`](https://github.com/kristof-mattei/docker-dns-rs/commit/f2bd38a8c7e6ae0ffdf7c16402a0a4638d07eb33))
- Long version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1424](https://github.com/kristof-mattei/docker-dns-rs/pull/1424) ([`ef85f83`](https://github.com/kristof-mattei/docker-dns-rs/commit/ef85f8391dae73caa9deb5c8e101fe3308db7162))
- Fix title by [Kristof Mattei](https://github.com/kristof-mattei) in [#1432](https://github.com/kristof-mattei/docker-dns-rs/pull/1432) ([`0b10ac2`](https://github.com/kristof-mattei/docker-dns-rs/commit/0b10ac21b7cae91c02076e5ec460824000647429))
- Add exception for non-semver github actions, allowing full-semver all, and non-semver for packages like `mold` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1432](https://github.com/kristof-mattei/docker-dns-rs/pull/1432) ([`edb13d4`](https://github.com/kristof-mattei/docker-dns-rs/commit/edb13d461d4eff96d4aa18a1d477a918b873dedd))
- Write in full semver by [Kristof Mattei](https://github.com/kristof-mattei) in [#1432](https://github.com/kristof-mattei/docker-dns-rs/pull/1432) ([`56b70c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/56b70c089d3ed211e71a3fba8ad00bc4b12f30e5))
- Bump packages by [Kristof Mattei](https://github.com/kristof-mattei) in [#1432](https://github.com/kristof-mattei/docker-dns-rs/pull/1432) ([`64ad14a`](https://github.com/kristof-mattei/docker-dns-rs/commit/64ad14aea5d9bce4fc3bd08fefd5fcceeda4220d))
- Codecov/test-results-action is deprecated by [Kristof Mattei](https://github.com/kristof-mattei) in [#1436](https://github.com/kristof-mattei/docker-dns-rs/pull/1436) ([`70c85b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/70c85b746c742287c76ef854155617e9f71dab39))
- Require `pre-build-cargo-edit` success or skip, but not failure by [Kristof Mattei](https://github.com/kristof-mattei) in [#1436](https://github.com/kristof-mattei/docker-dns-rs/pull/1436) ([`bf0e7a3`](https://github.com/kristof-mattei/docker-dns-rs/commit/bf0e7a3456b37d17418708a8d07a4a991a3156a0))
- Attestation needs `artifact-metadata: write` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1448](https://github.com/kristof-mattei/docker-dns-rs/pull/1448) ([`978f466`](https://github.com/kristof-mattei/docker-dns-rs/commit/978f466c545b5bede1ebf9ded92dcd7921f1b7c1))
- Clean up dictionary by [Kristof Mattei](https://github.com/kristof-mattei) in [#1469](https://github.com/kristof-mattei/docker-dns-rs/pull/1469) ([`a4b6ce0`](https://github.com/kristof-mattei/docker-dns-rs/commit/a4b6ce0fa6b62fe4c787cea8301e293edd95621a))
- Remove debug line by [Kristof Mattei](https://github.com/kristof-mattei) in [#1582](https://github.com/kristof-mattei/docker-dns-rs/pull/1582) ([`6a52ed9`](https://github.com/kristof-mattei/docker-dns-rs/commit/6a52ed9a45931dd5e4f7b8222607cdcdd2a20596))
## [0.3.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.2.0..v0.3.0) - 2025-09-21

### 🚀 Features

- Build on windows, guard socket behind os flag by [Kristof Mattei](https://github.com/kristof-mattei) in [#971](https://github.com/kristof-mattei/docker-dns-rs/pull/971) ([`72036d1`](https://github.com/kristof-mattei/docker-dns-rs/commit/72036d118f2815db773d4ca330d505d1771770b1))
- Add cross building by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`46dedc2`](https://github.com/kristof-mattei/docker-dns-rs/commit/46dedc27e9c8fc8af3110a95ac803c08f6a82aa8))
- Multiplatform with caching by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`6c5188b`](https://github.com/kristof-mattei/docker-dns-rs/commit/6c5188b32d43e0f8ae0bd1d9082871b23e244116))
- Enable codeql by [Kristof Mattei](https://github.com/kristof-mattei) in [#1059](https://github.com/kristof-mattei/docker-dns-rs/pull/1059) ([`9d22fa5`](https://github.com/kristof-mattei/docker-dns-rs/commit/9d22fa5261061d03a3c63a9fa5f5599e374b36ed))
- Update publish defaults by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`406e06c`](https://github.com/kristof-mattei/docker-dns-rs/commit/406e06cae013094a6e2995e2c49158b1677b814e))
- Ensure formatting works by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`a7ae4c6`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7ae4c6870fcd124a76741003d4dce3773f7a056))
- Attest individual and multiplatform images by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`b2393c1`](https://github.com/kristof-mattei/docker-dns-rs/commit/b2393c1478174e162e13e33ac06c4d3ccf028e84))
- Restrict ALL by [Kristof Mattei](https://github.com/kristof-mattei) in [#1087](https://github.com/kristof-mattei/docker-dns-rs/pull/1087) ([`d88f14d`](https://github.com/kristof-mattei/docker-dns-rs/commit/d88f14df3dcb95e2b4bc162048f5a2709c63bab6))
- Restrict ALL by [Kristof Mattei](https://github.com/kristof-mattei) in [#1087](https://github.com/kristof-mattei/docker-dns-rs/pull/1087) ([`afe5dba`](https://github.com/kristof-mattei/docker-dns-rs/commit/afe5dbad60845626dafa904e5b9fbe960fa2b42d))
- Restrict ALL by [Kristof Mattei](https://github.com/kristof-mattei) in [#1091](https://github.com/kristof-mattei/docker-dns-rs/pull/1091) ([`28544d3`](https://github.com/kristof-mattei/docker-dns-rs/commit/28544d39a362f8b2e9066f1a4ba89e8f9a6e3941))
- Add windows testing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1092](https://github.com/kristof-mattei/docker-dns-rs/pull/1092) ([`978a0b4`](https://github.com/kristof-mattei/docker-dns-rs/commit/978a0b4278213df78e4b9691202aee19c1b0a03c))
- I rule(set) by [Kristof Mattei](https://github.com/kristof-mattei) in [#1153](https://github.com/kristof-mattei/docker-dns-rs/pull/1153) ([`37253e2`](https://github.com/kristof-mattei/docker-dns-rs/commit/37253e288eefd5b1e8f7c40184fcf7b9acd90ec4))
- Use anchors to dedup build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1153](https://github.com/kristof-mattei/docker-dns-rs/pull/1153) ([`f6cafa4`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6cafa45b7e0bfd4c29dc2f7f0e57ba258a96922))
- Pin to trixie, use gcc-14 from trixie by [Kristof Mattei](https://github.com/kristof-mattei) in [#1156](https://github.com/kristof-mattei/docker-dns-rs/pull/1156) ([`e0ea2a2`](https://github.com/kristof-mattei/docker-dns-rs/commit/e0ea2a212118b3a24d52bb86ae8bb5ed8e6582bd))
- Separate cache based on target to allow for more efficient caching by [Kristof Mattei](https://github.com/kristof-mattei) in [#1167](https://github.com/kristof-mattei/docker-dns-rs/pull/1167) ([`89bcb9b`](https://github.com/kristof-mattei/docker-dns-rs/commit/89bcb9be9680fa5d0df610d93fb9b978a3362202))
- Write output to per-target folder, otherwise caches overwrite each other causing recompilation in the install step by [Kristof Mattei](https://github.com/kristof-mattei) in [#1175](https://github.com/kristof-mattei/docker-dns-rs/pull/1175) ([`aabbed1`](https://github.com/kristof-mattei/docker-dns-rs/commit/aabbed1fd86be610b46a911d2d1cf7231b0ec5ac))
- Use git-cliff for better changelogs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`cb13014`](https://github.com/kristof-mattei/docker-dns-rs/commit/cb130144b31681f7bc6d70dd9843d4d2110463bd))
- Add the self-referencing commit too by [Kristof Mattei](https://github.com/kristof-mattei) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`3b18cba`](https://github.com/kristof-mattei/docker-dns-rs/commit/3b18cba9bfb761c67d844e26b0c189f654c68d9b))
- Diff is generated after the tag, so we don't need to add the as-if message by [Kristof Mattei](https://github.com/kristof-mattei) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`7b9b76e`](https://github.com/kristof-mattei/docker-dns-rs/commit/7b9b76e224972b4063357ec818ca403457ea90e9))

### 🐛 Bug Fixes

- *(deps)* Update rust crate openssl to 0.10.73 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1019](https://github.com/kristof-mattei/docker-dns-rs/pull/1019) ([`818d5d7`](https://github.com/kristof-mattei/docker-dns-rs/commit/818d5d763e04fc8e3f0638a9264e9c8f1aecc4cb))
- *(deps)* Update rust crate color-eyre to 0.6.5 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1019](https://github.com/kristof-mattei/docker-dns-rs/pull/1019) ([`6cbb98d`](https://github.com/kristof-mattei/docker-dns-rs/commit/6cbb98dc877f5d2785ceb938f3fca30172c21bbe))
- *(deps)* Update rust crate tokio to 1.47.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1117](https://github.com/kristof-mattei/docker-dns-rs/pull/1117) ([`49a9c9c`](https://github.com/kristof-mattei/docker-dns-rs/commit/49a9c9c0bfe18c716702b5e47afae3f660a1f850))
- *(deps)* Update rust crate tokio-util to 0.7.16 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1120](https://github.com/kristof-mattei/docker-dns-rs/pull/1120) ([`f4acca3`](https://github.com/kristof-mattei/docker-dns-rs/commit/f4acca3d437340ac8f927f2b12b2bcc304caa3bd))
- *(deps)* Update rust crate hyper to 1.7.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1154](https://github.com/kristof-mattei/docker-dns-rs/pull/1154) ([`f78738c`](https://github.com/kristof-mattei/docker-dns-rs/commit/f78738c68f4a2e360052b0440859b1617fefba69))
- *(deps)* Update rust crate percent-encoding to 2.3.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1164](https://github.com/kristof-mattei/docker-dns-rs/pull/1164) ([`59e8643`](https://github.com/kristof-mattei/docker-dns-rs/commit/59e8643bf13e808569a2869e1d2b58f0cdbfbf0c))
- *(deps)* Update rust crate regex to 1.11.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1168](https://github.com/kristof-mattei/docker-dns-rs/pull/1168) ([`64497a6`](https://github.com/kristof-mattei/docker-dns-rs/commit/64497a6b83b928398dba10c7446d62c6201398a0))
- *(deps)* Update rust crate tracing-subscriber to v0.3.20 [security] by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1179](https://github.com/kristof-mattei/docker-dns-rs/pull/1179) ([`fc20a52`](https://github.com/kristof-mattei/docker-dns-rs/commit/fc20a527c03cd52c70272ed05a1bbdbd3159318d))
- *(deps)* Update rust crate tracing-subscriber to 0.3.20 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1182](https://github.com/kristof-mattei/docker-dns-rs/pull/1182) ([`9ec59d9`](https://github.com/kristof-mattei/docker-dns-rs/commit/9ec59d9487f2172871df467a2e8e3e8e7f4da169))
- *(deps)* Update rust crate serde_json to 1.0.145 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1211](https://github.com/kristof-mattei/docker-dns-rs/pull/1211) ([`a78c8b8`](https://github.com/kristof-mattei/docker-dns-rs/commit/a78c8b85289828b7abafe2b4227c76e8f79bd2c9))
- *(deps)* Update rust crate hyper-util to 0.1.17 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1214](https://github.com/kristof-mattei/docker-dns-rs/pull/1214) ([`a0cd34b`](https://github.com/kristof-mattei/docker-dns-rs/commit/a0cd34b03f48168f13ac22081cd23f401f9064e6))
- *(deps)* Update rust crate clap to 4.5.48 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1227](https://github.com/kristof-mattei/docker-dns-rs/pull/1227) ([`e8fdef2`](https://github.com/kristof-mattei/docker-dns-rs/commit/e8fdef2c7aaec18027408d60b534762592ba88c5))
- *(deps)* Update rust crate serde to 1.0.226 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#1228](https://github.com/kristof-mattei/docker-dns-rs/pull/1228) ([`4a6796c`](https://github.com/kristof-mattei/docker-dns-rs/commit/4a6796ccba4e4214af7883d662f03fa0cae77c13))
- Make return type same by [Kristof Mattei](https://github.com/kristof-mattei) in [#971](https://github.com/kristof-mattei/docker-dns-rs/pull/971) ([`ad071ef`](https://github.com/kristof-mattei/docker-dns-rs/commit/ad071efea91ed383625e53194d6cc022be78017b))
- Remove unused options, set correct filemodes for scripts by [Kristof Mattei](https://github.com/kristof-mattei) in [#971](https://github.com/kristof-mattei/docker-dns-rs/pull/971) ([`ff8d4d8`](https://github.com/kristof-mattei/docker-dns-rs/commit/ff8d4d802157c6450c09da74c5550188cafcffbb))
- Rust 1.87.0, use .display() by [Kristof Mattei](https://github.com/kristof-mattei) in [#990](https://github.com/kristof-mattei/docker-dns-rs/pull/990) ([`5b7a2e4`](https://github.com/kristof-mattei/docker-dns-rs/commit/5b7a2e4f2065137de53b27441812587baa668eb7))
- Disable clippy 1.87.0 let_and_return by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`9246d86`](https://github.com/kristof-mattei/docker-dns-rs/commit/9246d861995c87085c04618a8619320afdbd771d))
- Add runner.arch to the cache keys by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`64b63e2`](https://github.com/kristof-mattei/docker-dns-rs/commit/64b63e2f99501f0208e54f3d1d35e19990751cec))
- Set correct cache key for the docker step by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`bb875b8`](https://github.com/kristof-mattei/docker-dns-rs/commit/bb875b8d038162d657082014a7070edb573cae92))
- Don't install binstall, cargo-edit doesn't have a package anyway by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`377a21e`](https://github.com/kristof-mattei/docker-dns-rs/commit/377a21ec73fd822d22099945fb196dcb89b75cc4))
- Remove incorrec exit by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`3791382`](https://github.com/kristof-mattei/docker-dns-rs/commit/379138240224b860cf69d1249f93cacc8c847b6e))
- Switch to prettier's mjs setup, widen limit for non-json files by [Kristof Mattei](https://github.com/kristof-mattei) in [#1000](https://github.com/kristof-mattei/docker-dns-rs/pull/1000) ([`15954b2`](https://github.com/kristof-mattei/docker-dns-rs/commit/15954b23a004049eb88cbce34cc69bd231dce81e))
- Correct dpkg-architecture architecture check by [Kristof Mattei](https://github.com/kristof-mattei) in [#1006](https://github.com/kristof-mattei/docker-dns-rs/pull/1006) ([`83055c9`](https://github.com/kristof-mattei/docker-dns-rs/commit/83055c9bba144255202d4d12658323903be69d53))
- Install with locked to prevent cargo from updating deps during cargo install by [Kristof Mattei](https://github.com/kristof-mattei) in [#1019](https://github.com/kristof-mattei/docker-dns-rs/pull/1019) ([`bdb7e91`](https://github.com/kristof-mattei/docker-dns-rs/commit/bdb7e91b3054f6ef902f1c87870118ff035638e3))
- Cache per arch, as these overwrite each other by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`90bb69a`](https://github.com/kristof-mattei/docker-dns-rs/commit/90bb69af3c0d082b4cea18a161b99e34d61cd5fc))
- Dir, path, I don't know anymore by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`4bfa22d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4bfa22d121e114bb8fbb8435ec90735f4f30466c))
- Line continuation by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`8239c41`](https://github.com/kristof-mattei/docker-dns-rs/commit/8239c4108c487acea05461ebe09f69887a3bd597))
- Uppercase by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`e70a0ca`](https://github.com/kristof-mattei/docker-dns-rs/commit/e70a0ca8dda3bc0126f539a945a0477ab6c8c875))
- Use expect instead of allow, it is more explicit by [Kristof Mattei](https://github.com/kristof-mattei) in [#1050](https://github.com/kristof-mattei/docker-dns-rs/pull/1050) ([`ae9f1ff`](https://github.com/kristof-mattei/docker-dns-rs/commit/ae9f1ff19371f95f2cc0fed18a1d40b595efa2e8))
- Remove no-deps by [Kristof Mattei](https://github.com/kristof-mattei) in [#1054](https://github.com/kristof-mattei/docker-dns-rs/pull/1054) ([`80518c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/80518c0b1875c34158846e16e7de58d7b422b6e9))
- Reduce permissions by [Kristof Mattei](https://github.com/kristof-mattei) in [#1063](https://github.com/kristof-mattei/docker-dns-rs/pull/1063) ([`54b4398`](https://github.com/kristof-mattei/docker-dns-rs/commit/54b4398e66ee00c3e8f2254b9479d7ff79b29026))
- Manually build Rust for codeql as per our standard build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1063](https://github.com/kristof-mattei/docker-dns-rs/pull/1063) ([`af9390e`](https://github.com/kristof-mattei/docker-dns-rs/commit/af9390ee873ba6968417c2749569cc630214ca7e))
- Build-mode `manual` is not supported for Rust by [Kristof Mattei](https://github.com/kristof-mattei) in [#1063](https://github.com/kristof-mattei/docker-dns-rs/pull/1063) ([`7659499`](https://github.com/kristof-mattei/docker-dns-rs/commit/76594994e616ebef734f5a7c275c5a19249d5d52))
- Pnpm by [Kristof Mattei](https://github.com/kristof-mattei) in [#1073](https://github.com/kristof-mattei/docker-dns-rs/pull/1073) ([`229ffad`](https://github.com/kristof-mattei/docker-dns-rs/commit/229ffad2a4bb0deb7f0c2d4fa954c84691262494))
- Ignore pnpm-lock.yaml format by [Kristof Mattei](https://github.com/kristof-mattei) in [#1073](https://github.com/kristof-mattei/docker-dns-rs/pull/1073) ([`34ee806`](https://github.com/kristof-mattei/docker-dns-rs/commit/34ee80670cf28b511be17ca61fdb52d0eb463ce4))
- Ensure cargo.lock is up to date by [Kristof Mattei](https://github.com/kristof-mattei) in [#1075](https://github.com/kristof-mattei/docker-dns-rs/pull/1075) ([`75f241b`](https://github.com/kristof-mattei/docker-dns-rs/commit/75f241bf01868d419fa383572650b891c06cacc6))
- Remove unused script by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`f8aa057`](https://github.com/kristof-mattei/docker-dns-rs/commit/f8aa05727ba3a31d557bb9287eccf147edc8827d))
- Also set style_edition by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`172d6ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/172d6ab04a50b2f19415ec0b64726b6d6d773db5))
- Infer edition from Cargo.toml by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`f1d0742`](https://github.com/kristof-mattei/docker-dns-rs/commit/f1d0742fa46c850b4c983d5c6e378108bd22e942))
- Schema by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`df22c46`](https://github.com/kristof-mattei/docker-dns-rs/commit/df22c4616102dd6af00cd2f8993cf6d955467c99))
- Fix clone_on_ref_ptr violation by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`44a1ee9`](https://github.com/kristof-mattei/docker-dns-rs/commit/44a1ee9cbaf924cf96b7002fdc99684f5966235b))
- Also ignore samply output by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`87357c9`](https://github.com/kristof-mattei/docker-dns-rs/commit/87357c9d0439fd731cb818c830898947a3735025))
- Simplify license, use MIT license instead of BSD, simplify package.json by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`da64573`](https://github.com/kristof-mattei/docker-dns-rs/commit/da64573e286744b1e812856b7d8cb8e27d600447))
- Validate toml & sh & ... formatting as part of PR process by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`69f84c6`](https://github.com/kristof-mattei/docker-dns-rs/commit/69f84c6436c864b272611f8629b1dbda46560e45))
- Ignore Cargo.lock from being formatted by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`e721512`](https://github.com/kristof-mattei/docker-dns-rs/commit/e72151217ff0eb6b92d4a15dfd11aeba8ee2687d))
- Restore package.json 2 tab width by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`f8851e3`](https://github.com/kristof-mattei/docker-dns-rs/commit/f8851e36b4f0f8795b4a945211e673f3aa8dcb55))
- Reorder by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`d0080cd`](https://github.com/kristof-mattei/docker-dns-rs/commit/d0080cde013c86eab0087d897024be4ab18df1ae))
- Remove unused env that comes in via variables by [Kristof Mattei](https://github.com/kristof-mattei) in [#1082](https://github.com/kristof-mattei/docker-dns-rs/pull/1082) ([`adf0cd7`](https://github.com/kristof-mattei/docker-dns-rs/commit/adf0cd7117034c106eac21c2384bfa282d4271b8))
- Set correct guard name by [Kristof Mattei](https://github.com/kristof-mattei) in [#1082](https://github.com/kristof-mattei/docker-dns-rs/pull/1082) ([`3131d66`](https://github.com/kristof-mattei/docker-dns-rs/commit/3131d663eac696ac0d1ed2aa522051f1218e8067))
- Cleanup unused lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#1091](https://github.com/kristof-mattei/docker-dns-rs/pull/1091) ([`5a38041`](https://github.com/kristof-mattei/docker-dns-rs/commit/5a38041fe40daa98087753ea9c3a2a4cab2a842e))
- Cleaner Windows build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1092](https://github.com/kristof-mattei/docker-dns-rs/pull/1092) ([`c9079c2`](https://github.com/kristof-mattei/docker-dns-rs/commit/c9079c22a7f18070784ea1f9ab9db4c4a3240399))
- Test titles by [Kristof Mattei](https://github.com/kristof-mattei) in [#1093](https://github.com/kristof-mattei/docker-dns-rs/pull/1093) ([`9774c81`](https://github.com/kristof-mattei/docker-dns-rs/commit/9774c8118a703f1beb32d8b547ea5cbe66e8fb69))
- Update lints used by [Kristof Mattei](https://github.com/kristof-mattei) in [#1095](https://github.com/kristof-mattei/docker-dns-rs/pull/1095) ([`f5f9ac8`](https://github.com/kristof-mattei/docker-dns-rs/commit/f5f9ac84e526ea021e436e239e8e770e786d0c09))
- We know that sort order when iterating over hash-type isn't guaranteed by [Kristof Mattei](https://github.com/kristof-mattei) in [#1096](https://github.com/kristof-mattei/docker-dns-rs/pull/1096) ([`82a22ac`](https://github.com/kristof-mattei/docker-dns-rs/commit/82a22acb0bf4caf05e96785c69f69db94a7f07fa))
- Allow cargo features selection by [Kristof Mattei](https://github.com/kristof-mattei) in [#1110](https://github.com/kristof-mattei/docker-dns-rs/pull/1110) ([`bb52f2f`](https://github.com/kristof-mattei/docker-dns-rs/commit/bb52f2fe772f0cbed2ae63ebcd109f7b10d08597))
- FeaTures by [Kristof Mattei](https://github.com/kristof-mattei) in [#1110](https://github.com/kristof-mattei/docker-dns-rs/pull/1110) ([`6372af0`](https://github.com/kristof-mattei/docker-dns-rs/commit/6372af04da9b9ce338e2ec2d12e00f3fedbb2ec5))
- Missing read permissions in test and report by [Kristof Mattei](https://github.com/kristof-mattei) in [#1110](https://github.com/kristof-mattei/docker-dns-rs/pull/1110) ([`3f8f6a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/3f8f6a51b3ce1be82b2c165f75353c4e9b222ae4))
- Use the github token to ensure we can download by [Kristof Mattei](https://github.com/kristof-mattei) in [#1166](https://github.com/kristof-mattei/docker-dns-rs/pull/1166) ([`f6ecce7`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6ecce72871eba2bd3d8386da8afc525f803942d))
- Set full version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1173](https://github.com/kristof-mattei/docker-dns-rs/pull/1173) ([`5535b81`](https://github.com/kristof-mattei/docker-dns-rs/commit/5535b81f32546a474b3efcc5a96158bf47311133))
- Build multi-platform docker images by [Kristof Mattei](https://github.com/kristof-mattei) in [#1173](https://github.com/kristof-mattei/docker-dns-rs/pull/1173) ([`5342da1`](https://github.com/kristof-mattei/docker-dns-rs/commit/5342da175081a5dd495b3039e06cea73011ee475))
- Pre-cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1175](https://github.com/kristof-mattei/docker-dns-rs/pull/1175) ([`e35eb20`](https://github.com/kristof-mattei/docker-dns-rs/commit/e35eb2015728b1f7e1c210e89bacbbc18ff96c2e))
- Copilot instructions by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`a494929`](https://github.com/kristof-mattei/docker-dns-rs/commit/a4949293d72a56254fd14699807855ee539a787e))
- Fetch per arch, locked, and explicit import by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`399084a`](https://github.com/kristof-mattei/docker-dns-rs/commit/399084afecc27cbc36fe204c6804d036d4a98834))
- Src in registry should not be cached by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`5c4d96c`](https://github.com/kristof-mattei/docker-dns-rs/commit/5c4d96cd47b47d95fce5e7bdf614c73ccb193f05))
- Lock fetch by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`d7ac9da`](https://github.com/kristof-mattei/docker-dns-rs/commit/d7ac9da6eba1e8c34be075a95a107496f24f7181))
- Bring ARG together by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`cc62162`](https://github.com/kristof-mattei/docker-dns-rs/commit/cc621629fd8c447546f8bb2391bda7cf1ff7e858))
- Disable cache dependencies for docker build, the downloading of ./target takes up too much space, and we're not building anyway by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`a6b9b6f`](https://github.com/kristof-mattei/docker-dns-rs/commit/a6b9b6fd4afc687635b0c2dd4f2be81c19476344))
- Shrink what we cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#1183](https://github.com/kristof-mattei/docker-dns-rs/pull/1183) ([`a71972a`](https://github.com/kristof-mattei/docker-dns-rs/commit/a71972a001a23b800efb383affc9bc0c5356da7c))
- Fmt doesn't need target by [Kristof Mattei](https://github.com/kristof-mattei) in [#1183](https://github.com/kristof-mattei/docker-dns-rs/pull/1183) ([`0d9005c`](https://github.com/kristof-mattei/docker-dns-rs/commit/0d9005c5f324e604141694007df0b24bfc2cff61))
- Download binstall based on runner arch by [Kristof Mattei](https://github.com/kristof-mattei) in [#1183](https://github.com/kristof-mattei/docker-dns-rs/pull/1183) ([`1307db8`](https://github.com/kristof-mattei/docker-dns-rs/commit/1307db8f053679f68b0ace029d056730980eedda))
- Dependencies was split in cargo and target by [Kristof Mattei](https://github.com/kristof-mattei) in [#1183](https://github.com/kristof-mattei/docker-dns-rs/pull/1183) ([`f2e3f88`](https://github.com/kristof-mattei/docker-dns-rs/commit/f2e3f881aae3dd95b4b0370efee869de8cedabb5))
- We lost the pr-<number>-latest tag by [Kristof Mattei](https://github.com/kristof-mattei) in [#1189](https://github.com/kristof-mattei/docker-dns-rs/pull/1189) ([`78eb251`](https://github.com/kristof-mattei/docker-dns-rs/commit/78eb2517abc67f51409de808583dcacf75544dd8))
- Restore missed raw tag by [Kristof Mattei](https://github.com/kristof-mattei) in [#1189](https://github.com/kristof-mattei/docker-dns-rs/pull/1189) ([`cc2ea20`](https://github.com/kristof-mattei/docker-dns-rs/commit/cc2ea20087e8ec53794c650a0c330b23f69fb589))
- Separate cache package by [Kristof Mattei](https://github.com/kristof-mattei) in [#1189](https://github.com/kristof-mattei/docker-dns-rs/pull/1189) ([`b14d54a`](https://github.com/kristof-mattei/docker-dns-rs/commit/b14d54ac88e7ff177857235b4d0067b86aa7b202))
- Use semver version. by [Kristof Mattei](https://github.com/kristof-mattei) in [#1193](https://github.com/kristof-mattei/docker-dns-rs/pull/1193) ([`f7fa495`](https://github.com/kristof-mattei/docker-dns-rs/commit/f7fa495682e4910b99bf39850988cecd6eb6e7c2))
- Set sha for pnpm by [Kristof Mattei](https://github.com/kristof-mattei) in [#1217](https://github.com/kristof-mattei/docker-dns-rs/pull/1217) ([`eb3e312`](https://github.com/kristof-mattei/docker-dns-rs/commit/eb3e3126b017db2a4482f00cb5097f53cd852a1e))
- Admin can bypass by [Kristof Mattei](https://github.com/kristof-mattei) in [#1221](https://github.com/kristof-mattei/docker-dns-rs/pull/1221) ([`872a8bf`](https://github.com/kristof-mattei/docker-dns-rs/commit/872a8bf3a220c13f61cfaed5fc72862363e033ce))
- Clippy 1.90 fixes by [Kristof Mattei](https://github.com/kristof-mattei) in [#1220](https://github.com/kristof-mattei/docker-dns-rs/pull/1220) ([`40788db`](https://github.com/kristof-mattei/docker-dns-rs/commit/40788db7f085dd4849883a1e3d4d3f7df02d0745))
- Macro to await linux-only signals by [Kristof Mattei](https://github.com/kristof-mattei) in [#1223](https://github.com/kristof-mattei/docker-dns-rs/pull/1223) ([`c6da567`](https://github.com/kristof-mattei/docker-dns-rs/commit/c6da5673eab1896d69928748397d0b8fa0fcec40))
- Image as well because renovate is slow by [Kristof Mattei](https://github.com/kristof-mattei) in [#1224](https://github.com/kristof-mattei/docker-dns-rs/pull/1224) ([`b2a2c2d`](https://github.com/kristof-mattei/docker-dns-rs/commit/b2a2c2d675d902775baa61a96ee7c47e9ab0106c))
- Use git-cliff to get next version by [Kristof Mattei](https://github.com/kristof-mattei) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`0be0460`](https://github.com/kristof-mattei/docker-dns-rs/commit/0be04606cccbb69b08ba47233de310b0fb290469))
- Ignore .git by [Kristof Mattei](https://github.com/kristof-mattei) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`8293ae3`](https://github.com/kristof-mattei/docker-dns-rs/commit/8293ae364ac6a820b9745564ba83b206b2f969a5))

### ⚙️ Miscellaneous Tasks

- *(release)* Release v1.5.0 by rust\-seed\-release\[bot\] in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`5504d10`](https://github.com/kristof-mattei/docker-dns-rs/commit/5504d10df91b765fac320a1ae903bc761017728c))
- *(release)* Release v0.3.0 by docker\-dns\-rs\-release\[bot\] ([`27449ad`](https://github.com/kristof-mattei/docker-dns-rs/commit/27449add41f16ee8071420d215f8544753fe0b9d))
- *(version)* V1.3.0 by [github\-actions](https://github.com/invalid-email-address) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`bee1b83`](https://github.com/kristof-mattei/docker-dns-rs/commit/bee1b83e6cfe1afd6286073fc1bb38787c0ba48e))
- *(version)* V1.3.1 by [github\-actions](https://github.com/invalid-email-address) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`096c422`](https://github.com/kristof-mattei/docker-dns-rs/commit/096c4229799cecace867a1de699a7f65eefe59bb))
- *(version)* V1.4.0 by [github\-actions](https://github.com/invalid-email-address) in [#1229](https://github.com/kristof-mattei/docker-dns-rs/pull/1229) ([`d2b999b`](https://github.com/kristof-mattei/docker-dns-rs/commit/d2b999b17175f8686884477736fc1412eb32928f))
- Change wording by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`34fb4cf`](https://github.com/kristof-mattei/docker-dns-rs/commit/34fb4cf3eda6724b074e3ce877a733dfaf8780cf))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#991](https://github.com/kristof-mattei/docker-dns-rs/pull/991) ([`f3dde64`](https://github.com/kristof-mattei/docker-dns-rs/commit/f3dde6447ec7fc4eadd646da761b872e21fdd6a2))
- I686 is 32-bit, we need 64-bit by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`e57dbf8`](https://github.com/kristof-mattei/docker-dns-rs/commit/e57dbf819b37fe82bab231af7c693a8bb32cc04c))
- Remove need for build & targetplatform in scripts by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`13b8275`](https://github.com/kristof-mattei/docker-dns-rs/commit/13b827509a357046309726f116cdfb611753d266))
- More precise coverage, don't include test/** by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`83002c7`](https://github.com/kristof-mattei/docker-dns-rs/commit/83002c72807cf5ffe0b77fcc16f7353eeefe46fe))
- Make wget more robust by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`a7e1e60`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7e1e60645a975d9787f1681273af3b8b22326fc))
- Remove customization, packages now work oob with binstall by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`c85dd07`](https://github.com/kristof-mattei/docker-dns-rs/commit/c85dd0741ff01084504eb2d18c53efcb57a5f37b))
- Convention: bash variable names are lowercase by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`dc27ba1`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc27ba1dc0d30acc3765a6369749891823bf5a70))
- Consolidation of scripts by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`0a075f6`](https://github.com/kristof-mattei/docker-dns-rs/commit/0a075f6204c8e468fa8027314dc89ed552b5d839))
- Move away from env, use output by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`a6a7b2c`](https://github.com/kristof-mattei/docker-dns-rs/commit/a6a7b2c240dfc8f005740d3b15b9a1e5473f7a4d))
- Even more variables by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`64866e5`](https://github.com/kristof-mattei/docker-dns-rs/commit/64866e5bc5547d3b4ef13329f07708f59a0c1c6b))
- Fix output by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`39aecb7`](https://github.com/kristof-mattei/docker-dns-rs/commit/39aecb7f88547541cb73a0daea054cba7bafc37f))
- Group variables in single step by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`793b007`](https://github.com/kristof-mattei/docker-dns-rs/commit/793b0079596c261547767c8e939b31d12345e336))
- Set revision explicitely by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`1ca21b9`](https://github.com/kristof-mattei/docker-dns-rs/commit/1ca21b9c350223869f42f51e85cf6311b2ca7307))
- Fix strip-components, it caused nothing to be placed by [Kristof Mattei](https://github.com/kristof-mattei) in [#992](https://github.com/kristof-mattei/docker-dns-rs/pull/992) ([`b88f13c`](https://github.com/kristof-mattei/docker-dns-rs/commit/b88f13c48b7a68493819786d1c7e3ddf70e81526))
- Move scripts by [Kristof Mattei](https://github.com/kristof-mattei) in [#1006](https://github.com/kristof-mattei/docker-dns-rs/pull/1006) ([`242ce77`](https://github.com/kristof-mattei/docker-dns-rs/commit/242ce77b6b07062f09cecc116df82720af27fb2f))
- Fix typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#1007](https://github.com/kristof-mattei/docker-dns-rs/pull/1007) ([`0ac7ffb`](https://github.com/kristof-mattei/docker-dns-rs/commit/0ac7ffb096832c33b15a2369f9a101849c342ffb))
- Use `CARGO_CRATE_NAME` which always has `-` replaced by `_` by [Kristof Mattei](https://github.com/kristof-mattei) in [#1009](https://github.com/kristof-mattei/docker-dns-rs/pull/1009) ([`8a3037c`](https://github.com/kristof-mattei/docker-dns-rs/commit/8a3037c99e0379814858ef28a57616edb766875d))
- Upgrade before installing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1027](https://github.com/kristof-mattei/docker-dns-rs/pull/1027) ([`8887b23`](https://github.com/kristof-mattei/docker-dns-rs/commit/8887b2380320aaf84268ac9f199b6b453b47c893))
- Fix deprecation warning by [Kristof Mattei](https://github.com/kristof-mattei) in [#1027](https://github.com/kristof-mattei/docker-dns-rs/pull/1027) ([`837157b`](https://github.com/kristof-mattei/docker-dns-rs/commit/837157b57a19dfefa416576f38b7d597030d9d83))
- Don't prompt to accept commit when no conflicts by [Kristof Mattei](https://github.com/kristof-mattei) in [#1027](https://github.com/kristof-mattei/docker-dns-rs/pull/1027) ([`e0677f8`](https://github.com/kristof-mattei/docker-dns-rs/commit/e0677f83c9c49b189b96f5136b327f722de0e85c))
- Caching doesn't need the runner's OS by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`f6c6e07`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6c6e07f96ef39a9927b6959976115a69d1a4c88))
- Disable telemetry, use oidc by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`0b862de`](https://github.com/kristof-mattei/docker-dns-rs/commit/0b862dea6cb59aa90c377cdf2a622c68a4a1e57a))
- Add coveralls by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`e9fe37b`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9fe37b857938501c790abd7c63eb99633a73b8e))
- Split command, remove prefix by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`61fb123`](https://github.com/kristof-mattei/docker-dns-rs/commit/61fb1236d3451146507548f0efab8e5a4eb590c5))
- Testing by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`3de7372`](https://github.com/kristof-mattei/docker-dns-rs/commit/3de73727c81184cd5f2f492d27a6664d4519a314))
- Cargo binstall defaults to cargo install when not found by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`61cf619`](https://github.com/kristof-mattei/docker-dns-rs/commit/61cf6192a81156d3e81026058d4f4e8c0cdf54b8))
- Alphabet by [Kristof Mattei](https://github.com/kristof-mattei) in [#1033](https://github.com/kristof-mattei/docker-dns-rs/pull/1033) ([`e6d1bef`](https://github.com/kristof-mattei/docker-dns-rs/commit/e6d1beffdac232a3f25358804bd22539db56cca5))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#1034](https://github.com/kristof-mattei/docker-dns-rs/pull/1034) ([`6fb033f`](https://github.com/kristof-mattei/docker-dns-rs/commit/6fb033fbb4458100673639f29835a6af0496b5a0))
- Shuffle stuff around by [Kristof Mattei](https://github.com/kristof-mattei) in [#1040](https://github.com/kristof-mattei/docker-dns-rs/pull/1040) ([`cd283f4`](https://github.com/kristof-mattei/docker-dns-rs/commit/cd283f4470b10eb7509b6c4634e20548b4d74f43))
- Disable multiple_crate_versions, it's just noise by [Kristof Mattei](https://github.com/kristof-mattei) in [#1043](https://github.com/kristof-mattei/docker-dns-rs/pull/1043) ([`c9dee4b`](https://github.com/kristof-mattei/docker-dns-rs/commit/c9dee4bc1e7e8d99750843b3883ed8b327062655))
- Update comment by [Kristof Mattei](https://github.com/kristof-mattei) in [#1043](https://github.com/kristof-mattei/docker-dns-rs/pull/1043) ([`0ddb54f`](https://github.com/kristof-mattei/docker-dns-rs/commit/0ddb54f6ec28a11d5839f9d47f7cb0732b4b16b7))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1051](https://github.com/kristof-mattei/docker-dns-rs/pull/1051) ([`f113c99`](https://github.com/kristof-mattei/docker-dns-rs/commit/f113c99f22a429bf6f743289129a5d0a3ea69f15))
- Don't push image cargo build/test/... failed by [Kristof Mattei](https://github.com/kristof-mattei) in [#1051](https://github.com/kristof-mattei/docker-dns-rs/pull/1051) ([`bbc21d0`](https://github.com/kristof-mattei/docker-dns-rs/commit/bbc21d076d767fe5fa393f782b7dcc43b63d831d))
- Fix dockerfile instruction order by [Kristof Mattei](https://github.com/kristof-mattei) in [#1051](https://github.com/kristof-mattei/docker-dns-rs/pull/1051) ([`6013577`](https://github.com/kristof-mattei/docker-dns-rs/commit/6013577f1f0615e0cf8d1c861c5b3bcc0d421df9))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1063](https://github.com/kristof-mattei/docker-dns-rs/pull/1063) ([`1135c86`](https://github.com/kristof-mattei/docker-dns-rs/commit/1135c86230b38095743a9cb189064872fcb3a51a))
- Rust doesn't support manual mode, no need to pre-build by [Kristof Mattei](https://github.com/kristof-mattei) in [#1067](https://github.com/kristof-mattei/docker-dns-rs/pull/1067) ([`e932a61`](https://github.com/kristof-mattei/docker-dns-rs/commit/e932a6182bc42113faf8ff9aecc9a3c551897236))
- Remove glob from path by [Kristof Mattei](https://github.com/kristof-mattei) in [#1067](https://github.com/kristof-mattei/docker-dns-rs/pull/1067) ([`faf30f8`](https://github.com/kristof-mattei/docker-dns-rs/commit/faf30f8f10ecc0d43c0d07f1fed5883694f5ef2d))
- Settings update by [Kristof Mattei](https://github.com/kristof-mattei) in [#1068](https://github.com/kristof-mattei/docker-dns-rs/pull/1068) ([`be03d72`](https://github.com/kristof-mattei/docker-dns-rs/commit/be03d72b4def3a601986845cd063edd915e71daa))
- Enable clone_on_ref_ptr by [Kristof Mattei](https://github.com/kristof-mattei) in [#1078](https://github.com/kristof-mattei/docker-dns-rs/pull/1078) ([`1afa75c`](https://github.com/kristof-mattei/docker-dns-rs/commit/1afa75c15ffd8409cacab55724fbdeb171bef55e))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`146c27d`](https://github.com/kristof-mattei/docker-dns-rs/commit/146c27dc94d80bb1a3dfc3fa2a3459c3ea29d7cd))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`e28e2d9`](https://github.com/kristof-mattei/docker-dns-rs/commit/e28e2d9467de13ed7431bbcd0bed16f960057b69))
- Also format toml by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`aebaeae`](https://github.com/kristof-mattei/docker-dns-rs/commit/aebaeae7a9cd79ead5a4bd64e7c5f5633bca43a8))
- Simplify prettierconfig by [Kristof Mattei](https://github.com/kristof-mattei) in [#1081](https://github.com/kristof-mattei/docker-dns-rs/pull/1081) ([`15da060`](https://github.com/kristof-mattei/docker-dns-rs/commit/15da060278add228c90f65f822279a0f93e43ed2))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1092](https://github.com/kristof-mattei/docker-dns-rs/pull/1092) ([`81105ff`](https://github.com/kristof-mattei/docker-dns-rs/commit/81105ff0ade0d0cb186821b390976b49ae1cd237))
- Move deps, disable as_conversions, too broad by [Kristof Mattei](https://github.com/kristof-mattei) in [#1096](https://github.com/kristof-mattei/docker-dns-rs/pull/1096) ([`4a48efe`](https://github.com/kristof-mattei/docker-dns-rs/commit/4a48efeafbb4224b6ef154e50a203e5696263c6d))
- Don't cache in lint-configs by [Kristof Mattei](https://github.com/kristof-mattei) in [#1119](https://github.com/kristof-mattei/docker-dns-rs/pull/1119) ([`ab37d2f`](https://github.com/kristof-mattei/docker-dns-rs/commit/ab37d2fb61fef6b4a462c1686faa77fbdcccb6f9))
- Disable codecov, fails too often by [Kristof Mattei](https://github.com/kristof-mattei) in [#1121](https://github.com/kristof-mattei/docker-dns-rs/pull/1121) ([`252a089`](https://github.com/kristof-mattei/docker-dns-rs/commit/252a089765ee5872923b20f2d3b26f8e6b5dc41c))
- Remove unneeded newline by [Kristof Mattei](https://github.com/kristof-mattei) in [#1136](https://github.com/kristof-mattei/docker-dns-rs/pull/1136) ([`66e19b3`](https://github.com/kristof-mattei/docker-dns-rs/commit/66e19b3bfb7a4371b072ac7c8dc51db797bfa730))
- More robust downloading of crane by [Kristof Mattei](https://github.com/kristof-mattei) in [#1137](https://github.com/kristof-mattei/docker-dns-rs/pull/1137) ([`c306637`](https://github.com/kristof-mattei/docker-dns-rs/commit/c3066375bd8abf949146bc69e873acd4c4ca99a5))
- Pass download format to binstall for cocogitto by [Kristof Mattei](https://github.com/kristof-mattei) in [#1139](https://github.com/kristof-mattei/docker-dns-rs/pull/1139) ([`2e173f6`](https://github.com/kristof-mattei/docker-dns-rs/commit/2e173f61f09b1b338bff01edee10e1fed0f63540))
- Disable oldstyle branch protection by [Kristof Mattei](https://github.com/kristof-mattei) in [#1153](https://github.com/kristof-mattei/docker-dns-rs/pull/1153) ([`a6a851a`](https://github.com/kristof-mattei/docker-dns-rs/commit/a6a851a1f84c80ee58e3294c132601bb4f330892))
- Delete old-style protection by [Kristof Mattei](https://github.com/kristof-mattei) in [#1153](https://github.com/kristof-mattei/docker-dns-rs/pull/1153) ([`a754f7d`](https://github.com/kristof-mattei/docker-dns-rs/commit/a754f7dce43b3d534a364df25fcec53df3196f96))
- Try to fix compiler by [Kristof Mattei](https://github.com/kristof-mattei) in [#1156](https://github.com/kristof-mattei/docker-dns-rs/pull/1156) ([`0de04d5`](https://github.com/kristof-mattei/docker-dns-rs/commit/0de04d558f710e326ad3f0c1f43f2bc9c25342bf))
- Musl tools per arch by [Kristof Mattei](https://github.com/kristof-mattei) in [#1156](https://github.com/kristof-mattei/docker-dns-rs/pull/1156) ([`328c478`](https://github.com/kristof-mattei/docker-dns-rs/commit/328c47873d78dfa18c67bf0a903dbb858b177c23))
- Use musl all the way by [Kristof Mattei](https://github.com/kristof-mattei) in [#1160](https://github.com/kristof-mattei/docker-dns-rs/pull/1160) ([`828d679`](https://github.com/kristof-mattei/docker-dns-rs/commit/828d67953e2be358e3565197feb91ec127cb2da2))
- Remove lldb-prettifier built as part of repo, use shared config by [Kristof Mattei](https://github.com/kristof-mattei) in [#1173](https://github.com/kristof-mattei/docker-dns-rs/pull/1173) ([`8a7e110`](https://github.com/kristof-mattei/docker-dns-rs/commit/8a7e110376c9a57b26a0a3ab9540b466394a8290))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#1173](https://github.com/kristof-mattei/docker-dns-rs/pull/1173) ([`3d4e946`](https://github.com/kristof-mattei/docker-dns-rs/commit/3d4e9462ada1800d8c22b210ba56ce28758770ec))
- Remove submodule folder by [Kristof Mattei](https://github.com/kristof-mattei) in [#1175](https://github.com/kristof-mattei/docker-dns-rs/pull/1175) ([`f6e5d3a`](https://github.com/kristof-mattei/docker-dns-rs/commit/f6e5d3a28c8efe2dcae9575945860a54e710d410))
- Sort by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`c757c8d`](https://github.com/kristof-mattei/docker-dns-rs/commit/c757c8de56467f6c8f45b8825684605c4435da47))
- Typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#1178](https://github.com/kristof-mattei/docker-dns-rs/pull/1178) ([`cded012`](https://github.com/kristof-mattei/docker-dns-rs/commit/cded012f14f816d0e1878e4abf0225bbc22b5925))
## [0.2.0](https://github.com/kristof-mattei/docker-dns-rs/compare/v0.1.0..v0.2.0) - 2025-05-04

### ⚠️ Breaking Changes

- Remove support for records and network blacklists by [Kristof Mattei](https://github.com/kristof-mattei) in [#970](https://github.com/kristof-mattei/docker-dns-rs/pull/970) ([`1738f54`](https://github.com/kristof-mattei/docker-dns-rs/commit/1738f54d893c7234d07f6cb4447b1106ecc4baa7))

  --record is no longer supported. Network blacklist was never exposed

### ⚙️ Miscellaneous Tasks

- *(version)* V0.2.0 by [github\-actions](https://github.com/invalid-email-address) ([`ad1249c`](https://github.com/kristof-mattei/docker-dns-rs/commit/ad1249cd41fb73e0d3907691c0c6e3705b696141))
## [0.1.0] - 2025-05-03

### 🚀 Features

- Initial commit by [Kristof Mattei](https://github.com/kristof-mattei) ([`7af0684`](https://github.com/kristof-mattei/docker-dns-rs/commit/7af0684c86b197699123cc67d0d87ec66fbd1e2e))
- Added Quz and test by [Kristof Mattei](https://github.com/kristof-mattei) ([`07ee173`](https://github.com/kristof-mattei/docker-dns-rs/commit/07ee173edd9983669abfac91aa60245c7347d911))
- Use crane as tool instead of elaborate docker setup by [Kristof Mattei](https://github.com/kristof-mattei) ([`a5bc70b`](https://github.com/kristof-mattei/docker-dns-rs/commit/a5bc70b9231c9fe16b4594e6349d75f5c0986932))
- Allowed for concurrent building of docker container by [Kristof Mattei](https://github.com/kristof-mattei) ([`7a99b3b`](https://github.com/kristof-mattei/docker-dns-rs/commit/7a99b3b303846cb1a98e80f54f5950faee7fc28a))
- Grcov -> tarpaulin by [Kristof Mattei](https://github.com/kristof-mattei) ([`a37fa30`](https://github.com/kristof-mattei/docker-dns-rs/commit/a37fa307247860f4071f31a569506b1bc8544045))
- Use cog by [Kristof Mattei](https://github.com/kristof-mattei) ([`146fdca`](https://github.com/kristof-mattei/docker-dns-rs/commit/146fdca905e0a1d268eb9750934e3204803be68b))
- Use shell by [Kristof Mattei](https://github.com/kristof-mattei) ([`2a266e9`](https://github.com/kristof-mattei/docker-dns-rs/commit/2a266e93167b8a39c482a8a615e12ecd5ddc4c21))
- Rust 1.58.0 by [Kristof Mattei](https://github.com/kristof-mattei) ([`3ac03e8`](https://github.com/kristof-mattei/docker-dns-rs/commit/3ac03e829ae931369967728de3326294446a53e5))
- Rust 1.60.0 by [Kristof Mattei](https://github.com/kristof-mattei) ([`0180532`](https://github.com/kristof-mattei/docker-dns-rs/commit/0180532b1e432662ccb7908ebc98d39ad501a227))
- Rust 1.61.0 by [Kristof Mattei](https://github.com/kristof-mattei) ([`c130478`](https://github.com/kristof-mattei/docker-dns-rs/commit/c130478ad91eaf6b1cea04a2cfe57f6e926efa92))
- Upgrade semgrep to latest version by [Kristof Mattei](https://github.com/kristof-mattei) ([`c7dc4f5`](https://github.com/kristof-mattei/docker-dns-rs/commit/c7dc4f5bf96c15784a6b6b5c7ff260a15f244dcd))
- Devcontainer by [Kristof Mattei](https://github.com/kristof-mattei) ([`1d77ed5`](https://github.com/kristof-mattei/docker-dns-rs/commit/1d77ed59fbf4915e3b1393867d56ec36a22f9b42))
- More rust 1.62 by [Kristof Mattei](https://github.com/kristof-mattei) ([`628756b`](https://github.com/kristof-mattei/docker-dns-rs/commit/628756bf8790f9ffe84ac5cb3ff37baac70c7fcc))
- Sync-repo-settings first pass by [Kristof Mattei](https://github.com/kristof-mattei) ([`0d88baa`](https://github.com/kristof-mattei/docker-dns-rs/commit/0d88baa34a3d7b167028941aafdf32e5c464b9c2))
- Generalize dockerfile by [Kristof Mattei](https://github.com/kristof-mattei) ([`be4e9a5`](https://github.com/kristof-mattei/docker-dns-rs/commit/be4e9a5fe9cc34bcd239080845ace4c6a631ba97))
- Multi-platform images by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`45196bd`](https://github.com/kristof-mattei/docker-dns-rs/commit/45196bd6bd8801472a6db0b76278fbeaa54c1ca1))
- Codecov by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`fac48b6`](https://github.com/kristof-mattei/docker-dns-rs/commit/fac48b684db19cf74aae4afbf77783a9d31cacc2))
- Arm64 build by [Kristof Mattei](https://github.com/kristof-mattei) in [#406](https://github.com/kristof-mattei/docker-dns-rs/pull/406) ([`26ca7f4`](https://github.com/kristof-mattei/docker-dns-rs/commit/26ca7f461753abf523e4e1ed0e2232b826416b50))
- Docker multiplatform by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`c1f9221`](https://github.com/kristof-mattei/docker-dns-rs/commit/c1f922116dd2e78d149247667a514f3bb4724aa1))
- Support for releasing crates by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`6da4854`](https://github.com/kristof-mattei/docker-dns-rs/commit/6da485494a7d16767c01b0255eae49fff6cb6dcf))
- Get rid of semantic release, use cocogitto by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`a4b5e8c`](https://github.com/kristof-mattei/docker-dns-rs/commit/a4b5e8cf58786d438cccee5678dcad0bc1fdcdb2))
- Hickory dns 0.25.1 by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`23fdbd9`](https://github.com/kristof-mattei/docker-dns-rs/commit/23fdbd921e010a25e14d5dca60b9d052482e0867))

### 🐛 Bug Fixes

- *(deps)* Update rust crate color-eyre to 0.6.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`baf1dc7`](https://github.com/kristof-mattei/docker-dns-rs/commit/baf1dc7b4352679914415662a2b16ec8f036d409))
- *(deps)* Update rust crate once_cell to 1.20.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#613](https://github.com/kristof-mattei/docker-dns-rs/pull/613) ([`7a89caa`](https://github.com/kristof-mattei/docker-dns-rs/commit/7a89caae38e171453fcc0b76e00328564252fe6b))
- *(deps)* Update rust crate regex to 1.11.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#657](https://github.com/kristof-mattei/docker-dns-rs/pull/657) ([`53a1807`](https://github.com/kristof-mattei/docker-dns-rs/commit/53a1807ae77bd651abd57c2cc8e07e225a382fe1))
- *(deps)* Update rust crate url to 2.5.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#667](https://github.com/kristof-mattei/docker-dns-rs/pull/667) ([`dcb5744`](https://github.com/kristof-mattei/docker-dns-rs/commit/dcb574497ca06a3372dc0bab7166a4d5b7f7a259))
- *(deps)* Update rust crate tracing to 0.1.41 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#705](https://github.com/kristof-mattei/docker-dns-rs/pull/705) ([`1683413`](https://github.com/kristof-mattei/docker-dns-rs/commit/1683413ac5cd2f5bca79367c989e82043c28b8c9))
- *(deps)* Update rust crate tracing-subscriber to 0.3.19 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#708](https://github.com/kristof-mattei/docker-dns-rs/pull/708) ([`7332ae0`](https://github.com/kristof-mattei/docker-dns-rs/commit/7332ae0d7fef237d1b513a5661f1646df1ef16a0))
- *(deps)* Update rust crate tracing-error to 0.2.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#709](https://github.com/kristof-mattei/docker-dns-rs/pull/709) ([`73da5c4`](https://github.com/kristof-mattei/docker-dns-rs/commit/73da5c4d22d30673339285215f33a670a471183c))
- *(deps)* Update rust crate hyper-unix-socket to 0.3.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#754](https://github.com/kristof-mattei/docker-dns-rs/pull/754) ([`22f8113`](https://github.com/kristof-mattei/docker-dns-rs/commit/22f811395b3215ec5218826f94b1c7ddf469bb15))
- *(deps)* Update rust crate ipnet to 2.11.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#783](https://github.com/kristof-mattei/docker-dns-rs/pull/783) ([`c213792`](https://github.com/kristof-mattei/docker-dns-rs/commit/c2137920a89cdbc477bb6532e9f5bef06414a07a))
- *(deps)* Update rust crate hyper to 1.6.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#801](https://github.com/kristof-mattei/docker-dns-rs/pull/801) ([`39eff4e`](https://github.com/kristof-mattei/docker-dns-rs/commit/39eff4e58f97db672281bfef80c15d61756ba236))
- *(deps)* Update rust crate bytes to 1.10.0 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#811](https://github.com/kristof-mattei/docker-dns-rs/pull/811) ([`3809401`](https://github.com/kristof-mattei/docker-dns-rs/commit/3809401fb835a7f10c7eada8d84e74d542a88814))
- *(deps)* Update rust crate serde_json to 1.0.140 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#865](https://github.com/kristof-mattei/docker-dns-rs/pull/865) ([`5307873`](https://github.com/kristof-mattei/docker-dns-rs/commit/5307873351c3146abb6c8117ff35df7cb9adbb52))
- *(deps)* Update rust crate serde to 1.0.219 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#874](https://github.com/kristof-mattei/docker-dns-rs/pull/874) ([`e9636be`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9636be6ba49a9803bfd9017751c2174b80ef744))
- *(deps)* Update rust crate http-body-util to 0.1.3 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#877](https://github.com/kristof-mattei/docker-dns-rs/pull/877) ([`d792275`](https://github.com/kristof-mattei/docker-dns-rs/commit/d79227566982b2878e35b5c4ea0801ac2f4fc716))
- *(deps)* Update rust crate http to 1.3.1 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#879](https://github.com/kristof-mattei/docker-dns-rs/pull/879) ([`4fd2c37`](https://github.com/kristof-mattei/docker-dns-rs/commit/4fd2c3716e442fd9dfc9cbebff4850155a0e95b9))
- *(deps)* Update rust crate hyper-util to 0.1.11 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#910](https://github.com/kristof-mattei/docker-dns-rs/pull/910) ([`2997d65`](https://github.com/kristof-mattei/docker-dns-rs/commit/2997d65a7819c94deb3dba4b927d630c8954d5a6))
- *(deps)* Update rust crate openssl to 0.10.72 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#922](https://github.com/kristof-mattei/docker-dns-rs/pull/922) ([`f2a067e`](https://github.com/kristof-mattei/docker-dns-rs/commit/f2a067e716a7134111b98fdeaf47b058c290c329))
- *(deps)* Update rust crate tokio to 1.44.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#923](https://github.com/kristof-mattei/docker-dns-rs/pull/923) ([`57d1681`](https://github.com/kristof-mattei/docker-dns-rs/commit/57d1681e9c2241dfa6d9362f82d24a054877d3fb))
- *(deps)* Update rust crate clap to 4.5.37 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#945](https://github.com/kristof-mattei/docker-dns-rs/pull/945) ([`7569df5`](https://github.com/kristof-mattei/docker-dns-rs/commit/7569df58f9d4e29cdaac5e99bee762e4e98dcb14))
- *(deps)* Update rust crate tokio-util to 0.7.15 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#949](https://github.com/kristof-mattei/docker-dns-rs/pull/949) ([`55fafa8`](https://github.com/kristof-mattei/docker-dns-rs/commit/55fafa81c68871efc5ea881de1076107537b6bc0))
- *(deps)* Update rust crate hickory-server to 0.25.2 by [renovate\[bot\]](https://github.com/renovate[bot]) in [#968](https://github.com/kristof-mattei/docker-dns-rs/pull/968) ([`21db345`](https://github.com/kristof-mattei/docker-dns-rs/commit/21db345ee62f40cda79d980b5d20bc9aaccfaf8e))
- Enabled codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`70a7b60`](https://github.com/kristof-mattei/docker-dns-rs/commit/70a7b60de32c66a3c0315f67d0f8278d91fc797a))
- Codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`1f6458f`](https://github.com/kristof-mattei/docker-dns-rs/commit/1f6458f7eeb0ba5dd85d02ebcd67734c4dbd5623))
- Bumped cargo version by [Kristof Mattei](https://github.com/kristof-mattei) ([`f47f7d0`](https://github.com/kristof-mattei/docker-dns-rs/commit/f47f7d0d5f7c6ba227002ba705a58f2fdf05aa2b))
- Username.toLowerCase() by [Kristof Mattei](https://github.com/kristof-mattei) ([`3c41052`](https://github.com/kristof-mattei/docker-dns-rs/commit/3c410523e2c154652a3564511bbc90fde0710bb3))
- Make sure husky doesn't install on CI servers by [Kristof Mattei](https://github.com/kristof-mattei) ([`6908d84`](https://github.com/kristof-mattei/docker-dns-rs/commit/6908d84e175ffab99bd18227bcbd515e0020c778))
- Download grcov from releases, WAY faster by [Kristof Mattei](https://github.com/kristof-mattei) ([`9a8c19b`](https://github.com/kristof-mattei/docker-dns-rs/commit/9a8c19b538ae5c3cff200aa2460d03055ee1d14b))
- Don't try extract bz2 as gzip by [Kristof Mattei](https://github.com/kristof-mattei) ([`edd13c8`](https://github.com/kristof-mattei/docker-dns-rs/commit/edd13c85f1f11c38e7bd1be2a1e8a4210346797a))
- Arguments go into an array by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c6ff93`](https://github.com/kristof-mattei/docker-dns-rs/commit/9c6ff93cb599504352c601e3e9f34790859a86d5))
- 2nd param is dest, not flags, null to infer destination though by [Kristof Mattei](https://github.com/kristof-mattei) ([`6db1ca8`](https://github.com/kristof-mattei/docker-dns-rs/commit/6db1ca87785155c6e124dd99782acd5d9967778f))
- Remove duplicated login by [Kristof Mattei](https://github.com/kristof-mattei) ([`03eeddf`](https://github.com/kristof-mattei/docker-dns-rs/commit/03eeddf662f5ebafb049c945d052340c8ee0d7e6))
- Split build and push for faster overall times by [Kristof Mattei](https://github.com/kristof-mattei) ([`83d504e`](https://github.com/kristof-mattei/docker-dns-rs/commit/83d504eb164a50cdd52f850b144a71b467c3cf04))
- Reduced parent^2 detection complexity by [Kristof Mattei](https://github.com/kristof-mattei) ([`2fab698`](https://github.com/kristof-mattei/docker-dns-rs/commit/2fab698158059e4ad8f2c9cc44a553beba68f826))
- Forgot to put back line to add SHA to $env by [Kristof Mattei](https://github.com/kristof-mattei) ([`5e2a12a`](https://github.com/kristof-mattei/docker-dns-rs/commit/5e2a12a1eea0baa55a445077396f9468a1a16e3e))
- --quiet isn't quiet by [Kristof Mattei](https://github.com/kristof-mattei) ([`764ef0a`](https://github.com/kristof-mattei/docker-dns-rs/commit/764ef0ab2140b0b80cf53b476ba6525b3a873b4e))
- Initialize otherwise EXITCODE is not set on success, and then it still fails 😅 by [Kristof Mattei](https://github.com/kristof-mattei) ([`6658ea7`](https://github.com/kristof-mattei/docker-dns-rs/commit/6658ea7799a523b54b122ff6c8d5a33a18e2c7c6))
- Fake commit by [Kristof Mattei](https://github.com/kristof-mattei) ([`80eec6e`](https://github.com/kristof-mattei/docker-dns-rs/commit/80eec6ed5bdf245ca071780face928adf95848f4))
- Centralized names by [Kristof Mattei](https://github.com/kristof-mattei) ([`2e2345b`](https://github.com/kristof-mattei/docker-dns-rs/commit/2e2345b2f1337ed5c99dea090d94de2b4b932949))
- Removed submodules, going direct by [Kristof Mattei](https://github.com/kristof-mattei) ([`2e2a71c`](https://github.com/kristof-mattei/docker-dns-rs/commit/2e2a71c68a23764369cf67dfc485c9a76372dad2))
- Switched to fixed commits for actions by [Kristof Mattei](https://github.com/kristof-mattei) ([`2bd59a8`](https://github.com/kristof-mattei/docker-dns-rs/commit/2bd59a85d847c6cbe5ce39038e25666c99086674))
- Fix for too much action... by [Kristof Mattei](https://github.com/kristof-mattei) ([`8256387`](https://github.com/kristof-mattei/docker-dns-rs/commit/8256387796424f2cd5066452cf17a32f0cbe8f35))
- Removed needs for docker-build to allow parallel operation by [Kristof Mattei](https://github.com/kristof-mattei) ([`64986f6`](https://github.com/kristof-mattei/docker-dns-rs/commit/64986f67e074439c1433011d5b27eafc725c35e4))
- Remove be by [Kristof Mattei](https://github.com/kristof-mattei) ([`21d027b`](https://github.com/kristof-mattei/docker-dns-rs/commit/21d027bdf904697f96c9fe4adfe91fd2cf081d4f))
- Reduce docker tag complexity by [Kristof Mattei](https://github.com/kristof-mattei) ([`d187184`](https://github.com/kristof-mattei/docker-dns-rs/commit/d187184277fadc66b6c7027624ecb9340c1e2fd9))
- Aspiring comments by [Kristof Mattei](https://github.com/kristof-mattei) ([`791bbed`](https://github.com/kristof-mattei/docker-dns-rs/commit/791bbedad194c189fb9e35389f1c265c94df29da))
- ToUpper() by [Kristof Mattei](https://github.com/kristof-mattei) ([`81ba43c`](https://github.com/kristof-mattei/docker-dns-rs/commit/81ba43cd7ba41aad25165e5e2232dad00476b3a7))
- Added skip-tags to prevent it from pushing tags by [Kristof Mattei](https://github.com/kristof-mattei) ([`3806f32`](https://github.com/kristof-mattei/docker-dns-rs/commit/3806f32e8b0e56462a525744feb93954a15e562e))
- Dry run still verifies push permissions by [Kristof Mattei](https://github.com/kristof-mattei) ([`57b2cde`](https://github.com/kristof-mattei/docker-dns-rs/commit/57b2cde87e49ce10c0e9b9b082eb0174409a2b0f))
- Even dry-run wants a token by [Kristof Mattei](https://github.com/kristof-mattei) ([`a1349fc`](https://github.com/kristof-mattei/docker-dns-rs/commit/a1349fc215d87c4f5220496ae841c56776c9067f))
- Handle script dependency by [Kristof Mattei](https://github.com/kristof-mattei) ([`54be1b9`](https://github.com/kristof-mattei/docker-dns-rs/commit/54be1b982120c880256a061895f15784d11752d9))
- Corrected library usage by [Kristof Mattei](https://github.com/kristof-mattei) ([`ed8e289`](https://github.com/kristof-mattei/docker-dns-rs/commit/ed8e289589a490b61dc229021fc860d1d52fbb89))
- Forgot .rest by [Kristof Mattei](https://github.com/kristof-mattei) ([`2cb78e7`](https://github.com/kristof-mattei/docker-dns-rs/commit/2cb78e791ee76ef95925e61a4f7988fc427bdde2))
- Variable correction by [Kristof Mattei](https://github.com/kristof-mattei) ([`7e0baaa`](https://github.com/kristof-mattei/docker-dns-rs/commit/7e0baaa911c814c430ee69d43edfe3433c189aec))
- Create reports directory, otherwise tool complains by [Kristof Mattei](https://github.com/kristof-mattei) ([`15ef2e8`](https://github.com/kristof-mattei/docker-dns-rs/commit/15ef2e83b9aff72e8986656d457e9439c2d1b7ba))
- Capture the rest, not the value called 'rest' by [Kristof Mattei](https://github.com/kristof-mattei) ([`222ef7c`](https://github.com/kristof-mattei/docker-dns-rs/commit/222ef7c6edd6c3011d8d70cb0af0ae6319899842))
- Renamed for clarity by [Kristof Mattei](https://github.com/kristof-mattei) ([`319817f`](https://github.com/kristof-mattei/docker-dns-rs/commit/319817fac4290114976eab8c87102278c8b87440))
- Locked node version by [Kristof Mattei](https://github.com/kristof-mattei) ([`5a7acea`](https://github.com/kristof-mattei/docker-dns-rs/commit/5a7aceafe7488f93450bbeb494f400e5ef60193f))
- Reran npm install with npm 8 to update package-lock by [Kristof Mattei](https://github.com/kristof-mattei) ([`2f51f25`](https://github.com/kristof-mattei/docker-dns-rs/commit/2f51f25cf9aec79943511b87b12d57e40224b6c3))
- Added npm to dependabot by [Kristof Mattei](https://github.com/kristof-mattei) ([`f99a1cb`](https://github.com/kristof-mattei/docker-dns-rs/commit/f99a1cbce03151e38279c081b2becd4478a5f87b))
- A change in build scripts should cause a full rebuild by [Kristof Mattei](https://github.com/kristof-mattei) ([`4e3da47`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e3da4743be7b4043d46cd10c2f9a05c60c4fc1b))
- Use environment variable to get cargo location by [Kristof Mattei](https://github.com/kristof-mattei) ([`c57b6db`](https://github.com/kristof-mattei/docker-dns-rs/commit/c57b6dbcf20fabf1cbbc3cb946e656855acf992d))
- Corrected environment variable by [Kristof Mattei](https://github.com/kristof-mattei) ([`40527e4`](https://github.com/kristof-mattei/docker-dns-rs/commit/40527e48765c4a99008d3207173de249c1de0b81))
- Updated cargo cache to use tilde again by [Kristof Mattei](https://github.com/kristof-mattei) ([`e650509`](https://github.com/kristof-mattei/docker-dns-rs/commit/e650509c93198c1ca654b7ad46bf0f672b6f101a))
- See if we can cache the whole .cargo directory by [Kristof Mattei](https://github.com/kristof-mattei) ([`54d824f`](https://github.com/kristof-mattei/docker-dns-rs/commit/54d824f82fd2e12457feaeb08ed259d15960f33f))
- Updated concurrency key by [Kristof Mattei](https://github.com/kristof-mattei) ([`eda182b`](https://github.com/kristof-mattei/docker-dns-rs/commit/eda182b9fd074b2f515ad546d2ac15ef450c9141))
- Leverage setup-node's ability to read from .nvmrc by [Kristof Mattei](https://github.com/kristof-mattei) ([`f78dc4c`](https://github.com/kristof-mattei/docker-dns-rs/commit/f78dc4ce7a4008e34e43a367be283327926f8581))
- Added missing data by [Kristof Mattei](https://github.com/kristof-mattei) ([`230c651`](https://github.com/kristof-mattei/docker-dns-rs/commit/230c651afffa59e575e6d231d3334314df9179f3))
- Alltargets for tarpaulin by [Kristof Mattei](https://github.com/kristof-mattei) ([`3ba7006`](https://github.com/kristof-mattei/docker-dns-rs/commit/3ba7006cd3bf3d027a0485aced51810837f41333))
- Install tarpaulin from source by [Kristof Mattei](https://github.com/kristof-mattei) ([`9f1966c`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f1966ce22f42e508d223a35ee4b651768fc2786))
- Synced tool invocation parameters by [Kristof Mattei](https://github.com/kristof-mattei) ([`8417c23`](https://github.com/kristof-mattei/docker-dns-rs/commit/8417c23b540cd56be8123b85a0796b12ada21740))
- Bumped rust version by [Kristof Mattei](https://github.com/kristof-mattei) ([`c84b022`](https://github.com/kristof-mattei/docker-dns-rs/commit/c84b02218ea3256f0138944b6939860a48236d7f))
- Added rust-toolchain, symlinked to rust-toolchain.toml by [Kristof Mattei](https://github.com/kristof-mattei) ([`cac0b9a`](https://github.com/kristof-mattei/docker-dns-rs/commit/cac0b9aac7d25396a442e45dc3279ad9dd183eee))
- Getting toolchain file to work by [Kristof Mattei](https://github.com/kristof-mattei) ([`15ae1ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/15ae1abfbcc6472cd29039c4ef13c720966b5520))
- Try with profile and toolchain specified here by [Kristof Mattei](https://github.com/kristof-mattei) ([`05991b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/05991b716bed23ab70dfc1c6d8cdbfc83489e408))
- Infer components from rust-toolchain.toml by [Kristof Mattei](https://github.com/kristof-mattei) ([`e8aa97d`](https://github.com/kristof-mattei/docker-dns-rs/commit/e8aa97da616b81fc8fbdfff829f6b820cac90513))
- Corrected build dependencies, all-done work be a success if docker-build failed by [Kristof Mattei](https://github.com/kristof-mattei) ([`ee3789d`](https://github.com/kristof-mattei/docker-dns-rs/commit/ee3789db3225903b09255799f34df000d4b79462))
- The world is ok by [Kristof Mattei](https://github.com/kristof-mattei) ([`b9c1196`](https://github.com/kristof-mattei/docker-dns-rs/commit/b9c119625d8f140e0e249ff5fcdafa55db969c0b))
- Fixed wrong needs name by [Kristof Mattei](https://github.com/kristof-mattei) ([`977e159`](https://github.com/kristof-mattei/docker-dns-rs/commit/977e1592730e0ac018d1d6e1c7dfcc3a41ff4bfb))
- Set up toolchain manually by [Kristof Mattei](https://github.com/kristof-mattei) ([`f5f92d6`](https://github.com/kristof-mattei/docker-dns-rs/commit/f5f92d6794df30cf70f7ad9963cd00c2367f1591))
- -y to accept defaults by [Kristof Mattei](https://github.com/kristof-mattei) ([`9280bfc`](https://github.com/kristof-mattei/docker-dns-rs/commit/9280bfc01863ebac2baa024c28a447e2cc52098d))
- Don't fail tarpaulin when a test fails by [Kristof Mattei](https://github.com/kristof-mattei) ([`b065efa`](https://github.com/kristof-mattei/docker-dns-rs/commit/b065efadf1e005dcc2c4c4ed8a7ddc74627bcf1b))
- Rebuild when NPM packages change by [Kristof Mattei](https://github.com/kristof-mattei) ([`43b4a7f`](https://github.com/kristof-mattei/docker-dns-rs/commit/43b4a7fcce073b3ab19ea9d44d2cc8a3189dc285))
- Add commit linting by [Kristof Mattei](https://github.com/kristof-mattei) ([`141820a`](https://github.com/kristof-mattei/docker-dns-rs/commit/141820aabf5b6a5823bb6c1080304797884187c5))
- Npm cleanup by [Kristof Mattei](https://github.com/kristof-mattei) ([`12b30b3`](https://github.com/kristof-mattei/docker-dns-rs/commit/12b30b3877504b61ec1157e9fc3350ad1f219830))
- Reduced complexity tied to semantic release because cog doesn't need it by [Kristof Mattei](https://github.com/kristof-mattei) ([`21ed988`](https://github.com/kristof-mattei/docker-dns-rs/commit/21ed98844785b0addf90a083e624e26aa92e08d8))
- Set git user and email so that cog bump works by [Kristof Mattei](https://github.com/kristof-mattei) ([`01efb04`](https://github.com/kristof-mattei/docker-dns-rs/commit/01efb04af74d945bd368152b9281f4ab2d551209))
- Set the right variable by [Kristof Mattei](https://github.com/kristof-mattei) ([`18978f8`](https://github.com/kristof-mattei/docker-dns-rs/commit/18978f8e875aec0a31553f3ab5dd6d6d998b44f8))
- Ensure we're logged in to use the registry cache by [Kristof Mattei](https://github.com/kristof-mattei) ([`994a73c`](https://github.com/kristof-mattei/docker-dns-rs/commit/994a73c7c3d49280a7f5b7f6110859bafb7ba1c2))
- Reordered cache restore and toolchain setup by [Kristof Mattei](https://github.com/kristof-mattei) ([`5f08e37`](https://github.com/kristof-mattei/docker-dns-rs/commit/5f08e374bcb75cc7d1eccd519884f069d05ce758))
- Try coveralls by [Kristof Mattei](https://github.com/kristof-mattei) ([`2e06476`](https://github.com/kristof-mattei/docker-dns-rs/commit/2e06476d20cb459d068c9b6daf1f4e2725559835))
- Try coveralls by [Kristof Mattei](https://github.com/kristof-mattei) ([`d7196c5`](https://github.com/kristof-mattei/docker-dns-rs/commit/d7196c57c7fa793db927c58dadf8cf6c28bd7a67))
- Renamed step name by [Kristof Mattei](https://github.com/kristof-mattei) ([`a7044ff`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7044ff77cf15d48660acb46621237e2aad81c82))
- Remove cache exclusion by [Kristof Mattei](https://github.com/kristof-mattei) ([`baee94e`](https://github.com/kristof-mattei/docker-dns-rs/commit/baee94e4f6a90a8696c1e62b43c3d187083ab477))
- Use built-in rustup by [Kristof Mattei](https://github.com/kristof-mattei) ([`1b2d13b`](https://github.com/kristof-mattei/docker-dns-rs/commit/1b2d13b9889b833b3616e825e49714bdfcde2cc8))
- Removed unneeded linting file by [Kristof Mattei](https://github.com/kristof-mattei) ([`7a6b3ed`](https://github.com/kristof-mattei/docker-dns-rs/commit/7a6b3ed5d44dad4c4eb1360a73016200e4b10834))
- Merged configuration into 1 by [Kristof Mattei](https://github.com/kristof-mattei) ([`db6004a`](https://github.com/kristof-mattei/docker-dns-rs/commit/db6004ac753af69521dbb529916b5c9f0fdc293e))
- Updated to 2021 edition by [Kristof Mattei](https://github.com/kristof-mattei) ([`cee0bd0`](https://github.com/kristof-mattei/docker-dns-rs/commit/cee0bd0a17664f00947cc0d4bfe56fc178bcf9fe))
- Restored packages configuration by [Kristof Mattei](https://github.com/kristof-mattei) ([`506eac8`](https://github.com/kristof-mattei/docker-dns-rs/commit/506eac86ff59359bf45758ca4182eeea3069fdbf))
- Missing package by [Kristof Mattei](https://github.com/kristof-mattei) ([`a20bc10`](https://github.com/kristof-mattei/docker-dns-rs/commit/a20bc107500b531f2e1b23d45ab86063ab125225))
- Lock down sha256 of docker images by [Kristof Mattei](https://github.com/kristof-mattei) ([`659aadd`](https://github.com/kristof-mattei/docker-dns-rs/commit/659aadd292af52bade19aeebc00747c8ee3c808d))
- Grcov intstead of tarpaulin by [Kristof Mattei](https://github.com/kristof-mattei) ([`d8f1fe1`](https://github.com/kristof-mattei/docker-dns-rs/commit/d8f1fe173d6fe3efaa5aa2bb77ae0d988296c51b))
- Filename was wrong + comment update + rust-version bump by [Kristof Mattei](https://github.com/kristof-mattei) ([`4371418`](https://github.com/kristof-mattei/docker-dns-rs/commit/4371418d7fd70cd8faaee6d77b98c932905339b5))
- Corrected title by [Kristof Mattei](https://github.com/kristof-mattei) ([`b3b0cb6`](https://github.com/kristof-mattei/docker-dns-rs/commit/b3b0cb62e4b96f95daef20bc0d1ec6143e5d2e97))
- Merge steps for testbased coverage by [Kristof Mattei](https://github.com/kristof-mattei) ([`a7b74e1`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7b74e1637ac50f4165507f491278386cb986244))
- Install llvm tools by [Kristof Mattei](https://github.com/kristof-mattei) ([`3d5b63b`](https://github.com/kristof-mattei/docker-dns-rs/commit/3d5b63b77c7c0b431c4f547c7b429a5266703637))
- Typo in env variable by [Kristof Mattei](https://github.com/kristof-mattei) ([`d4e47fa`](https://github.com/kristof-mattei/docker-dns-rs/commit/d4e47faa41b598137d3e60418a7f4d9d8f8a0921))
- Code climate test reporter by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c58b72`](https://github.com/kristof-mattei/docker-dns-rs/commit/9c58b72f8b04698b8ef901e4e19ae642f3c99e8e))
- Use correct subcommand by [Kristof Mattei](https://github.com/kristof-mattei) ([`96fa7aa`](https://github.com/kristof-mattei/docker-dns-rs/commit/96fa7aa0d712a2d8feb188ad28587b5f0e697de1))
- Remove dependency on build to run on main by [Kristof Mattei](https://github.com/kristof-mattei) ([`0a6b0c6`](https://github.com/kristof-mattei/docker-dns-rs/commit/0a6b0c66405b44a17ba512cb8f56f64ee4420c9f))
- Tag -> sha by [Kristof Mattei](https://github.com/kristof-mattei) ([`7be092d`](https://github.com/kristof-mattei/docker-dns-rs/commit/7be092dfdf25244113b8695cf94e7edae3a4ec23))
- Filter out lcov by [Kristof Mattei](https://github.com/kristof-mattei) ([`60e9e4e`](https://github.com/kristof-mattei/docker-dns-rs/commit/60e9e4eb97e40080a4c4ec563c27675404e370a9))
- Also keep tests by [Kristof Mattei](https://github.com/kristof-mattei) ([`a746b08`](https://github.com/kristof-mattei/docker-dns-rs/commit/a746b08a460aafa5b984303dc4527ef0046dcbe8))
- Add linebreak by [Kristof Mattei](https://github.com/kristof-mattei) ([`4712a1f`](https://github.com/kristof-mattei/docker-dns-rs/commit/4712a1f6df2e3005b70e49cc4d6a097d0645a455))
- Set code climate filter by [Kristof Mattei](https://github.com/kristof-mattei) ([`e171505`](https://github.com/kristof-mattei/docker-dns-rs/commit/e17150556571145f9295d3f6ed46eb372485b262))
- No need to bring in action just for this by [Kristof Mattei](https://github.com/kristof-mattei) ([`faa92dc`](https://github.com/kristof-mattei/docker-dns-rs/commit/faa92dc31731b248339b30e9c2c583164f37afce))
- Removed spaces by [Kristof Mattei](https://github.com/kristof-mattei) ([`15a0f18`](https://github.com/kristof-mattei/docker-dns-rs/commit/15a0f18752a64ce109f269bd8eb362334982b327))
- Auto dependabot merge by [Kristof Mattei](https://github.com/kristof-mattei) ([`cdc772a`](https://github.com/kristof-mattei/docker-dns-rs/commit/cdc772a475f030e5135f22ced30af4a74129b8b2))
- Ignore merge commit linting by [Kristof Mattei](https://github.com/kristof-mattei) ([`314180a`](https://github.com/kristof-mattei/docker-dns-rs/commit/314180a6a826335dfab4d4425fc29b474871ab33))
- Instrument coverage is stable! by [Kristof Mattei](https://github.com/kristof-mattei) ([`cd2a8e6`](https://github.com/kristof-mattei/docker-dns-rs/commit/cd2a8e618131056b33df7711cac1da6d7e267e9c))
- Switch to auto config by [Kristof Mattei](https://github.com/kristof-mattei) ([`71ec2d9`](https://github.com/kristof-mattei/docker-dns-rs/commit/71ec2d96c2778dc3c8c9359840b7c43f18323f44))
- Remove fixes by [Kristof Mattei](https://github.com/kristof-mattei) ([`e90953e`](https://github.com/kristof-mattei/docker-dns-rs/commit/e90953e4eba7037818de69e8067faa244f6259a0))
- Add user by [Kristof Mattei](https://github.com/kristof-mattei) ([`4e414de`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e414de196055df363eb355b100ba5d6e7cb4a06))
- Set the right user by [Kristof Mattei](https://github.com/kristof-mattei) ([`c82af71`](https://github.com/kristof-mattei/docker-dns-rs/commit/c82af712a81c84e773764916c281274377d150e0))
- Set permissions by [Kristof Mattei](https://github.com/kristof-mattei) ([`d3c9dcf`](https://github.com/kristof-mattei/docker-dns-rs/commit/d3c9dcfea41224b596e87672338c66bf5f98f78e))
- Try centralized renovate config by [Kristof Mattei](https://github.com/kristof-mattei) ([`973829b`](https://github.com/kristof-mattei/docker-dns-rs/commit/973829b723a20cdd4b5c5f9d0bf3477cc8d421e2))
- Download binstall to /tmp to avoid additional untracked files by [Kristof Mattei](https://github.com/kristof-mattei) ([`eb3d325`](https://github.com/kristof-mattei/docker-dns-rs/commit/eb3d3252dabeeb48c960995a46bb13b4df71796d))
- Binstall now wants stuff with a capital by [Kristof Mattei](https://github.com/kristof-mattei) ([`4e862db`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e862dbb4fcd5577e2ab36ebf2ba3ceb755eb122))
- Don't copy paste by [Kristof Mattei](https://github.com/kristof-mattei) ([`d9ed65e`](https://github.com/kristof-mattei/docker-dns-rs/commit/d9ed65e9c1ac8e3ffd77a33f5f0956637ee90302))
- Lowercase package fmt by [Kristof Mattei](https://github.com/kristof-mattei) ([`d464837`](https://github.com/kristof-mattei/docker-dns-rs/commit/d4648375d819651c86216d8b2d3f511622f91d82))
- Fix schema by [Kristof Mattei](https://github.com/kristof-mattei) ([`2363092`](https://github.com/kristof-mattei/docker-dns-rs/commit/23630924a373ca06ffed352f8574516afb7e0cda))
- Don't require reviews by [Kristof Mattei](https://github.com/kristof-mattei) ([`921c419`](https://github.com/kristof-mattei/docker-dns-rs/commit/921c4193b6dd2b37af2487072117c7586bbc37c3))
- Force signed commits by [Kristof Mattei](https://github.com/kristof-mattei) ([`9c408fd`](https://github.com/kristof-mattei/docker-dns-rs/commit/9c408fdef65a9dbe2599402b5654de69ed9cfbcc))
- Update rules by [Kristof Mattei](https://github.com/kristof-mattei) ([`db556a8`](https://github.com/kristof-mattei/docker-dns-rs/commit/db556a800db25f534302a594a120632d709b8a2f))
- Set the correct tag by [Kristof Mattei](https://github.com/kristof-mattei) ([`273291f`](https://github.com/kristof-mattei/docker-dns-rs/commit/273291fe484addf894f8ddc3c13889b140389103))
- Deny stuff, nobody reads warnings by [Kristof Mattei](https://github.com/kristof-mattei) ([`20a9980`](https://github.com/kristof-mattei/docker-dns-rs/commit/20a998015fee19324cf08f8893bb260c69aff3a3))
- Semgrep from container by [Kristof Mattei](https://github.com/kristof-mattei) ([`de3c82d`](https://github.com/kristof-mattei/docker-dns-rs/commit/de3c82ddb3ec7fc91b63376ab3db0dfcbd6cfd48))
- Set tag & sha256 by [Kristof Mattei](https://github.com/kristof-mattei) ([`7b6e267`](https://github.com/kristof-mattei/docker-dns-rs/commit/7b6e267179f85e2615185826d42f1ac74b1cb14d))
- Group imports by [Kristof Mattei](https://github.com/kristof-mattei) ([`a561eab`](https://github.com/kristof-mattei/docker-dns-rs/commit/a561eabca180fbdebe301f830f2bcd3139887134))
- Quotes by [Kristof Mattei](https://github.com/kristof-mattei) ([`91c129c`](https://github.com/kristof-mattei/docker-dns-rs/commit/91c129c1d09e29453c37024514cfdda0b3407c87))
- Comment out nightly function, add match | by [Kristof Mattei](https://github.com/kristof-mattei) ([`d0c9366`](https://github.com/kristof-mattei/docker-dns-rs/commit/d0c936698945e3733e598e229ba117b44557d822))
- No leading pipes by [Kristof Mattei](https://github.com/kristof-mattei) ([`1010233`](https://github.com/kristof-mattei/docker-dns-rs/commit/101023383a45998b4e0ed2a1dbd86f5681f7a73f))
- Correct cocogitto again with binstall by [Kristof Mattei](https://github.com/kristof-mattei) ([`6d58aa7`](https://github.com/kristof-mattei/docker-dns-rs/commit/6d58aa766b57ca79248ddfffaa2e405efda60fb2))
- Google -> probot by [Kristof Mattei](https://github.com/kristof-mattei) ([`23ac95c`](https://github.com/kristof-mattei/docker-dns-rs/commit/23ac95cd6c81f0b0f32accf434f4a50d5c48e65b))
- Allow overrides by [Kristof Mattei](https://github.com/kristof-mattei) ([`33769f0`](https://github.com/kristof-mattei/docker-dns-rs/commit/33769f0d2f9451e5411470dc2dfc3b278b036229))
- Add other settings by [Kristof Mattei](https://github.com/kristof-mattei) ([`f520994`](https://github.com/kristof-mattei/docker-dns-rs/commit/f520994518d0f5e13e59ec7c593c76da65062b02))
- Set-output is deprecated by [Kristof Mattei](https://github.com/kristof-mattei) ([`8b69dd4`](https://github.com/kristof-mattei/docker-dns-rs/commit/8b69dd437a5cec1f3dd7e256be22658338bcbb03))
- Set correct nextest config by [Kristof Mattei](https://github.com/kristof-mattei) ([`2447503`](https://github.com/kristof-mattei/docker-dns-rs/commit/2447503724f960fb66a723705e52810e169ae2aa))
- Use up to date action by [Kristof Mattei](https://github.com/kristof-mattei) ([`47190c9`](https://github.com/kristof-mattei/docker-dns-rs/commit/47190c9524d3029fe2a3dedc570e1b88d2f63105))
- Separate before and after cache by [Kristof Mattei](https://github.com/kristof-mattei) ([`82f9775`](https://github.com/kristof-mattei/docker-dns-rs/commit/82f97756352773948e9a4572f2740831d5bf9f2c))
- Settings by [Kristof Mattei](https://github.com/kristof-mattei) ([`769ba7d`](https://github.com/kristof-mattei/docker-dns-rs/commit/769ba7d6fab0e5833e503b669531a1c9018c15a6))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) ([`a6c47ee`](https://github.com/kristof-mattei/docker-dns-rs/commit/a6c47ee700414a12bb6ee60a8a3d9bcdd28b7194))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) ([`f71fbed`](https://github.com/kristof-mattei/docker-dns-rs/commit/f71fbed5f1ac288c4d25462fbcd013dcca7a9ba0))
- Snake in comments is causing parsing failures by [Kristof Mattei](https://github.com/kristof-mattei) ([`69d278d`](https://github.com/kristof-mattei/docker-dns-rs/commit/69d278dee797be71e67582b6ac0275853d1f5898))
- Use cocogitto bump, and support no new version generated by [Kristof Mattei](https://github.com/kristof-mattei) ([`68a37df`](https://github.com/kristof-mattei/docker-dns-rs/commit/68a37dfdadd533d41497cdfed2cdff70716df06e))
- Prevent cog throwing an error which causes script termination by [Kristof Mattei](https://github.com/kristof-mattei) ([`a0e6468`](https://github.com/kristof-mattei/docker-dns-rs/commit/a0e6468e9491beccaed2ac227f9f6c93bec69bc4))
- Set latest tag by [Kristof Mattei](https://github.com/kristof-mattei) ([`1870e1d`](https://github.com/kristof-mattei/docker-dns-rs/commit/1870e1da3545c8fee6f6026ba6cece373316c1c4))
- Switch to editorconfig by [Kristof Mattei](https://github.com/kristof-mattei) ([`02402b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/02402b75b91fc52f36a1140d67f95460670a5f11))
- Allow uninlined format args by [Kristof Mattei](https://github.com/kristof-mattei) ([`203df05`](https://github.com/kristof-mattei/docker-dns-rs/commit/203df05f519b8fa8d6f0f89044320194726ed5ca))
- Add update script by [Kristof Mattei](https://github.com/kristof-mattei) ([`bb08a31`](https://github.com/kristof-mattei/docker-dns-rs/commit/bb08a315ab8b2269cc5d848c821a75b1ad79e97d))
- Make clippy more annoying by [Kristof Mattei](https://github.com/kristof-mattei) ([`af9bc12`](https://github.com/kristof-mattei/docker-dns-rs/commit/af9bc12597c1236c3a642570c3c4fb526f5668b1))
- Hack version (?) by [Kristof Mattei](https://github.com/kristof-mattei) ([`58ff338`](https://github.com/kristof-mattei/docker-dns-rs/commit/58ff338a043dc581440936114e8e0005a00a938c))
- Remove version, doesn't work for container > image by [Kristof Mattei](https://github.com/kristof-mattei) ([`2ef1e88`](https://github.com/kristof-mattei/docker-dns-rs/commit/2ef1e883d0411aeaad4d0ea9e4a925bcd73a4ac1))
- Set rangeStrategy by [Kristof Mattei](https://github.com/kristof-mattei) ([`752da2c`](https://github.com/kristof-mattei/docker-dns-rs/commit/752da2c3898fddaa537083430da3d0fd31d5a5cd))
- Unset rangeStrategy, move to the renovate base config by [Kristof Mattei](https://github.com/kristof-mattei) ([`2dae343`](https://github.com/kristof-mattei/docker-dns-rs/commit/2dae3431cfeda8a8ef5c6b78a69f0e32b02db894))
- Editorconfig settings for shell files by [Kristof Mattei](https://github.com/kristof-mattei) ([`72d74b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/72d74b755522d30b07a00202ddf6e23138a9b1cb))
- Pin clippy by [Kristof Mattei](https://github.com/kristof-mattei) ([`bd33a24`](https://github.com/kristof-mattei/docker-dns-rs/commit/bd33a2469072c2430b02694ebfe406f956de3862))
- Yeet code climate by [Kristof Mattei](https://github.com/kristof-mattei) ([`0ff8087`](https://github.com/kristof-mattei/docker-dns-rs/commit/0ff8087a8aca74832292d787329cb2c30d3cddb7))
- Lock down with version and digest by [Kristof Mattei](https://github.com/kristof-mattei) ([`ea6cda5`](https://github.com/kristof-mattei/docker-dns-rs/commit/ea6cda5aff2e89af491654668c95edef6231898c))
- More formatting enforcement by [Kristof Mattei](https://github.com/kristof-mattei) ([`4825d45`](https://github.com/kristof-mattei/docker-dns-rs/commit/4825d45eac04d98c8b20870657fb8346ef5636a3))
- Allow for building / not building docker container by [Kristof Mattei](https://github.com/kristof-mattei) ([`9a91217`](https://github.com/kristof-mattei/docker-dns-rs/commit/9a91217a67620dcae3d4a9dbe5f71712c97aa03c))
- Ascii idents only to prevent idents starting with characters my keyboard can't handle by [Kristof Mattei](https://github.com/kristof-mattei) ([`0b7f646`](https://github.com/kristof-mattei/docker-dns-rs/commit/0b7f6469dbd30ad44508f836277282860cad6cbd))
- Allow disable container retagging by [Kristof Mattei](https://github.com/kristof-mattei) ([`8e39b39`](https://github.com/kristof-mattei/docker-dns-rs/commit/8e39b39694931df1716d2b79dafcfd7348de04f0))
- Updated cache ids by [Kristof Mattei](https://github.com/kristof-mattei) ([`75f6e51`](https://github.com/kristof-mattei/docker-dns-rs/commit/75f6e51d56f491eabd2038688a4348f421eaad34))
- Comment indent by [Kristof Mattei](https://github.com/kristof-mattei) ([`aff7168`](https://github.com/kristof-mattei/docker-dns-rs/commit/aff7168b45600424fed73fb582001cf55c2e2cd3))
- Don't retag when we don't build a container by [Kristof Mattei](https://github.com/kristof-mattei) ([`fe1a006`](https://github.com/kristof-mattei/docker-dns-rs/commit/fe1a006c3d9e9d95f0d8cef01555d3a4c303e92a))
- Set maximum backtrace by [Kristof Mattei](https://github.com/kristof-mattei) ([`cd44fe2`](https://github.com/kristof-mattei/docker-dns-rs/commit/cd44fe2ab070d930dea9b1040a5e57ec9276ed34))
- Also do RUST_BACKTRACE=full for debugging by [Kristof Mattei](https://github.com/kristof-mattei) ([`fde9619`](https://github.com/kristof-mattei/docker-dns-rs/commit/fde9619668b4eb33ad41e0265c8ff5cae164001e))
- Build all with tests too by [Kristof Mattei](https://github.com/kristof-mattei) ([`2fdf062`](https://github.com/kristof-mattei/docker-dns-rs/commit/2fdf062917c86c9ffebbd81b3b9bb8720aa841ef))
- Trace for all, not just the app by [Kristof Mattei](https://github.com/kristof-mattei) ([`e92d8c0`](https://github.com/kristof-mattei/docker-dns-rs/commit/e92d8c04661c0a06a6932a701ba7fc4e0f731fc2))
- Default is to use color-eyre by [Kristof Mattei](https://github.com/kristof-mattei) ([`9ec7951`](https://github.com/kristof-mattei/docker-dns-rs/commit/9ec795182352fc168b18cd5a9fd623b1930494f3))
- Trace for run and test by [Kristof Mattei](https://github.com/kristof-mattei) ([`57bb0f1`](https://github.com/kristof-mattei/docker-dns-rs/commit/57bb0f18bcf3c360eca25ee5aeeb61ac37000d46))
- Add update-name script by [Kristof Mattei](https://github.com/kristof-mattei) ([`57e5023`](https://github.com/kristof-mattei/docker-dns-rs/commit/57e502335d9e4f409054ed5ecfb7d1ad8ab1d2d9))
- Coveralls as CodeCov keeps on failing by [Kristof Mattei](https://github.com/kristof-mattei) ([`fab1710`](https://github.com/kristof-mattei/docker-dns-rs/commit/fab171080b3de6c51c4bc7531699841534366f8a))
- Specify version, Renovate will pin it by [Kristof Mattei](https://github.com/kristof-mattei) ([`2a44ecb`](https://github.com/kristof-mattei/docker-dns-rs/commit/2a44ecbc3cbca50f1fddaf65ec4633b762384ef1))
- Make BUILD_DOCKER_CONTAINER configurable from variables by [Kristof Mattei](https://github.com/kristof-mattei) ([`5ab39f5`](https://github.com/kristof-mattei/docker-dns-rs/commit/5ab39f5f95c94aec0291d15c83e10f466fa659e4))
- Env -> vars by [Kristof Mattei](https://github.com/kristof-mattei) ([`a4ef4d5`](https://github.com/kristof-mattei/docker-dns-rs/commit/a4ef4d59898bea126c2531a76799c0ba557ff2c7))
- Get application name automatically by [Kristof Mattei](https://github.com/kristof-mattei) ([`5f71149`](https://github.com/kristof-mattei/docker-dns-rs/commit/5f71149c9c86a79155fe7180c8fc7e154febbca3))
- Remove unneeded newline by [Kristof Mattei](https://github.com/kristof-mattei) ([`4a3fe57`](https://github.com/kristof-mattei/docker-dns-rs/commit/4a3fe575e0eb6d3a254a5041ccba662ddcbcbdcd))
- We don't use .idea config by [Kristof Mattei](https://github.com/kristof-mattei) ([`4d22e96`](https://github.com/kristof-mattei/docker-dns-rs/commit/4d22e96241230cf0406dfc2cb3199b38acd2bad3))
- Better defaults by [Kristof Mattei](https://github.com/kristof-mattei) ([`0c8b4a7`](https://github.com/kristof-mattei/docker-dns-rs/commit/0c8b4a74b7e969af7b5b696ba9300b0b6cd31a85))
- Consolidate clippy & rust config on top of main, all the rest causes duplication by [Kristof Mattei](https://github.com/kristof-mattei) ([`e158e41`](https://github.com/kristof-mattei/docker-dns-rs/commit/e158e41a05171aadc4a36bed4f40685e9f15a8fc))
- Don't show progress by [Kristof Mattei](https://github.com/kristof-mattei) ([`2be0887`](https://github.com/kristof-mattei/docker-dns-rs/commit/2be088747fc874dad816ed60d0e49dbf3390e0bb))
- Workflow_dispatch does not take a branch by [Kristof Mattei](https://github.com/kristof-mattei) ([`7cb9b28`](https://github.com/kristof-mattei/docker-dns-rs/commit/7cb9b2833bc904c936e96cb57d091262d3246933))
- Fix new version by [Kristof Mattei](https://github.com/kristof-mattei) ([`ef697ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/ef697abfef681fa7d69f7baa93c9c76b77b3548c))
- Add placeholder for env variable by [Kristof Mattei](https://github.com/kristof-mattei) ([`4bb5340`](https://github.com/kristof-mattei/docker-dns-rs/commit/4bb534066cf1c3471e352cc5c8eb80ea3af113d5))
- Docker-dns-rs initial commit by [Kristof Mattei](https://github.com/kristof-mattei) ([`c954bca`](https://github.com/kristof-mattei/docker-dns-rs/commit/c954bca9d86e21fd8698fe4d99cea5fd557da4c0))
- Use Name instead of string, only need to parse once by [Kristof Mattei](https://github.com/kristof-mattei) in [#38](https://github.com/kristof-mattei/docker-dns-rs/pull/38) ([`40aa4da`](https://github.com/kristof-mattei/docker-dns-rs/commit/40aa4da5ce3226f21ff636587af5da20f7d11b6a))
- Move semantic-release config file as per https://github.com/semantic-release/semantic-release/releases/tag/v23.0.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`e77b9d1`](https://github.com/kristof-mattei/docker-dns-rs/commit/e77b9d10a3019ff3c00f28ed49eb6cf4faeb5f1c))
- Mixed up config name order by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`6976f89`](https://github.com/kristof-mattei/docker-dns-rs/commit/6976f89fbd6f5774047fa42c1dff717e2a37e0e5))
- Simplified tags by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`5c2e4f9`](https://github.com/kristof-mattei/docker-dns-rs/commit/5c2e4f911c20a994d2c70cbb9105e1ebb156c6ae))
- Cleanup by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`80a9dda`](https://github.com/kristof-mattei/docker-dns-rs/commit/80a9dda3495b1f1142304906a9246b8f6072c0ec))
- Don't set shell, not needed in semgrep container by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`de4ab4c`](https://github.com/kristof-mattei/docker-dns-rs/commit/de4ab4c42e490e7e5a5ce2a6af342659f9ef3a49))
- Separate scan and fixup, as the scan container doesn't have bash / jq anymore by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`4e59581`](https://github.com/kristof-mattei/docker-dns-rs/commit/4e595812651951b3e762d8abe0ef7dac61ff6156))
- Only upload sarif file itself by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`0629d45`](https://github.com/kristof-mattei/docker-dns-rs/commit/0629d45d07730960d087feed26c941ee1d7fa0a6))
- Set unpack folder, not filepath by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`3612966`](https://github.com/kristof-mattei/docker-dns-rs/commit/36129662df205055eedb8fd73e62a4dbeb08e323))
- Platform name by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`d8cf974`](https://github.com/kristof-mattei/docker-dns-rs/commit/d8cf9747ae7b1c14fa7f70b1f7f612d342d1e31a))
- Filepaths were wrong by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`6d1f131`](https://github.com/kristof-mattei/docker-dns-rs/commit/6d1f131d50f29b4e9f58a3ab29cc83da7dd3c0e2))
- Use artifact v4 settings by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`d8c091d`](https://github.com/kristof-mattei/docker-dns-rs/commit/d8c091de62781eac1789ad4a11889e3fa4559414))
- Correctly build musl by [Kristof Mattei](https://github.com/kristof-mattei) in [#296](https://github.com/kristof-mattei/docker-dns-rs/pull/296) ([`c712945`](https://github.com/kristof-mattei/docker-dns-rs/commit/c7129451d3a7618b0304bcf78471f5fd14811bf2))
- Try something else by [Kristof Mattei](https://github.com/kristof-mattei) in [#297](https://github.com/kristof-mattei/docker-dns-rs/pull/297) ([`0efe974`](https://github.com/kristof-mattei/docker-dns-rs/commit/0efe9741d77cf9f7ca93f38255aa91e7dcf670af))
- Report tests to codecov for tracking by [Kristof Mattei](https://github.com/kristof-mattei) in [#544](https://github.com/kristof-mattei/docker-dns-rs/pull/544) ([`cc1ccdd`](https://github.com/kristof-mattei/docker-dns-rs/commit/cc1ccdd729170ab4f8fddc1660911caf587fc3ad))
- Revert once_cell 1.20.0 to 1.19.0 as it was yanked, renovate SHOULD do this, but it doesn't work by [Kristof Mattei](https://github.com/kristof-mattei) ([`a29b303`](https://github.com/kristof-mattei/docker-dns-rs/commit/a29b30386dbba5e4b6df3c09e730aa87f3fba98b))
- Allow multiple versions of wasi by [Kristof Mattei](https://github.com/kristof-mattei) ([`7183d97`](https://github.com/kristof-mattei/docker-dns-rs/commit/7183d9758d5ca0cea6d4be61440977d01fd161b4))
- Prettier 3.41.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`64aa76c`](https://github.com/kristof-mattei/docker-dns-rs/commit/64aa76cc522d7ee28a38bfffee53dc789abe4c12))
- Restore needed workflows by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`72180e8`](https://github.com/kristof-mattei/docker-dns-rs/commit/72180e8239e1a85a892f7713d8986bb9ad34f55c))
- Build container from scratch by [Kristof Mattei](https://github.com/kristof-mattei) in [#822](https://github.com/kristof-mattei/docker-dns-rs/pull/822) ([`250217a`](https://github.com/kristof-mattei/docker-dns-rs/commit/250217a80fa10d152f21f31c6031ce45039b32ce))
- Remove unneeded conversion by [Kristof Mattei](https://github.com/kristof-mattei) in [#824](https://github.com/kristof-mattei/docker-dns-rs/pull/824) ([`9767df7`](https://github.com/kristof-mattei/docker-dns-rs/commit/9767df7942575ac09ea1381966682b2f96931616))
- Remove @actions/tool-cache by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`3889143`](https://github.com/kristof-mattei/docker-dns-rs/commit/3889143b5e053e5d63835407138decb395314a13))
- Set fqdn for base domain, reduced logging by [Kristof Mattei](https://github.com/kristof-mattei) in [#953](https://github.com/kristof-mattei/docker-dns-rs/pull/953) ([`b1dd37d`](https://github.com/kristof-mattei/docker-dns-rs/commit/b1dd37df5b9aff60b449159f583a22d0eb59356b))
- Start tracking lldb debug helper by [Kristof Mattei](https://github.com/kristof-mattei) in [#954](https://github.com/kristof-mattei/docker-dns-rs/pull/954) ([`b662ffa`](https://github.com/kristof-mattei/docker-dns-rs/commit/b662ffa8c38b08c5f3d276e6e58646013a051efd))
- Rename functionality now rebuilds recordset, so the returned value is correct by [Kristof Mattei](https://github.com/kristof-mattei) in [#955](https://github.com/kristof-mattei/docker-dns-rs/pull/955) ([`15cbe46`](https://github.com/kristof-mattei/docker-dns-rs/commit/15cbe46381e4e3252f6398fe714c28d35dcfa9ed))

### 🧪 Testing

- Sign with GPG signature by [Kristof Mattei](https://github.com/kristof-mattei) ([`979cd32`](https://github.com/kristof-mattei/docker-dns-rs/commit/979cd322c6433c7f9200ed36c0deb84ab02b0706))
- Sign with GPG signature by [Kristof Mattei](https://github.com/kristof-mattei) ([`63d0aa2`](https://github.com/kristof-mattei/docker-dns-rs/commit/63d0aa281c26653cb62b1e7416fc047fe72c589a))
- Flow by [Kristof Mattei](https://github.com/kristof-mattei) ([`9e940fb`](https://github.com/kristof-mattei/docker-dns-rs/commit/9e940fbe55fa07e3b24358b023720ba2d73d8c86))
- Print changelog.md by [Kristof Mattei](https://github.com/kristof-mattei) ([`ce90089`](https://github.com/kristof-mattei/docker-dns-rs/commit/ce900894ee712c58c14955ec4bfa9b90b0c050e8))
- Failure test by [Kristof Mattei](https://github.com/kristof-mattei) ([`fc23c01`](https://github.com/kristof-mattei/docker-dns-rs/commit/fc23c01aee19e787bf952f9ce9b2205e62ff15cc))
- Trigger build by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`8ea2267`](https://github.com/kristof-mattei/docker-dns-rs/commit/8ea226738eb615fce0abdffc37ef8cd01c6fabe6))

### ⚙️ Miscellaneous Tasks

- *(version)* V1.2.0 by [github\-actions](https://github.com/invalid-email-address) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`1dbbec6`](https://github.com/kristof-mattei/docker-dns-rs/commit/1dbbec608864c5cb559a90d8904996011daef52c))
- *(version)* V0.1.0 by [github\-actions](https://github.com/invalid-email-address) ([`0584d46`](https://github.com/kristof-mattei/docker-dns-rs/commit/0584d467b25129a86181c8579d96fadf50d4e98f))
- Copy tags with docker tags again by [Kristof Mattei](https://github.com/kristof-mattei) ([`8ffcf1e`](https://github.com/kristof-mattei/docker-dns-rs/commit/8ffcf1ed1de7a080abcea97328b049bf909a1dba))
- Spelling correction by [Kristof Mattei](https://github.com/kristof-mattei) ([`78e52a8`](https://github.com/kristof-mattei/docker-dns-rs/commit/78e52a882d3cc7e22e17e4457e870f9b3b7534d2))
- Removed unneeded print by [Kristof Mattei](https://github.com/kristof-mattei) ([`045ea6c`](https://github.com/kristof-mattei/docker-dns-rs/commit/045ea6c8ecceed3918dd2c5307cbae9e56ff1864))
- Added comment for future me <insert 88mph joke> by [Kristof Mattei](https://github.com/kristof-mattei) ([`1c4c032`](https://github.com/kristof-mattei/docker-dns-rs/commit/1c4c0321a161d6719796b0724a13eb754b2125c8))
- Renamed files by [Kristof Mattei](https://github.com/kristof-mattei) ([`e34981a`](https://github.com/kristof-mattei/docker-dns-rs/commit/e34981a3a8506a261ad818f45ea726e3d2e20e7c))
- Debugging changelog printing issues by [Kristof Mattei](https://github.com/kristof-mattei) ([`cf9a3de`](https://github.com/kristof-mattei/docker-dns-rs/commit/cf9a3de23bf33ea746cd56d0c50b15b3825aca52))
- Fix linebreaks by [Kristof Mattei](https://github.com/kristof-mattei) ([`25900e3`](https://github.com/kristof-mattei/docker-dns-rs/commit/25900e3490df1800b89ed40ad727f64a74ef8252))
- Forgot dependency by [Kristof Mattei](https://github.com/kristof-mattei) ([`24064f8`](https://github.com/kristof-mattei/docker-dns-rs/commit/24064f83d4cb48e7b908485d1a1c0104e6b07bc4))
- Fix space by [Kristof Mattei](https://github.com/kristof-mattei) ([`023334b`](https://github.com/kristof-mattei/docker-dns-rs/commit/023334b405aabed437cbb00a6f9152f259f30830))
- Added final step by [Kristof Mattei](https://github.com/kristof-mattei) ([`ea08b74`](https://github.com/kristof-mattei/docker-dns-rs/commit/ea08b74d52466ba5ae07af106737e036b27ce0b1))
- Update README.md by [Kristof Mattei](https://github.com/kristof-mattei) ([`f043d40`](https://github.com/kristof-mattei/docker-dns-rs/commit/f043d40421a8e5836e2b18711e751965e67103ae))
- Updated name everywhere by [Kristof Mattei](https://github.com/kristof-mattei) ([`e0da1df`](https://github.com/kristof-mattei/docker-dns-rs/commit/e0da1dfbaab56c5bfe15145abab04ddfbd05539c))
- Bumped rust numbers everywhere by [Kristof Mattei](https://github.com/kristof-mattei) ([`a0577b5`](https://github.com/kristof-mattei/docker-dns-rs/commit/a0577b5c76c2c590f7ec371dab5669b648b31bf9))
- Fixed name by [Kristof Mattei](https://github.com/kristof-mattei) ([`eb13981`](https://github.com/kristof-mattei/docker-dns-rs/commit/eb13981ac036fa28dfe7f8df5665d28ef071aab2))
- Consolidated npm usage by [Kristof Mattei](https://github.com/kristof-mattei) ([`146c18f`](https://github.com/kristof-mattei/docker-dns-rs/commit/146c18fa3ddc6c63cd2fa1e32a9cfefaf346ffa2))
- Cleanup un-used script by [Kristof Mattei](https://github.com/kristof-mattei) ([`e8ab324`](https://github.com/kristof-mattei/docker-dns-rs/commit/e8ab3245bc3ac74a7bd96844047c68ee789f18b4))
- Foundation for correct version numbers by [Kristof Mattei](https://github.com/kristof-mattei) ([`82fe6c5`](https://github.com/kristof-mattei/docker-dns-rs/commit/82fe6c562db8fcc81eed9ff614346e1dcb6ca8e3))
- Set version number of Rust binary at build time by [Kristof Mattei](https://github.com/kristof-mattei) ([`5746431`](https://github.com/kristof-mattei/docker-dns-rs/commit/57464314eadd600e6ceb395041d8ba6f33c3afb5))
- Reduce unneeded builds by [Kristof Mattei](https://github.com/kristof-mattei) ([`ed49297`](https://github.com/kristof-mattei/docker-dns-rs/commit/ed49297faf6c0300cbfe42ae5b4b5d7fcfbbf091))
- Add dry-run to make sure we don't publish preemptively by [Kristof Mattei](https://github.com/kristof-mattei) ([`5285cee`](https://github.com/kristof-mattei/docker-dns-rs/commit/5285cee32977ef1ada378dc306c20b9c5f08ccb5))
- Ensure checkout so that we have a package-lock by [Kristof Mattei](https://github.com/kristof-mattei) ([`4eeb52e`](https://github.com/kristof-mattei/docker-dns-rs/commit/4eeb52e02e4eb3c18f39edadbdafe4ed3b47b2fb))
- Remove spurious ) by [Kristof Mattei](https://github.com/kristof-mattei) ([`5a81c7e`](https://github.com/kristof-mattei/docker-dns-rs/commit/5a81c7e34b0dbe620524c8399eb6a4f56083084c))
- I used the wrong script by [Kristof Mattei](https://github.com/kristof-mattei) ([`7dcc44d`](https://github.com/kristof-mattei/docker-dns-rs/commit/7dcc44d2c43e506d4b436c1fdf43bd9cabf3da33))
- Flip aroud switches until we find the right combination by [Kristof Mattei](https://github.com/kristof-mattei) ([`1c225f6`](https://github.com/kristof-mattei/docker-dns-rs/commit/1c225f6c17d71594ab8fbb751d5de52df0d821d1))
- Hack the semantic-release by [Kristof Mattei](https://github.com/kristof-mattei) ([`65bd2eb`](https://github.com/kristof-mattei/docker-dns-rs/commit/65bd2ebb3aeea525700fab234db4499581e11fa8))
- Semantic-release doesn't like refs/pulls/12/merge, surrounding with quotes to test by [Kristof Mattei](https://github.com/kristof-mattei) ([`c3acbf5`](https://github.com/kristof-mattei/docker-dns-rs/commit/c3acbf55e23ecd55e4d280efdfc3bb1d7ccfa834))
- Just trying to get  this to work by [Kristof Mattei](https://github.com/kristof-mattei) ([`b5478dd`](https://github.com/kristof-mattei/docker-dns-rs/commit/b5478dd32304377204c6d7b8960ac877f5af19f4))
- Can't go without --no-ci by [Kristof Mattei](https://github.com/kristof-mattei) ([`29fbe92`](https://github.com/kristof-mattei/docker-dns-rs/commit/29fbe92afa714985de7f0c6fc8c779a8caaeca04))
- Try get last tag by [Kristof Mattei](https://github.com/kristof-mattei) ([`a37253e`](https://github.com/kristof-mattei/docker-dns-rs/commit/a37253eb904612f60e0a6e4ea2a891cf7a76e051))
- Removed duplicate version id by [Kristof Mattei](https://github.com/kristof-mattei) ([`97ee09a`](https://github.com/kristof-mattei/docker-dns-rs/commit/97ee09a29da6ccedb4591b9cd91d1520506cad58))
- Better way to check out the head? by [Kristof Mattei](https://github.com/kristof-mattei) ([`04c1587`](https://github.com/kristof-mattei/docker-dns-rs/commit/04c1587aea423444d50b9b63ebd78a74b5ec895c))
- Work around semantic-release restrictions by [Kristof Mattei](https://github.com/kristof-mattei) ([`63a6315`](https://github.com/kristof-mattei/docker-dns-rs/commit/63a63159018ab9b7806dd669768fcfdc06f6c6b1))
- Hack around semantic-release some more by [Kristof Mattei](https://github.com/kristof-mattei) ([`3bd1a9c`](https://github.com/kristof-mattei/docker-dns-rs/commit/3bd1a9c0f70f33abdc0f51b68ddb6b02cfa298af))
- Wrong script name by [Kristof Mattei](https://github.com/kristof-mattei) ([`517cb82`](https://github.com/kristof-mattei/docker-dns-rs/commit/517cb822538623679fcd57d5aaba79317038ee97))
- Skip tag, we don't want to give this one rights to push by [Kristof Mattei](https://github.com/kristof-mattei) ([`278546c`](https://github.com/kristof-mattei/docker-dns-rs/commit/278546c990fc0937d60403b661ac555cee8a966d))
- Give more permissions for dry-run by [Kristof Mattei](https://github.com/kristof-mattei) ([`1d5cbf0`](https://github.com/kristof-mattei/docker-dns-rs/commit/1d5cbf0ba44ead2afaa0e94bf967155758e8577d))
- Testing new flow by [Kristof Mattei](https://github.com/kristof-mattei) ([`8d9c25a`](https://github.com/kristof-mattei/docker-dns-rs/commit/8d9c25a2ff7b97357fd5f385eaf5cf801995d2f4))
- Fix publish script by [Kristof Mattei](https://github.com/kristof-mattei) ([`68bb738`](https://github.com/kristof-mattei/docker-dns-rs/commit/68bb738d6d2f86e71f91588e1c5fe2f4ccc45a62))
- Check for changes by [Kristof Mattei](https://github.com/kristof-mattei) ([`39f071c`](https://github.com/kristof-mattei/docker-dns-rs/commit/39f071cd709181ee79f9e42869332af34a142da1))
- Restructure, remove unneeded submodule pull by [Kristof Mattei](https://github.com/kristof-mattei) ([`cfebd29`](https://github.com/kristof-mattei/docker-dns-rs/commit/cfebd2921b7e87dec2003216c88e2e0efb58dcd7))
- Fix condition by [Kristof Mattei](https://github.com/kristof-mattei) ([`02df130`](https://github.com/kristof-mattei/docker-dns-rs/commit/02df1304baa8a2b096b8e0f29b93eaf6faa552e6))
- Split steps by [Kristof Mattei](https://github.com/kristof-mattei) ([`95bf3b6`](https://github.com/kristof-mattei/docker-dns-rs/commit/95bf3b6a5c85f11cfb08c9594369d58bd7a9188c))
- Reduced complexity of filter by [Kristof Mattei](https://github.com/kristof-mattei) ([`20f398c`](https://github.com/kristof-mattei/docker-dns-rs/commit/20f398c8adbd47f93754d42298ca2a59c808bf6b))
- Beautified titles by [Kristof Mattei](https://github.com/kristof-mattei) ([`00b5d37`](https://github.com/kristof-mattei/docker-dns-rs/commit/00b5d37f9dde952c90c8684fe7d2dec900d1e341))
- Updated task name by [Kristof Mattei](https://github.com/kristof-mattei) ([`10882f2`](https://github.com/kristof-mattei/docker-dns-rs/commit/10882f2f181ae6d5e441dc8327c37ac729671261))
- Prevent clippy from running twice by [Kristof Mattei](https://github.com/kristof-mattei) ([`5db45b9`](https://github.com/kristof-mattei/docker-dns-rs/commit/5db45b9964d66de7d9d5377748158bdd624b5bbf))
- Aligned commandline parameters by [Kristof Mattei](https://github.com/kristof-mattei) ([`fd9d518`](https://github.com/kristof-mattei/docker-dns-rs/commit/fd9d51865bd14d729d49d15a6de25fb53a42c869))
- Expanded clippy warnings by [Kristof Mattei](https://github.com/kristof-mattei) ([`01272f6`](https://github.com/kristof-mattei/docker-dns-rs/commit/01272f622b1a588f3fb064c82203222da3f29252))
- Also run pedantic and cargo test on push by [Kristof Mattei](https://github.com/kristof-mattei) ([`23ba6db`](https://github.com/kristof-mattei/docker-dns-rs/commit/23ba6db09d220e17608aa43ab4ffe903507f2ada))
- Also run test-and-report on main to update 'main' coverage by [Kristof Mattei](https://github.com/kristof-mattei) ([`07cab02`](https://github.com/kristof-mattei/docker-dns-rs/commit/07cab02c61478f168aa0fc7984a2dc5e79265ef1))
- Also run clippy when merged to main to track progress by [Kristof Mattei](https://github.com/kristof-mattei) ([`bccc597`](https://github.com/kristof-mattei/docker-dns-rs/commit/bccc59739a8d274a06f093a2b625b09195d03ce0))
- Create LICENSE by [Kristof Mattei](https://github.com/kristof-mattei) ([`9662fd0`](https://github.com/kristof-mattei/docker-dns-rs/commit/9662fd0bc59b52956cd6b30e26e6c5d4854ead9a))
- Respect cargo.lock when doing cargo install by [Kristof Mattei](https://github.com/kristof-mattei) ([`20b7f38`](https://github.com/kristof-mattei/docker-dns-rs/commit/20b7f38541eb2641b99ede169a18b4323deae8b2))
- Fixed the name by [Kristof Mattei](https://github.com/kristof-mattei) ([`7166635`](https://github.com/kristof-mattei/docker-dns-rs/commit/716663523d3c1e3d10b86a6b477298fa70196312))
- Remove outdated comment by [Kristof Mattei](https://github.com/kristof-mattei) ([`88369f7`](https://github.com/kristof-mattei/docker-dns-rs/commit/88369f7ade36328e1b5156841a8127358c4a69a3))
- Switch to cog by [Kristof Mattei](https://github.com/kristof-mattei) ([`d9dc537`](https://github.com/kristof-mattei/docker-dns-rs/commit/d9dc537936181daea34d14a6958064ff9c507eea))
- Switch to cog wip by [Kristof Mattei](https://github.com/kristof-mattei) ([`70bc0fe`](https://github.com/kristof-mattei/docker-dns-rs/commit/70bc0fee3bec0b60d2eabd27999c80b43018bd92))
- Use registry cache by [Kristof Mattei](https://github.com/kristof-mattei) ([`6e66668`](https://github.com/kristof-mattei/docker-dns-rs/commit/6e66668788e41a33e2efa36edf74297e83e58a13))
- Typo, docker -> Docker by [Kristof Mattei](https://github.com/kristof-mattei) ([`8571cd7`](https://github.com/kristof-mattei/docker-dns-rs/commit/8571cd7fd8d6153eb75bef254aaa2e7ae8a1dc0f))
- Use built-in rustup by [Kristof Mattei](https://github.com/kristof-mattei) ([`e3a791a`](https://github.com/kristof-mattei/docker-dns-rs/commit/e3a791a527a9f0e5b8a7696dd310d08f394ca4ce))
- Set the checkout name by [Kristof Mattei](https://github.com/kristof-mattei) ([`a8a45b4`](https://github.com/kristof-mattei/docker-dns-rs/commit/a8a45b4f6ff2ef4783a60d0ddf99a519069e9f0a))
- Fixed rustup update warning about rustfmt and cargo-fmt by [Kristof Mattei](https://github.com/kristof-mattei) ([`bb187f3`](https://github.com/kristof-mattei/docker-dns-rs/commit/bb187f384fb1042f363b9d756afc7aa64f5c852b))
- No need to run clippy on push to main by [Kristof Mattei](https://github.com/kristof-mattei) ([`44890f7`](https://github.com/kristof-mattei/docker-dns-rs/commit/44890f764e814f9d99b92f43fd720cb2ab3998f3))
- Updated generated cache name by [Kristof Mattei](https://github.com/kristof-mattei) ([`4aa7084`](https://github.com/kristof-mattei/docker-dns-rs/commit/4aa7084bddacb70518081f6a5872d4896f3bfd81))
- Removed todo that's not gonna happen by [Kristof Mattei](https://github.com/kristof-mattei) ([`5205794`](https://github.com/kristof-mattei/docker-dns-rs/commit/5205794394c05e1f65333e4936def18162a8db0d))
- Set nice name by [Kristof Mattei](https://github.com/kristof-mattei) ([`22f0bca`](https://github.com/kristof-mattei/docker-dns-rs/commit/22f0bcaf26b62359c2afd18cfad6fb280baf3d85))
- Removed unneeded comments by [Kristof Mattei](https://github.com/kristof-mattei) ([`dca69dc`](https://github.com/kristof-mattei/docker-dns-rs/commit/dca69dc3ea2cbacb0a490e011c8c5a385ebf7c51))
- Exclude rustfmt and cargo-fmt from the cache as rustup doesn't like that by [Kristof Mattei](https://github.com/kristof-mattei) ([`d95f77f`](https://github.com/kristof-mattei/docker-dns-rs/commit/d95f77ffd16ffa56db736e564928aa4726a7c224))
- Use built-in rustup by [Kristof Mattei](https://github.com/kristof-mattei) ([`5a98432`](https://github.com/kristof-mattei/docker-dns-rs/commit/5a9843252f358198ac7b43bb06825052e7be3fa7))
- Exclude rustfmt and cargo-fmt from the cache as rustup doesn't like that by [Kristof Mattei](https://github.com/kristof-mattei) ([`2c04592`](https://github.com/kristof-mattei/docker-dns-rs/commit/2c04592da28a24dc92b3f1025345654ed51d84cb))
- Run prettier by [Kristof Mattei](https://github.com/kristof-mattei) ([`46ff0fb`](https://github.com/kristof-mattei/docker-dns-rs/commit/46ff0fb4c6b3f3509f42798b1b9adbd59617f0b4))
- Don't clean before clippy, not needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`253afc2`](https://github.com/kristof-mattei/docker-dns-rs/commit/253afc287d6ce9aafd9d906066a54410270ef80e))
- Don't consider it 'all-done' when anything is cancelled by [Kristof Mattei](https://github.com/kristof-mattei) ([`4fdc19d`](https://github.com/kristof-mattei/docker-dns-rs/commit/4fdc19df0990801ebaf40f25fa955eb22f3f1946))
- Also rebuild on cargo.lock changes by [Kristof Mattei](https://github.com/kristof-mattei) ([`b196ad4`](https://github.com/kristof-mattei/docker-dns-rs/commit/b196ad45b3b648f7588091e083df970f896b8185))
- Updated npm packages by [Kristof Mattei](https://github.com/kristof-mattei) ([`79e5129`](https://github.com/kristof-mattei/docker-dns-rs/commit/79e5129e640c62201cc72d4807e3ff44a8ad2033))
- Also bump rust-toolchain to rust 1.58.1 by [Kristof Mattei](https://github.com/kristof-mattei) ([`1f91934`](https://github.com/kristof-mattei/docker-dns-rs/commit/1f919341edc6d1538f96ae02ec832424ea0a9395))
- Cleaned up rustfmt, added 2 settings by [Kristof Mattei](https://github.com/kristof-mattei) ([`b484519`](https://github.com/kristof-mattei/docker-dns-rs/commit/b484519b041b4336e93bbc556d202f70f68bf73e))
- Set test comment mode by [Kristof Mattei](https://github.com/kristof-mattei) ([`137affd`](https://github.com/kristof-mattei/docker-dns-rs/commit/137affd7ddec571febf32f235fa26ac8702da2eb))
- Formatting! by [Kristof Mattei](https://github.com/kristof-mattei) ([`f2ab063`](https://github.com/kristof-mattei/docker-dns-rs/commit/f2ab06359a1a980404bf2aebd013e43aef804662))
- Don't create new comment, recycle! by [Kristof Mattei](https://github.com/kristof-mattei) ([`c3a7cb4`](https://github.com/kristof-mattei/docker-dns-rs/commit/c3a7cb4dd9fa46c893969e84e42c5b673e7adb8b))
- Fixed title by [Kristof Mattei](https://github.com/kristof-mattei) ([`14bdc49`](https://github.com/kristof-mattei/docker-dns-rs/commit/14bdc49a2c8135972be93fef36a425bd9b094c80))
- Correctly report test failure by [Kristof Mattei](https://github.com/kristof-mattei) ([`6250142`](https://github.com/kristof-mattei/docker-dns-rs/commit/6250142008a5f74fad09c6088fa64ec87d5c49a5))
- Also update cargo & toolchain by [Kristof Mattei](https://github.com/kristof-mattei) ([`291be2a`](https://github.com/kristof-mattei/docker-dns-rs/commit/291be2aa3dd1d15c726686b0dd71ff2e35bff341))
- Fail done properly by [Kristof Mattei](https://github.com/kristof-mattei) ([`9a420bf`](https://github.com/kristof-mattei/docker-dns-rs/commit/9a420bf23ae315b64a7a0d20734de30db6ac01df))
- Made task file rust-analyzer compliant by [Kristof Mattei](https://github.com/kristof-mattei) ([`6f244be`](https://github.com/kristof-mattei/docker-dns-rs/commit/6f244beea8c5c8232b66f51bb1dcd0d42759d223))
- Spacing and remove verbose by [Kristof Mattei](https://github.com/kristof-mattei) ([`abceeeb`](https://github.com/kristof-mattei/docker-dns-rs/commit/abceeeb0e023cd1629df3540fe5f9d310b8dbd36))
- Add release test script by [Kristof Mattei](https://github.com/kristof-mattei) ([`0918c90`](https://github.com/kristof-mattei/docker-dns-rs/commit/0918c90afafcb26396983767979f08dc46d5d7c0))
- Consolidated extensions by [Kristof Mattei](https://github.com/kristof-mattei) ([`7ebc90c`](https://github.com/kristof-mattei/docker-dns-rs/commit/7ebc90c506e2570c0ec92145c4b4a6d23270c2cf))
- Add title (name) to step by [Kristof Mattei](https://github.com/kristof-mattei) ([`8f4396d`](https://github.com/kristof-mattei/docker-dns-rs/commit/8f4396d247c865897e0088c6af23a54a0affef7c))
- Docker images names should always be lowercase by [Kristof Mattei](https://github.com/kristof-mattei) ([`9932b72`](https://github.com/kristof-mattei/docker-dns-rs/commit/9932b72ad08d8a5eeacc0946b1fc367320c9e19f))
- Add shell name and consolidated format by [Kristof Mattei](https://github.com/kristof-mattei) ([`00ca5d7`](https://github.com/kristof-mattei/docker-dns-rs/commit/00ca5d7c67d31eed62556cdcf12b0a77318a0be4))
- Delete unneeded file by [Kristof Mattei](https://github.com/kristof-mattei) ([`4734616`](https://github.com/kristof-mattei/docker-dns-rs/commit/4734616fc8be237c5ee89130cd942fa971ad767f))
- Update packages by [Kristof Mattei](https://github.com/kristof-mattei) ([`c39ff7e`](https://github.com/kristof-mattei/docker-dns-rs/commit/c39ff7e8cc8032f91fa8d765d600a1acce21e3de))
- Clean up semgrep file, update package-lock by [Kristof Mattei](https://github.com/kristof-mattei) ([`df7e1e4`](https://github.com/kristof-mattei/docker-dns-rs/commit/df7e1e4d3942aa0f3b703de1c14005093ef41dec))
- Crlf to lf by [Kristof Mattei](https://github.com/kristof-mattei) ([`fdca795`](https://github.com/kristof-mattei/docker-dns-rs/commit/fdca795c627dbed981e6ed02fe4287c37b29d169))
- Install latest semgrep by [Kristof Mattei](https://github.com/kristof-mattei) ([`b720d30`](https://github.com/kristof-mattei/docker-dns-rs/commit/b720d30449d174b74e1ed3fa184d4c1e9e69f255))
- Use token to get more rules by [Kristof Mattei](https://github.com/kristof-mattei) ([`342529b`](https://github.com/kristof-mattei/docker-dns-rs/commit/342529ba015edca81583186343b7d93949f5ac76))
- Try to speed up by using binstall by [Kristof Mattei](https://github.com/kristof-mattei) ([`ddf6fc7`](https://github.com/kristof-mattei/docker-dns-rs/commit/ddf6fc7bb52110b4da4d67c3e380ed915442d848))
- And more 1.62 by [Kristof Mattei](https://github.com/kristof-mattei) ([`f048ac0`](https://github.com/kristof-mattei/docker-dns-rs/commit/f048ac05a5aaed0f6a39ae632d7595c352acfaf1))
- Fix the binary names by [Kristof Mattei](https://github.com/kristof-mattei) ([`e700aaa`](https://github.com/kristof-mattei/docker-dns-rs/commit/e700aaaae4cd095ab196892fb19e86cac143b8bf))
- Spacing, made lint-commits also use binstall by [Kristof Mattei](https://github.com/kristof-mattei) ([`c4daf59`](https://github.com/kristof-mattei/docker-dns-rs/commit/c4daf591677669b2603f25019f5176dc850bbbe8))
- Updated file property to junit_files as per https://github.com/EnricoMi/publish-unit-test-result-action/pull/285 by [Kristof Mattei](https://github.com/kristof-mattei) ([`73a0ad7`](https://github.com/kristof-mattei/docker-dns-rs/commit/73a0ad75fdb21be7081eb628fc2d8da728355629))
- Remove duplicate `USER`, not needed by [Kristof Mattei](https://github.com/kristof-mattei) ([`2bc87f5`](https://github.com/kristof-mattei/docker-dns-rs/commit/2bc87f5cdc946847eef2f215f9316a45ec840f3b))
- Enable renovate by [Kristof Mattei](https://github.com/kristof-mattei) ([`741b4bd`](https://github.com/kristof-mattei/docker-dns-rs/commit/741b4bd48ce77da72268caddf460cba3fe7ea75e))
- Explicitly set token to avoid failed uploads by [Kristof Mattei](https://github.com/kristof-mattei) ([`45e6bcf`](https://github.com/kristof-mattei/docker-dns-rs/commit/45e6bcfbb31f1e1219db97bf65da1c33fdc64961))
- Disable coveralls, it's acting up by [Kristof Mattei](https://github.com/kristof-mattei) ([`e8ff3d3`](https://github.com/kristof-mattei/docker-dns-rs/commit/e8ff3d3eca52fc746ef5ad8120071d9619f0b17e))
- Also include rust-specific configs by [Kristof Mattei](https://github.com/kristof-mattei) ([`0888cb2`](https://github.com/kristof-mattei/docker-dns-rs/commit/0888cb2abb68acd808d532186220ebabe986de36))
- Fixed double update typo by [Kristof Mattei](https://github.com/kristof-mattei) ([`bc15a92`](https://github.com/kristof-mattei/docker-dns-rs/commit/bc15a92e9c4eb0910f44a9368bbae281c5a4eb91))
- Testing renovate's custom file updater by [Kristof Mattei](https://github.com/kristof-mattei) ([`7918b9c`](https://github.com/kristof-mattei/docker-dns-rs/commit/7918b9c204a40bd5b5ce19c8d3ad6abb61f2e148))
- Restored codecov, remove executable modifier by [Kristof Mattei](https://github.com/kristof-mattei) ([`b45eb0f`](https://github.com/kristof-mattei/docker-dns-rs/commit/b45eb0f353f1928990d23fd54996ed97b70e1c61))
- Disable coveralls & codecov by [Kristof Mattei](https://github.com/kristof-mattei) ([`c43c49a`](https://github.com/kristof-mattei/docker-dns-rs/commit/c43c49a500d053d5c1d2a5861a8ffa8d44281093))
- Put versions so that renovate can tag correctly by [Kristof Mattei](https://github.com/kristof-mattei) ([`dce5fd5`](https://github.com/kristof-mattei/docker-dns-rs/commit/dce5fd57af8aa1a1a7722f4bfedc42e7be29a306))
- Remove variable from dockerfile by [Kristof Mattei](https://github.com/kristof-mattei) ([`1a47885`](https://github.com/kristof-mattei/docker-dns-rs/commit/1a478854622fd3426534ebceac142ac2b633eaf5))
- Try codecov again by [Kristof Mattei](https://github.com/kristof-mattei) ([`f53b8db`](https://github.com/kristof-mattei/docker-dns-rs/commit/f53b8dbce2882cfdbff917b4ee2261bc7fa47ad2))
- Node v18 by [Kristof Mattei](https://github.com/kristof-mattei) ([`33b78ea`](https://github.com/kristof-mattei/docker-dns-rs/commit/33b78ea423dedd7d25bfc96395aa1f532347afa3))
- Bump package-lock.json by [Kristof Mattei](https://github.com/kristof-mattei) ([`1e0d6eb`](https://github.com/kristof-mattei/docker-dns-rs/commit/1e0d6eb569c0928fc17eba447bf64a4fe6e4f809))
- Ensure we take the longest tag, v1.0.0 instead of v1 by [Kristof Mattei](https://github.com/kristof-mattei) ([`f9d106a`](https://github.com/kristof-mattei/docker-dns-rs/commit/f9d106a78779f14e61abea3416341a0801268a3b))
- Updated devcontainer config by [Kristof Mattei](https://github.com/kristof-mattei) ([`fd84775`](https://github.com/kristof-mattei/docker-dns-rs/commit/fd84775429513a4be51795a717b780eb303fcfdc))
- Move to node 20, make backtrace always compile release as we don't care about their internals by [Kristof Mattei](https://github.com/kristof-mattei) ([`47ce350`](https://github.com/kristof-mattei/docker-dns-rs/commit/47ce350ee2b385ddb05e0f04271950fa344b11a1))
- Use lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`3f9d4ef`](https://github.com/kristof-mattei/docker-dns-rs/commit/3f9d4ef710834eb82812c2cba60986df58494117))
- DENY uninlined format args by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`9a8e100`](https://github.com/kristof-mattei/docker-dns-rs/commit/9a8e1007eba0101c9aa5cbefb1e1edcfb2bb5f2c))
- ALLOW uninlined format args by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`73e964d`](https://github.com/kristof-mattei/docker-dns-rs/commit/73e964d65776a2eed8c71af0ab734b9ef517f2ea))
- Remove redundant quotes by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`50c419b`](https://github.com/kristof-mattei/docker-dns-rs/commit/50c419b558e160a602b69911a6356fb2f875ced9))
- Bump uninlined format args priority by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`61e818b`](https://github.com/kristof-mattei/docker-dns-rs/commit/61e818b5e0f6f209e8f28d601e99ff98d3b922ea))
- Add mold, use lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`7a06c47`](https://github.com/kristof-mattei/docker-dns-rs/commit/7a06c474c0b4fcb9df8099bd46a933872d017b8c))
- Restore backtrace always optimize by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`9f2d778`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f2d77895397e064a3b86e0e75624318181d3f27))
- Fix typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`3bc4758`](https://github.com/kristof-mattei/docker-dns-rs/commit/3bc4758d422559eab53724774bda44684c585eb3))
- Pin mold by [Kristof Mattei](https://github.com/kristof-mattei) in [#33](https://github.com/kristof-mattei/docker-dns-rs/pull/33) ([`6222e7a`](https://github.com/kristof-mattei/docker-dns-rs/commit/6222e7a5d096509d7b714b152c1dbfc4a5f32692))
- Clean up unused deps by [Kristof Mattei](https://github.com/kristof-mattei) in [#36](https://github.com/kristof-mattei/docker-dns-rs/pull/36) ([`64564c3`](https://github.com/kristof-mattei/docker-dns-rs/commit/64564c38bb096c7d6d478280a90449927dbf5fe3))
- Add TODO by [Kristof Mattei](https://github.com/kristof-mattei) in [#42](https://github.com/kristof-mattei/docker-dns-rs/pull/42) ([`b6fb2d2`](https://github.com/kristof-mattei/docker-dns-rs/commit/b6fb2d2884d787db33723bba0efa7022b02d2f53))
- Slight refactor by [Kristof Mattei](https://github.com/kristof-mattei) in [#42](https://github.com/kristof-mattei/docker-dns-rs/pull/42) ([`18a7dfe`](https://github.com/kristof-mattei/docker-dns-rs/commit/18a7dfee6ab02db2a379b91e273adc0e7311bded))
- From scratch by [Kristof Mattei](https://github.com/kristof-mattei) in [#42](https://github.com/kristof-mattei/docker-dns-rs/pull/42) ([`e9686ab`](https://github.com/kristof-mattei/docker-dns-rs/commit/e9686abc974af11cc44436068b1550098dc6f510))
- Disable function-next-line formatting, it looks weird by [Kristof Mattei](https://github.com/kristof-mattei) in [#82](https://github.com/kristof-mattei/docker-dns-rs/pull/82) ([`1eb4dd2`](https://github.com/kristof-mattei/docker-dns-rs/commit/1eb4dd2f28f2e6955ba36f09e464e6891b6d4c2c))
- Rename nextversion to next_version by [Kristof Mattei](https://github.com/kristof-mattei) in [#82](https://github.com/kristof-mattei/docker-dns-rs/pull/82) ([`4821da4`](https://github.com/kristof-mattei/docker-dns-rs/commit/4821da4b016aa974cffaf974c43165b504c1f125))
- Start the update for capturing incomplete frames by [Kristof Mattei](https://github.com/kristof-mattei) in [#83](https://github.com/kristof-mattei/docker-dns-rs/pull/83) ([`dfe6b4a`](https://github.com/kristof-mattei/docker-dns-rs/commit/dfe6b4abcde63fce3cdd6030a00bb27ac98cd219))
- Ensure run and debug from main add the right LOG settings by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`d271883`](https://github.com/kristof-mattei/docker-dns-rs/commit/d27188314fa89fdcac88034f612d5bce6a13bcb4))
- Console isn't useful, updated casing of levels by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`0cb31d5`](https://github.com/kristof-mattei/docker-dns-rs/commit/0cb31d5840aaf7672d71398a96e119fbc9d9a722))
- No trailing commas in json by [Kristof Mattei](https://github.com/kristof-mattei) in [#137](https://github.com/kristof-mattei/docker-dns-rs/pull/137) ([`a7b01be`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7b01be89742c69a3a671fba6f674d7895cec524))
- Use internal console, not the terminal for debugging by [Kristof Mattei](https://github.com/kristof-mattei) in [#193](https://github.com/kristof-mattei/docker-dns-rs/pull/193) ([`33e467c`](https://github.com/kristof-mattei/docker-dns-rs/commit/33e467c0afbef21f88e46190f86ad01431cb41aa))
- Fix startColumn/endColumn being 0. Is invalid. Normalize json file for diffing, ignore output. Diff is expected by [Kristof Mattei](https://github.com/kristof-mattei) in [#193](https://github.com/kristof-mattei/docker-dns-rs/pull/193) ([`d37020f`](https://github.com/kristof-mattei/docker-dns-rs/commit/d37020fdd19bd9f2d7348fd7b9553dd0921afa6f))
- Ignore warning certain packages pulling in same crate with different version, and moved hyper-tls to crates.io version by [Kristof Mattei](https://github.com/kristof-mattei) in [#254](https://github.com/kristof-mattei/docker-dns-rs/pull/254) ([`6ba4884`](https://github.com/kristof-mattei/docker-dns-rs/commit/6ba4884b508700ca5d7a5515213a432132bb10f1))
- Explicitely set prettierrc's path by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`3787f7f`](https://github.com/kristof-mattei/docker-dns-rs/commit/3787f7f1842f1b72aad3ad93a86af660c438f138))
- Align title by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`0a560bf`](https://github.com/kristof-mattei/docker-dns-rs/commit/0a560bf62205abac716b75abe3a54d1776fbca81))
- Checkout to satisfy the codeql tool by [Kristof Mattei](https://github.com/kristof-mattei) in [#256](https://github.com/kristof-mattei/docker-dns-rs/pull/256) ([`d6f858a`](https://github.com/kristof-mattei/docker-dns-rs/commit/d6f858a3a1f026bb0c219e0dfdc199f3b3676af6))
- Rename semgrep job to make it register with semgrep by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`9720764`](https://github.com/kristof-mattei/docker-dns-rs/commit/9720764f82f17f202c8886bd638cf0faa36c4897))
- Use semgrep action, not container by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`738b8de`](https://github.com/kristof-mattei/docker-dns-rs/commit/738b8deb1606266e1106577b3f61231efe5b2d4c))
- Back to container, the action is outdated by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`dc2bd52`](https://github.com/kristof-mattei/docker-dns-rs/commit/dc2bd5258b484556d1600145067aa2a1fdb20d56))
- Add category by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`df3df77`](https://github.com/kristof-mattei/docker-dns-rs/commit/df3df77ba61c070a904f3d2f721cb245a0ac6ad9))
- Semgrep 1 job by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`5c6c2ee`](https://github.com/kristof-mattei/docker-dns-rs/commit/5c6c2ee8527a899ec058e6194fea015c957e23a9))
- Fix filename by [Kristof Mattei](https://github.com/kristof-mattei) in [#257](https://github.com/kristof-mattei/docker-dns-rs/pull/257) ([`3802280`](https://github.com/kristof-mattei/docker-dns-rs/commit/3802280c2239d9a4174a315ccd172cfe8fc7f181))
- Allow warnings in test by [Kristof Mattei](https://github.com/kristof-mattei) in [#268](https://github.com/kristof-mattei/docker-dns-rs/pull/268) ([`83d3bb2`](https://github.com/kristof-mattei/docker-dns-rs/commit/83d3bb205342485cf9f3ff8f87c20cd1a9df616e))
- Allow warnings in test by [Kristof Mattei](https://github.com/kristof-mattei) in [#268](https://github.com/kristof-mattei/docker-dns-rs/pull/268) ([`e49075f`](https://github.com/kristof-mattei/docker-dns-rs/commit/e49075f2c6d6ab5b98e0d81304a2a6acad966c8a))
- Set checks with new API by [Kristof Mattei](https://github.com/kristof-mattei) in [#268](https://github.com/kristof-mattei/docker-dns-rs/pull/268) ([`8361952`](https://github.com/kristof-mattei/docker-dns-rs/commit/83619524f171939a235a921255eea4f52c4e9e07))
- Fix ] typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#268](https://github.com/kristof-mattei/docker-dns-rs/pull/268) ([`3648333`](https://github.com/kristof-mattei/docker-dns-rs/commit/3648333faa3377507bef44aa89fdbc06882293d3))
- Try codecov by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`e1dd293`](https://github.com/kristof-mattei/docker-dns-rs/commit/e1dd29358d55d597f95fa4053b76a7a99b1154f7))
- Support for ARM64 by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`8658748`](https://github.com/kristof-mattei/docker-dns-rs/commit/865874837be48194e825e92178951bdd7859d744))
- Try OCI by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`d40e4f7`](https://github.com/kristof-mattei/docker-dns-rs/commit/d40e4f7901c299a5429579c484e5fbc3c24716dc))
- Build with matrix by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`87566ad`](https://github.com/kristof-mattei/docker-dns-rs/commit/87566adcc016b050b52b7749ce47183f7d78e791))
- Also add rust target to name by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`fa11cb5`](https://github.com/kristof-mattei/docker-dns-rs/commit/fa11cb5b76646809cd5de6451a07818bec922b93))
- Correct params by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`3b4513c`](https://github.com/kristof-mattei/docker-dns-rs/commit/3b4513c6dfd7d46a21b41594173de731f9139ece))
- Debugging by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`89153e2`](https://github.com/kristof-mattei/docker-dns-rs/commit/89153e203b481aa34552ffdb093e608138b5bc10))
- Export docker by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`5cff099`](https://github.com/kristof-mattei/docker-dns-rs/commit/5cff0993fca0e1a278b63e91059474efe6853486))
- Prettier by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`abe1135`](https://github.com/kristof-mattei/docker-dns-rs/commit/abe113575b1383bb35be5849d65ced7b7bf7b240))
- Use vendored openssl by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`d0224da`](https://github.com/kristof-mattei/docker-dns-rs/commit/d0224daf46fd7adafca5c2359843ccf9a042dbb4))
- Disable arm64 - musl by [Kristof Mattei](https://github.com/kristof-mattei) in [#280](https://github.com/kristof-mattei/docker-dns-rs/pull/280) ([`c017958`](https://github.com/kristof-mattei/docker-dns-rs/commit/c017958ad330362bc4524d51005003c0bd6fd28b))
- Linker for aarch64 by [Kristof Mattei](https://github.com/kristof-mattei) in [#296](https://github.com/kristof-mattei/docker-dns-rs/pull/296) ([`112a197`](https://github.com/kristof-mattei/docker-dns-rs/commit/112a19734f542c4ce61a93e1e1d365dbc4b0619d))
- Copy in linker into docker container by [Kristof Mattei](https://github.com/kristof-mattei) in [#296](https://github.com/kristof-mattei/docker-dns-rs/pull/296) ([`57ff932`](https://github.com/kristof-mattei/docker-dns-rs/commit/57ff9320ee1aa210641ea66041351a3d308cd9a0))
- Arm64 by [Kristof Mattei](https://github.com/kristof-mattei) in [#297](https://github.com/kristof-mattei/docker-dns-rs/pull/297) ([`9510d6d`](https://github.com/kristof-mattei/docker-dns-rs/commit/9510d6d00bbb8b67a8317f3e452fc5fda93b0036))
- Minor build changes, formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#297](https://github.com/kristof-mattei/docker-dns-rs/pull/297) ([`8b1e9f8`](https://github.com/kristof-mattei/docker-dns-rs/commit/8b1e9f8aa2e6a37c268dd7587d0912d251afdea4))
- Fix typo by [Kristof Mattei](https://github.com/kristof-mattei) in [#297](https://github.com/kristof-mattei/docker-dns-rs/pull/297) ([`3a3e968`](https://github.com/kristof-mattei/docker-dns-rs/commit/3a3e96855b5eadc81a2d0704a1c4de6569d721a5))
- Also rebuild when .nvmrc changes by [Kristof Mattei](https://github.com/kristof-mattei) in [#302](https://github.com/kristof-mattei/docker-dns-rs/pull/302) ([`6155455`](https://github.com/kristof-mattei/docker-dns-rs/commit/61554551d015d07fb230e09d8d5e33da2cfd1e54))
- Added readme by [Kristof Mattei](https://github.com/kristof-mattei) in [#318](https://github.com/kristof-mattei/docker-dns-rs/pull/318) ([`e81d635`](https://github.com/kristof-mattei/docker-dns-rs/commit/e81d635bebca2c93dda247b1dbae64bc0afa9f1a))
- More readme by [Kristof Mattei](https://github.com/kristof-mattei) in [#318](https://github.com/kristof-mattei/docker-dns-rs/pull/318) ([`2e2e2e1`](https://github.com/kristof-mattei/docker-dns-rs/commit/2e2e2e114ef815ef98f2915f8ed2d65ac3512967))
- Always run reporting, even when no changes as reports are mandatory by [Kristof Mattei](https://github.com/kristof-mattei) in [#333](https://github.com/kristof-mattei/docker-dns-rs/pull/333) ([`c86f535`](https://github.com/kristof-mattei/docker-dns-rs/commit/c86f5353d6813262e0bf327dbe2db641f87d363c))
- Disable codecov running plugins, disable codecov searching by [Kristof Mattei](https://github.com/kristof-mattei) in [#375](https://github.com/kristof-mattei/docker-dns-rs/pull/375) ([`c946f90`](https://github.com/kristof-mattei/docker-dns-rs/commit/c946f90a1a119f7f97f1e2830c2c55eef3050c6a))
- Add linebreaks in the if statements, otherwise the vscode parser gets upset by [Kristof Mattei](https://github.com/kristof-mattei) in [#406](https://github.com/kristof-mattei/docker-dns-rs/pull/406) ([`79ecc87`](https://github.com/kristof-mattei/docker-dns-rs/commit/79ecc8745e7629e60c75b1990aae2850543eb4d0))
- Remove unneeded id by [Kristof Mattei](https://github.com/kristof-mattei) in [#406](https://github.com/kristof-mattei/docker-dns-rs/pull/406) ([`81b3536`](https://github.com/kristof-mattei/docker-dns-rs/commit/81b35367789ed5722e391766ed52dd73b02ac259))
- Change name by [Kristof Mattei](https://github.com/kristof-mattei) in [#437](https://github.com/kristof-mattei/docker-dns-rs/pull/437) ([`7bcbcb6`](https://github.com/kristof-mattei/docker-dns-rs/commit/7bcbcb6b9a667327f8b239b4f49743efc6e55130))
- Separate the name so the rename script doesn't update it by [Kristof Mattei](https://github.com/kristof-mattei) in [#437](https://github.com/kristof-mattei/docker-dns-rs/pull/437) ([`db3de07`](https://github.com/kristof-mattei/docker-dns-rs/commit/db3de077fe7c68dfd00b94332eb776c889abc19b))
- Enforce_admins should be null if you want to disable it... by [Kristof Mattei](https://github.com/kristof-mattei) in [#437](https://github.com/kristof-mattei/docker-dns-rs/pull/437) ([`97a3c84`](https://github.com/kristof-mattei/docker-dns-rs/commit/97a3c846ebfaa2489bb7af87f4149ec7b9276efc))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#438](https://github.com/kristof-mattei/docker-dns-rs/pull/438) ([`451c5de`](https://github.com/kristof-mattei/docker-dns-rs/commit/451c5deb4f0905a77d670ff76aa528197f81804e))
- Syntax consistency, as -> AS by [Kristof Mattei](https://github.com/kristof-mattei) in [#522](https://github.com/kristof-mattei/docker-dns-rs/pull/522) ([`ba8d334`](https://github.com/kristof-mattei/docker-dns-rs/commit/ba8d3344466d98c4ddd2260291cecbe946c7c9ec))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#544](https://github.com/kristof-mattei/docker-dns-rs/pull/544) ([`773e45a`](https://github.com/kristof-mattei/docker-dns-rs/commit/773e45a7839624fef2056ed1e7f4e37339860f23))
- Clean up duplicate crates by [Kristof Mattei](https://github.com/kristof-mattei) ([`a7cd55f`](https://github.com/kristof-mattei/docker-dns-rs/commit/a7cd55fd65cc333213220df0f983cef04f2f5992))
- Remove unneeded .ci by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`3be9c19`](https://github.com/kristof-mattei/docker-dns-rs/commit/3be9c19e347578b89a0c2e9b3448e5df3e9aeaee))
- Formatting by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`978f4b2`](https://github.com/kristof-mattei/docker-dns-rs/commit/978f4b2a669b1d2f6ab3d9e7d738ab2b87516be4))
- Enable more lints by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`4cb6bb7`](https://github.com/kristof-mattei/docker-dns-rs/commit/4cb6bb7967f130408917be3a75e19421c5fedb86))
- Ensure we have oras by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`adb17dd`](https://github.com/kristof-mattei/docker-dns-rs/commit/adb17dd3071a0f100b7f9b25d5ee79b2af0594da))
- Fix title by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`1ecfb70`](https://github.com/kristof-mattei/docker-dns-rs/commit/1ecfb70f8778f65098b117403bbc1574a2f6a017))
- Install cargo-binstall from updated url by [Kristof Mattei](https://github.com/kristof-mattei) in [#814](https://github.com/kristof-mattei/docker-dns-rs/pull/814) ([`8172e7f`](https://github.com/kristof-mattei/docker-dns-rs/commit/8172e7fe5a8996eb4b499ccd4ee443f7e5ee2cca))
- Format dockerfile by [Kristof Mattei](https://github.com/kristof-mattei) in [#845](https://github.com/kristof-mattei/docker-dns-rs/pull/845) ([`edb1f30`](https://github.com/kristof-mattei/docker-dns-rs/commit/edb1f309e3326acbad14b3b83aea65b53e12e506))
- Fmt also 1.85.0 by [Kristof Mattei](https://github.com/kristof-mattei) in [#845](https://github.com/kristof-mattei/docker-dns-rs/pull/845) ([`c9488e3`](https://github.com/kristof-mattei/docker-dns-rs/commit/c9488e384c6ac0816b2a02574f18e0e54eff3b12))
- Remove oras by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`8eceae9`](https://github.com/kristof-mattei/docker-dns-rs/commit/8eceae99297f4f5900549ef08f6105df530069cb))
- Forgot `push` by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`6842ab4`](https://github.com/kristof-mattei/docker-dns-rs/commit/6842ab4e26a3417520d3334da6fd542d1d240871))
- Push by tag, not filepath... by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`cb03a00`](https://github.com/kristof-mattei/docker-dns-rs/commit/cb03a00f208e2e3116f048bc6dcd42615933d90d))
- Add logging, try remove unneeded (?) buildx by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`baafce6`](https://github.com/kristof-mattei/docker-dns-rs/commit/baafce66428bb303013f3dbc2760556cbbeca150))
- Fix for rustup 1.28.0 not installing needed toolchain by default by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`9f283b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/9f283b736f6e0f03ac8c2afaa2fda5cbbb86896d))
- Install rust-fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`234465e`](https://github.com/kristof-mattei/docker-dns-rs/commit/234465e358cc52c0fead88af8f2116bac0f632b7))
- Use working-directory by [Kristof Mattei](https://github.com/kristof-mattei) in [#867](https://github.com/kristof-mattei/docker-dns-rs/pull/867) ([`e7e90d5`](https://github.com/kristof-mattei/docker-dns-rs/commit/e7e90d51a297e56a3fabc95ee2ade32c4150bb57))
- Set working-directory by [Kristof Mattei](https://github.com/kristof-mattei) in [#869](https://github.com/kristof-mattei/docker-dns-rs/pull/869) ([`f657766`](https://github.com/kristof-mattei/docker-dns-rs/commit/f657766fd5b75716fa316bd1ad90c5d7c32e975b))
- Ensure we restore symlinks by [Kristof Mattei](https://github.com/kristof-mattei) in [#869](https://github.com/kristof-mattei/docker-dns-rs/pull/869) ([`ceede20`](https://github.com/kristof-mattei/docker-dns-rs/commit/ceede20c91e783b56d32c109e7e989834ea38cfe))
- Restore comment by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`1ad010d`](https://github.com/kristof-mattei/docker-dns-rs/commit/1ad010db62e6c9d0d3536710459bfcbcd0af73ee))
- Add template clippy.toml by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`307cbdb`](https://github.com/kristof-mattei/docker-dns-rs/commit/307cbdb563c89194cf50119410509e4f4030659b))
- Remove incorrect comment by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`82a8d6d`](https://github.com/kristof-mattei/docker-dns-rs/commit/82a8d6d47279919c074137571d5901367e9826d3))
- Ignore generated changelog by [Kristof Mattei](https://github.com/kristof-mattei) in [#895](https://github.com/kristof-mattei/docker-dns-rs/pull/895) ([`9084f3f`](https://github.com/kristof-mattei/docker-dns-rs/commit/9084f3fe60d2794d98ca6fff47428c169a8f3f80))
- Clippy 1.86 fixes by [Kristof Mattei](https://github.com/kristof-mattei) in [#916](https://github.com/kristof-mattei/docker-dns-rs/pull/916) ([`57cfae2`](https://github.com/kristof-mattei/docker-dns-rs/commit/57cfae214fc53fe7b42b75a1bcb3c76a038ae050))
- Clippy 1.86 fixes by [Kristof Mattei](https://github.com/kristof-mattei) in [#918](https://github.com/kristof-mattei/docker-dns-rs/pull/918) ([`1ba9e82`](https://github.com/kristof-mattei/docker-dns-rs/commit/1ba9e82c8de2d8fd2ba93018639ec3683e95c9e6))
- Disable required signatures by [Kristof Mattei](https://github.com/kristof-mattei) in [#920](https://github.com/kristof-mattei/docker-dns-rs/pull/920) ([`445e425`](https://github.com/kristof-mattei/docker-dns-rs/commit/445e4253a7dcbe8fac577cdcaff328466590abe1))
- Fmt by [Kristof Mattei](https://github.com/kristof-mattei) in [#953](https://github.com/kristof-mattei/docker-dns-rs/pull/953) ([`cfe1ce0`](https://github.com/kristof-mattei/docker-dns-rs/commit/cfe1ce02e4450600606029e285518b1290394469))
- Set default debug visualizer by [Kristof Mattei](https://github.com/kristof-mattei) in [#954](https://github.com/kristof-mattei/docker-dns-rs/pull/954) ([`6941793`](https://github.com/kristof-mattei/docker-dns-rs/commit/69417931ad3e2506dbee9732bef5b1ef9649c885))
- Update debug setup by [Kristof Mattei](https://github.com/kristof-mattei) in [#956](https://github.com/kristof-mattei/docker-dns-rs/pull/956) ([`59756b7`](https://github.com/kristof-mattei/docker-dns-rs/commit/59756b712762276d2032290b7d24f3a9e900d059))
<!-- generated by git-cliff -->
