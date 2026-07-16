## Apendiks G - Menyingkap Balik Layar Operasional Ekosistem Rust dan Tipe "_Nightly Rust_" (How Rust is Made and "Nightly Rust")

Lampiran (`This appendix is about how Rust is made and how that affects you as a Rust developer`).

### Stabilitas di Atas Kemandekan (Stability Without Stagnation)

Satu (`As a language, Rust cares a lot about the stability of your code`). Kami (`We want Rust to be a rock-solid foundation you can build on, and if things were constantly changing, that would be impossible`). Pada (`At the same time, if we can’t experiment with new features, we may not find out important flaws until after their release, when we can no longer change things`).

Konsep (`Our solution to this problem is what we call “stability without stagnation”, and our guiding principle is this: you should never have to fear upgrading to a new version of stable Rust`). Tiap (`Each upgrade should be painless, but should also bring you new features, fewer bugs, and faster compile times`).

### Jadwal Lintasan Perilisan Berkala Layaknya Laju Kereta Api (Choo, Choo! Release Channels and Riding the Trains)

Pengembangan (`Rust development operates on a train schedule`). Yakni (`That is, all development is done in the main branch of the Rust repository`). Perilisan (`Releases follow a software release train model, which has been used by Cisco IOS and other software projects`). Ada (`There are three release channels for Rust`):

- **Nightly**
- **Beta**
- **Stable**

Kebanyakan (`Most Rust developers primarily use the stable channel, but those who want to try out experimental new features may use nightly or beta`).

Sini (`Here’s an example of how the development and release process works: let’s assume that the Rust team is working on the release of Rust 1.5`). Perilisan (`That release happened in December of 2015, but it will provide us with realistic version numbers`). Tipe (`A new feature is added to Rust: a new commit lands on the main branch`). Tiap (`Each night, a new nightly version of Rust is produced`). Hari (`Every day is a release day, and these releases are created by our release infrastructure automatically`). Seiring (`So as time passes, our releases look like this, once a night`):

```text
nightly: * - - * - - *
```

Per (`Every six weeks, it’s time to prepare a new release!`) Saluran (`The beta branch of the Rust repository branches off from the main branch used by nightly`). Kini (`Now, there are two releases`):

```text
nightly: * - - * - - *
                     |
beta:                *
```

Banyak (`Most Rust users do not use beta releases actively, but test against beta in their CI system to help Rust discover possible regressions`). Di (`In the meantime, there’s still a nightly release every night`):

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

Anggap (`Let’s say a regression is found`). Untunglah (`Good thing we had some time to test the beta release before the regression snuck into a stable release!`) Perbaikan (`The fix is applied to the main branch, so that nightly is fixed, and then the fix is backported to the beta branch, and a new release of beta is produced`):

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Enam (`Six weeks after the first beta was created, it’s time for a stable release!`) Cabang (`The stable branch is produced from the beta branch`):

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Hore (`Hooray! Rust 1.5 is done!`) Kendati (`However, we’ve forgotten one thing: because the six weeks have gone by, we also need a new beta of the next version of Rust, 1.6`). Sehingga (`So after stable branches off of beta, the next version of beta branches off of nightly again`):

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

Sebutan (`This is called the “train model” because every six weeks, a release “leaves the station”, but still has to take a journey through the beta channel before it arrives as a stable release`).

Sistem (`Rust releases every six weeks, like clockwork`). Jika (`If you know the date of one Rust release, you can know the date of the next one: it’s six weeks later`). Sebuah (`A nice aspect of having releases scheduled every six weeks is that the next train is coming soon`). Andai (`If a feature happens to miss a particular release, there’s no need to worry: another one is happening in a short time!`) Ini (`This helps reduce pressure to sneak possibly unpolished features in close to the release deadline`).

Berkat (`Thanks to this process, you can always check out the next build of Rust and verify for yourself that it’s easy to upgrade to: if a beta release doesn’t work as expected, you can report it to the team and get it fixed before the next stable release happens!`) Gangguan (`Breakage in a beta release is relatively rare, but rustc is still a piece of software, and bugs do exist`).

