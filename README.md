<div align="center">

<a href="https://mlnow.store">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mlnow-logo.png">
    <img src="assets/mlnow-logo.png" alt="MLnow" width="300">
  </picture>
</a>

### MLOs and scripts for RedM servers, built to be read before they are installed.

[![Website](https://img.shields.io/badge/mlnow.store-launching%20soon-d4fa38?style=for-the-badge&labelColor=101113)](https://mlnow.store)
[![Platform](https://img.shields.io/badge/RedM-Cfx.re-d4fa38?style=for-the-badge&labelColor=101113)](https://redm.net)
[![Delivery](https://img.shields.io/badge/delivery-Asset%20Escrow-f7f7f4?style=for-the-badge&labelColor=101113)](#how-you-receive-a-resource)
[![Model](https://img.shields.io/badge/free%20base-paid%20DLC-f7f7f4?style=for-the-badge&labelColor=101113)](#how-our-catalogue-works)

[Products](#products) · [How it works](#how-our-catalogue-works) · [Delivery](#how-you-receive-a-resource) · [FAQ](#faq) · [Announcements](../../discussions/categories/announcements)

</div>

---

> [!NOTE]
> This repository is our public front door: announcements, product notes and installation pointers. **It holds no resource files.** Every MLO and script is delivered through Cfx.re Asset Escrow, via Tebex.

## Products

| | Product | Type | Location | Price | Status |
|:-:|---|---|---|:-:|:-:|
| 🗞 | **MLnow Journalist** | MLO, furnished interior and street facade | Saint-Denis | Free | Coming soon |

Every product page on [mlnow.store](https://mlnow.store) carries a technical sheet measured on the shipped resource: streamed files, size on disk, largest texture dictionary, dependencies. Nothing on it is estimated; a value we have not measured yet is marked as such.

## How our catalogue works

Most of what we ship starts free. Paid DLC extend a base, and each one can be bought on its own or in a bundle with the base and every DLC.

```mermaid
flowchart LR
    base["Free base<br/>MLO or script"] --> dlc1["DLC<br/>bought alone"]
    base --> dlc2["DLC<br/>bought alone"]
    base --> bundle["Bundle<br/>base + every DLC"]
```

Prices come from our Tebex store and nowhere else. A bundle only shows a saving when it is computed from the real prices of what it contains.

## How you receive a resource

```mermaid
sequenceDiagram
    participant You
    participant Store as mlnow.store
    participant Tebex
    participant Cfx as Cfx.re Portal
    You->>Store: Get it (free or paid)
    Store->>Tebex: Checkout, signed in with Cfx.re
    Tebex->>Cfx: Grant the asset to your account
    You->>Cfx: Download from Granted Assets
```

> [!IMPORTANT]
> Sign in with the **same Cfx.re account as your server key**. Escrowed resources only start on servers owned by the account they were granted to.

## Our commitments

- **Version history on every product.** Each release is dated, with notes; a release that needs action on your server is flagged.
- **90 days notice before end of life.** If we stop maintaining a product, we say so three months ahead and ship a last compatibility update. Your licence stays perpetual.
- **No invented proof.** No fake reviews, no compatibility we have not tested and logged.

## FAQ

<details>
<summary><b>What is an MLO in RedM?</b></summary>

An MLO is an interior built into the map: rooms you walk into without a loading screen, streamed with the rest of the world. Ours come with their exterior, their furniture and the collisions that go with them.
</details>

<details>
<summary><b>Do I need a framework such as VORP or RSG?</b></summary>

Not for our MLOs: they are pure map resources with no script. Scripts list the frameworks they were tested on, with the version and the date of the test.
</details>

<details>
<summary><b>Where do I download what I got?</b></summary>

From the Cfx.re Portal, under <i>Granted Assets</i>, with the account you used at checkout.
</details>

<details>
<summary><b>Can I edit the files?</b></summary>

Escrowed files are encrypted by Cfx.re. Each product page lists which files stay open, if any.
</details>

## Announcements

New releases, DLC and updates are posted in [Discussions → Announcements](../../discussions/categories/announcements). Watch this repository to be notified.

---

<details>
<summary><b>Version française</b></summary>

Ce dépôt est la vitrine publique de MLnow : annonces de sorties, notes produit, aide à l'installation. **Il ne contient aucun fichier de ressource** : nos MLO et nos scripts sont livrés uniquement par Cfx.re Asset Escrow, via Tebex.

La plupart de nos bases sont gratuites. Des DLC payants les complètent, à l'unité ou en bundle avec la base. Pour recevoir une ressource, connectez-vous sur [mlnow.store](https://mlnow.store) avec le **même compte Cfx.re que votre clé serveur**, puis téléchargez-la depuis le Portail Cfx.re, rubrique <i>Granted Assets</i>.
</details>

<div align="center">
<sub>Written and maintained by <b>Krokodll</b>, technical lead at MLnow.</sub><br>
<sub>MLnow is not approved, sponsored, or endorsed by Rockstar Games. Red Dead Redemption 2 is a trademark of Rockstar Games.</sub>
</div>