### Jadwal Masa Sokongan (Maintenance time)

Proyek (`The Rust project supports the most recent stable version`). Sewaktu (`When a new stable version is released, the old version reaches its end of life (EOL)`). Hal (`This means each version is supported for six weeks`).

### Fitur Penawaran Beta yang Tidak Tetap / Goyah (Unstable Features)

Terdapat (`There’s one more catch with this release model: unstable features`). Alat (`Rust uses a technique called “feature flags” to determine what features are enabled in a given release`). Bila (`If a new feature is under active development, it lands on the main branch, and therefore, in nightly, but behind a feature flag`). Apabila (`If you, as a user, wish to try out the work-in-progress feature, you can, but you must be using a nightly release of Rust and annotate your source code with the appropriate flag to opt in`).

Andaikan (`If you’re using a beta or stable release of Rust, you can’t use any feature flags`). Ini (`This is the key that allows us to get practical use with new features before we declare them stable forever`). Koder (`Those who wish to opt into the bleeding edge can do so, and those who want a rock-solid experience can stick with stable and know that their code won’t break`). Visi (`Stability without stagnation`).

Buku (`This book only contains information about stable features, as in-progress features are still changing, and surely they’ll be different between when this book was written and when they get enabled in stable builds`). Anda (`You can find documentation for nightly-only features online`).

### Taktik Penggunaan `Rustup` Berdampingan Fitur `Rust Nightly`

Alat (`Rustup makes it easy to change between different release channels of Rust, on a global or per-project basis`). Defaultnya (`By default, you’ll have stable Rust installed`). Guna (`To install nightly, for example`):

```console
$ rustup toolchain install nightly
```

Koder (`You can see all of the toolchains (releases of Rust and associated components) you have installed with rustup as well`). Ini (`Here’s an example on one of your authors’ Windows computer`):

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Selayaknya (`As you can see, the stable toolchain is the default`). Umumnya (`Most Rust users use stable most of the time`). Kamu (`You might want to use stable most of the time, but use nightly on a specific project, because you care about a cutting-edge feature`). Guna (`To do so, you can use rustup override in that project’s directory to set the nightly toolchain as the one rustup should use when you’re in that directory`):

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

Kini (`Now, every time you call rustc or cargo inside of ~/projects/needs-nightly, rustup will make sure that you are using nightly Rust, rather than your default of stable Rust`). Fitur (`This comes in handy when you have a lot of Rust projects!`)

### Proses RFC Beserta Pengelolaan Dari Komite Penggarap Parameter Di Rust (The RFC Process and Teams)

Lantas (`So how do you learn about these new features?`) Model (`Rust’s development model follows a Request For Comments (RFC) process`). Andaikata (`If you’d like an improvement in Rust, you can write up a proposal, called an RFC`).

Publik (`Anyone can write RFCs to improve Rust, and the proposals are reviewed and discussed by the Rust team, which is comprised of many topic subteams`). Di (`There’s a full list of the teams on Rust’s website, which includes teams for each area of the project: language design, compiler implementation, infrastructure, documentation, and more`). Para (`The appropriate team reads the proposal and the comments, writes some comments of their own, and eventually, there’s consensus to accept or reject the feature`).

Bila (`If the feature is accepted, an issue is opened on the Rust repository, and someone can implement it`). Orang (`The person who implements it very well may not be the person who proposed the feature in the first place!`) Tatkala (`When the implementation is ready, it lands on the main branch behind a feature gate, as we discussed in the "Unstable Features" section`).

Sesudah (`After some time, once Rust developers who use nightly releases have been able to try out the new feature, team members will discuss the feature, how it’s worked out on nightly, and decide if it should make it into stable Rust or not`). Andai (`If the decision is to move forward, the feature gate is removed, and the feature is now considered stable!`) Sistem (`It rides the trains into a new stable release of Rust`).